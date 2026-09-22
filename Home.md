# Lpc214x-Driver

A lightweight GPIO, pin-function and DAC helper library for the
**LPC214x** (ARM7TDMI) microcontroller family, written in pre-C99
embedded C with direct register access.

This page goes beyond the README: it explains what the hardware
registers actually do, why the library is shaped the way it is, the
known issues in the current version, and a roadmap.

---

## 1. Overview

| | |
|---|---|
| Target | NXP/Philips LPC214x (LPC2141/42/44/46/48), ARM7TDMI-S core |
| Language | Embedded C, pre-C99 (no `bool`, no `//`-only constructs assumed, no designated initialisers) |
| Approach | direct memory-mapped register access, no HAL layer underneath |
| Peripherals covered | GPIO (Port 0, Port 1), PINSEL pin-function select, DAC |
| Toolchain | Keil uVision / any ARM7 compiler with the standard vendor header |

The goal is a thin, readable abstraction: one function call instead of
remembering which of `IODIR`, `IOSET`, `IOCLR` and `IOPIN` to touch, and
in what order.

---

## 2. The pin-numbering convention

The LPC214x has two 32-bit GPIO ports. Rather than passing a port and a
pin separately, this library flattens them into a single integer:

| Port | Hardware pins | Library numbers |
|---|---|---|
| Port 0 | P0.0 – P0.31 | `0` – `31` |
| Port 1 | P1.0 – P1.31 | `100` – `131` |

So `pinWrite(115, 1)` means P1.15, because 100 + 15 = 115.

**Why this way:** a single `int` argument keeps the API small and means
a pin can be stored, passed around or looped over as one value. The
cost is that the encoding is a convention rather than something the type
system enforces — passing `15` when you meant `115` is a silent bug. An
`enum` or a `PIN(port, num)` macro would be safer; see the roadmap.

---

## 3. The registers behind the functions

Understanding these four is most of what the library does. On the
LPC214x, GPIO is controlled by **four separate registers per port**, not
one:

| Register | Direction | What it does |
|---|---|---|
| `IODIRn` | write | 1 = pin is an output, 0 = input |
| `IOSETn` | write | writing 1 to a bit **sets** that pin high; writing 0 does nothing |
| `IOCLRn` | write | writing 1 to a bit **clears** that pin low; writing 0 does nothing |
| `IOPINn` | read | current logic level of every pin on the port |

The split between `IOSET` and `IOCLR` matters and is worth being able to
explain. Because writing a 0 to either register has no effect, you can
change one pin without a read-modify-write on the whole port:

```c
IOSET0 = (1 << 5);      // P0.5 high, every other pin untouched
```

Compare with a single-register design, where you would have to read the
port, modify one bit and write it back — which is not atomic, and can
lose a change made by an interrupt in between.

`PINSEL0/1/2` choose whether a pin is GPIO or one of its alternate
functions (UART, SPI, PWM, ADC…). `DACR` is the DAC control register.

---

## 4. API reference

### `void pinWrite(int pinnum, int pinval)`

Sets one pin high or low, configuring it as an output first.

```c
pinWrite(0, 1);     // P0.0 high
pinWrite(116, 0);   // P1.16 low
```

### `int pinRead(int pinnum)`

Reads one pin, configuring it as an input first. Returns 0 or 1.

```c
int sw = pinRead(5);
```

### `void portWrite(int portnum, unsigned int portval)`

Writes a byte across a group of 8 pins.

| `portnum` | Pins |
|---|---|
| 0 | P0.0 – P0.7 |
| 1 | P0.8 – P0.15 |
| 2 | P0.16 – P0.23 |
| 3 | P0.24 – P0.31 |
| 12 | P1.16 – P1.23 |
| 13 | P1.24 – P1.31 |

### `unsigned int portRead(int portnum)`

Reads a group of 8 pins as a byte. Same numbering as above, plus `9` for
the whole of Port 0 and `19` for the whole of Port 1.

### `void pinSelect(int pinnum, int splFunction)`

Selects a pin's function: 0 = GPIO, 1–3 = alternate functions. Which
alternate function each value maps to is pin-specific and is in the
LPC214x user manual — for example, P0.0 function 1 is TXD0.

### `void digitalWrite(unsigned int value, unsigned int modesel)`

Writes a 10-bit value (0–1023) to the DAC on **P0.25**.
`modesel` selects the bias: 0 = normal, 1 = high-speed (faster settling,
higher current).

```
VOUT = (value / 1023) x VREF        VREF is typically 3.3 V
```

P0.25 must be switched to its DAC function first:

```c
pinSelect(25, 2);
digitalWrite(512, 0);    // ~1.65 V
```

---

## 5. Design decisions worth explaining

**Direction is set on every call.** `pinWrite` sets the pin as an output
and `pinRead` sets it as an input, every time. This makes each call
self-contained and hard to misuse, at the cost of a wasted register
access per call and the inability to leave a pin in a deliberate
high-impedance state. A separate `pinMode()` would be the conventional
alternative.

**Pre-C99 only.** No `bool`, no `stdint.h` types, no declarations after
statements. Toolchains for ARM7 parts of this era are often old, and
this keeps the library usable with them. Modern code would use
`uint32_t` from `stdint.h` and be clearer for it.

**Left shifts only.** All bit manipulation uses `<<`, never `>>`, in the
write paths — a deliberate consistency choice so the bit-position
arithmetic always reads the same way.

---

## 6. Known issues

These are real and worth fixing. Listed with the reasoning, so they're
easy to work through one at a time.

### 6.1 `pinSelect` is incorrect for P1.16 – P1.31

The function treats `PINSEL2` as 2-bits-per-pin, like `PINSEL0` and
`PINSEL1`. **It isn't.** On the LPC214x, `PINSEL2` is a special-purpose
register:

- **bit 2** — 0: P1.36:26 are GPIO; 1: they are the JTAG debug port
- **bit 3** — 0: P1.25:16 are GPIO; 1: they are the trace port

There is no per-pin 2-bit field. Worse, the current code computes
`offset = (pinnum - 100) * 2`, which for pins 116–131 gives 32–62, and
**shifting a 32-bit `int` by 32 or more is undefined behaviour** in C.

Writing arbitrary values here can also disable JTAG, which on some
boards means losing debug access until a full erase.

**Fix:** handle `PINSEL2` as a separate case with explicit named bits,
and reject pins outside `PINSEL0`/`PINSEL1` range.

### 6.2 Missing return values

`pinRead` and `portRead` fall off the end of the function without
returning anything when the argument is out of range. That is undefined
behaviour, and most compilers will warn about it.

**Fix:** return a defined sentinel (for example `-1` for `pinRead` and
`0` for `portRead`) and document it.

### 6.3 Function definitions in a header, with no include guard

`GPIO.h` contains full function **definitions**, not declarations, and
has no `#ifndef` guard. Including it from two `.c` files produces
duplicate-symbol link errors.

**Fix:** either split into `GPIO.h` (prototypes + include guard) and
`GPIO.c` (definitions), which is the conventional structure, or mark
every function `static` so each translation unit gets its own copy.

### 6.4 `portRead(9)` and `portRead(19)` clear the whole IODIR

```c
IODIR0 = 0x00000000;   // every pin on Port 0 becomes an input
```

This wipes the direction of **all 32 pins**, including ones the caller
is currently driving as outputs — for instance an LED will silently go
dark.

**Fix:** save and restore `IODIR`, or document the side effect loudly.

### 6.5 `digitalWrite` is a misleading name

To anyone coming from Arduino, `digitalWrite` means "set a GPIO pin".
Here it writes the **DAC**. Renaming it `dacWrite` or `analogWrite`
would remove a genuine trap.

### 6.6 Port-group writes are not atomic

`portWrite` loops over 8 pins calling `pinWrite` one at a time, so the
byte appears on the pins over 8 separate register writes rather than
simultaneously. For an LED bar that is fine; for a parallel bus (an LCD
in 8-bit mode, say) it is a real problem.

**Fix:** build the mask and issue a single `IOSET`/`IOCLR` pair.

### 6.7 Vendor header licensing

`lpc214x.h` is the Philips/NXP vendor header, carrying its own copyright
notice. Worth adding a line to the README saying where it came from, and
choosing a licence for your own code in `GPIO.h` so the distinction is
clear.

---

## 7. Roadmap

Roughly in order of value:

1. **Fix `pinSelect` for PINSEL2** and add range checking (6.1).
2. **Split into `.h` + `.c`** with an include guard (6.3).
3. **Make `portWrite` atomic** with a single masked write (6.6).
4. **Add `pinMode()`** and stop reconfiguring direction on every access.
5. **Add more peripherals:** UART0/1, timers with PWM, ADC, I2C, SPI.
   A UART driver pairs naturally with the existing `pinSelect`, since
   the first thing it has to do is switch P0.0/P0.1 to function 1.
6. **Add an example project** — a blinky, a switch-to-LED loop and a DAC
   sine output — so the library can be seen working rather than only
   read.
7. **Consider `stdint.h` types** if the target toolchain supports them.

---

## 8. Using it in a project

```c
#include "headers_include/lpc214x.h"
#include "headers_include/GPIO.h"

int main(void)
{
    int sw;

    pinSelect(25, 2);        /* P0.25 -> DAC function */

    for (;;) {
        sw = pinRead(1);     /* switch on P0.1 */
        pinWrite(0, sw);     /* mirror it to an LED on P0.0 */

        portWrite(0, 0xAA);  /* pattern on P0.0 - P0.7 */
        digitalWrite(512, 0);/* ~1.65 V out of P0.25 */
    }
}
```

Note there is no `while(1)` in the README's example and no startup code
in the repo — a real LPC214x project also needs the vendor startup file
and a linker script from the toolchain, which supply the reset vector
and stack setup before `main()` runs.
