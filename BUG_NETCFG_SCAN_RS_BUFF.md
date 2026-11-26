# NETCFG: ответ AT+CWLAP затирает код парсера (RS_BUFF пересекается с netcfg_scan.asm)

## Кратко

`NETCFG /S` (и мастер выбора сети в `NETCFG /W`) после сканирования выводит
мусор вместо списка точек доступа или зависает. Причина: буфер ответа ESP
`WIFI.RS_BUFF` расположен поверх кода `netcfg_scan.asm` и
`netup_busy_retry.asm`, поэтому ответ на `AT+CWLAP` перезаписывает
подпрограммы, которые затем должны его разобрать.

Ошибка в ПО (NETCFG v.0.3.0, появилась в 58eac65 «Add HWTEST utility, NETCFG
Wi-Fi scan, ...»), не зависит от эмулятора и проявится на реальной карте.

## Симптомы

- В MAME (Sprinter + `-isa1 sprinter_esp`) `NETCFG /S` выводит одну сеть
  с именем `E`; в другом прогоне висит на
  `Scanning for Wi-Fi networks (up to 15 s)...` бесконечно.
- Конкретное поведение зависит от содержимого ответа: процессор исполняет
  текст ответа как код. На реальной карте ответ длиннее (много сетей), так что
  испорчено будет как минимум столько же кода.

## Воспроизведение

1. MAME, BIOS v3.06, системный HDD, дискета `distr/sprinter-net.img`,
   карта `-isa1 sprinter_esp` (подходят `bios=at11` и `bios=at22`).
2. `B:` → `NETCFG /S`.

Обмен по UART при этом корректный, ответ получен полностью:

```
TX AT+CWLAPOPT=1,23
RX ERROR
TX AT+CWLAP
RX +CWLAP:(3,"MAME",-40,"02:00:00:00:00:01",1,-1,-1,4,4,7,0)\r\n\r\nOK\r\n
```

Трассировка CPU сразу после приёма `OK` показывает, что исполняется текст
ответа по адресу `9C2C` (байты `,CWLAP:(3,"MAME",-40,...` дизассемблированы
как `inc l / ld b,e / ld d,a / ld c,h ...`):

```
9C2C: inc  l          ; ','
9C2D: ld   b,e        ; 'C'
9C2E: ld   d,a        ; 'W'
9C2F: ld   c,h        ; 'L'
9C30: ld   b,c        ; 'A'
9C31: ld   d,b        ; 'P'
9C32: ld   a,($3328)  ; ':(3'
...
```

## Причина

В `src/lib/esplib.asm` буфер не выделяется — это просто метка в конце модуля:

```asm
; Buffer to receive response from ESP
RS_BUFF
	;DS RS_BUFF_SIZE, 0
```

То есть буфер занимает память сразу за последним байтом программы, и esplib
должен подключаться последним. Так сделано во всех утилитах, кроме NETCFG.
В `src/apps/netcfg.asm` после esplib подключается ещё код:

```asm
	INCLUDE "netcfg_lib.asm"
	INCLUDE "esplib.asm"

	MODULE MAIN

	INCLUDE "netcfg_scan.asm"
	INCLUDE "netup_busy_retry.asm"
```

Из `build/NETCFG.lst`:

| Символ                       | Адрес  |
|------------------------------|--------|
| `WIFI.RS_BUFF`               | `9C2C` |
| начало `netcfg_scan.asm` (`CWLAP_PARSE_LINE`) | `9C2C` |
| `CWLAP_FIND`                 | `9CDA` |
| `CWLAP_COUNT`                | `9D02` |
| `SEND_CMD_BUSY_TIMEOUT`      | `9E11` |
| конец кода                   | `9E3B` |

`RS_BUFF_SIZE` для NETCFG равен 2048, так что весь диапазон `9C2C..9E3B`
(парсер CWLAP и повтор при `busy`) лежит внутри буфера. `NETCFG_BSS_BASE`
(`WIFI.RS_BUFF + RS_BUFF_SIZE`) и `INPUT_BUFF` при этом не пересекаются с
кодом, так что затрагивается только сканирование.

Последовательность: `SCAN_RUN` → `SEND_CMD_BUSY_TIMEOUT` → `UART_TX_CMD`
пишет ответ в `RS_BUFF` поверх `CWLAP_PARSE_LINE`/`CWLAP_COUNT` →
`PRINT_AP_LIST` вызывает `CWLAP_COUNT` → исполняется текст ответа. Длинный
ответ (больше ~0x1E5 байт) затрёт и `SEND_CMD_BUSY_TIMEOUT` ещё до возврата
из него.

Остальные утилиты проверены: код после `INCLUDE "esplib.asm"` есть только
в `netcfg.asm`.

## Предлагаемое исправление

Подключать `netcfg_scan.asm` и `netup_busy_retry.asm` до esplib, чтобы esplib
снова был последним модулем с кодом:

```asm
	INCLUDE "wcommon.asm"
	INCLUDE "dss_error.asm"
	INCLUDE "isa.asm"
	INCLUDE "netcfg_lib.asm"

	MODULE MAIN
	INCLUDE "netcfg_scan.asm"
	INCLUDE "netup_busy_retry.asm"
	ENDMODULE

	; Must stay last: WIFI.RS_BUFF is an unallocated label at the image end.
	INCLUDE "esplib.asm"

	MODULE MAIN

INPUT_BUFF	EQU NETCFG.NETCFG_BSS_END
NETCFG_APP_BSS_END	EQU INPUT_BUFF + INPUT_BUFF_SIZE
SCAN_SENTINEL	EQU WIFI.RS_BUFF + RS_BUFF_SIZE - 48

	ASSERT	NETCFG_APP_BSS_END < 0xC000
	; Nothing may be emitted after esplib: RS_BUFF starts at the image end.
	ASSERT	$ == WIFI.RS_BUFF

	ENDMODULE
```

`ASSERT $ == WIFI.RS_BUFF` на текущем коде завалит сборку (`$` = `9E3B`,
`RS_BUFF` = `9C2C`), а после исправления пройдёт. Такую же проверку стоит
добавить в конец каждой утилиты, использующей esplib, или вынести в общий
макрос.

Альтернатива — выделять буфер явно (`DS RS_BUFF_SIZE`) или задавать его
адрес через `EQU` в области BSS, но это увеличит `.EXE` или потребует
пересмотра карты памяти утилит, поэтому перенос INCLUDE проще.

## Проверка после исправления

1. Пересобрать NETCFG, убедиться, что в `build/NETCFG.lst` метка
   `WIFI.RS_BUFF` совпадает с концом образа.
2. В MAME: `NETCFG /S` должен вывести одну строку — виртуальная точка
   эмулятора: `MAME`, RSSI `-40`, канал `1`, WPA2 (ecn 3).
3. На реальной карте: список из нескольких сетей, `NETCFG /W` — выбор сети
   из списка сохраняет правильный SSID.

## Примечания (не ошибка)

- Эмулятор ESP в MAME (`esp8266_at`) моделирует одну точку доступа с именем,
  равным текущему SSID (по умолчанию `MAME`), так что одна строка в списке —
  ожидаемое поведение в эмуляторе.
- `AT+CWLAPOPT` в эмуляторе не реализован и возвращает `ERROR`; NETCFG
  корректно игнорирует этот результат, парсер принимает полную форму записи.
