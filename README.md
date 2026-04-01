# MAX7219 8x8 Dot Matrix — Arduino R4 Minima

A beginner-friendly exploration of the MAX7219 8x8 LED dot matrix module using the Arduino UNO R4 Minima. From lighting individual LEDs to scrolling text animations!

---

## Hardware Required

| Component | Quantity |
|---|---|
| Arduino UNO R4 Minima | 1 |
| MAX7219 8x8 Dot Matrix Module | 1 |
| Jumper wires | 5 |

---

## Wiring

| MAX7219 Pin | Arduino R4 Minima Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| DIN | Pin 11 |
| CS | Pin 10 |
| CLK | Pin 13 |

> Pin 13 is shared with the Arduino's onboard LED — this is fine, the library takes over the pin automatically.

---

## Libraries Required

Install both libraries via **Sketch → Include Library → Manage Libraries**:

| Library | Author |
|---|---|
| MD_MAX72XX | MajicDesigns |
| MD_Parola | MajicDesigns |

---

## How It Works

The MAX7219 is an LED driver chip that controls up to 64 LEDs (an 8x8 grid) using only 3 data pins via SPI. It handles all the multiplexing internally, so your Arduino just sends simple commands.

Each LED on the matrix is addressed by its **row** (0–7) and **column** (0–7). Row 0 is the top, row 7 is the bottom.

---

## Sketches

### 1. Light Up Bottom Row

Lights each LED in the bottom row one by one, then clears and repeats.

```cpp
#include <MD_MAX72xx.h>
#include <SPI.h>

#define HARDWARE_TYPE MD_MAX72XX::FC16_HW
#define MAX_DEVICES   1
#define CS_PIN        10

MD_MAX72XX mx = MD_MAX72XX(HARDWARE_TYPE, CS_PIN, MAX_DEVICES);

void setup() {
  mx.begin();
  mx.control(MD_MAX72XX::INTENSITY, 8);
  mx.clear();
}

void loop() {
  for (int col = 0; col < 8; col++) {
    mx.setPoint(7, col, true);
    delay(200);
  }
  delay(1000);
  mx.clear();
  delay(500);
}
```

> If the row appears at the top instead of the bottom, change `FC16_HW` to `GENERIC_HW`.

### 2. Scrolling Text Animation

Scrolls text across the matrix from left to right.

```cpp
#include <MD_Parola.h>
#include <MD_MAX72xx.h>
#include <SPI.h>

#define HARDWARE_TYPE MD_MAX72XX::FC16_HW
#define MAX_DEVICES   1
#define CS_PIN        10

MD_Parola display = MD_Parola(HARDWARE_TYPE, CS_PIN, MAX_DEVICES);

void setup() {
  display.begin();
  display.setIntensity(5);
  display.displayClear();
}

void loop() {
  display.displayScroll("Aryan Builds", PA_LEFT, PA_SCROLL_RIGHT, 150); //Change To what text you want to display

  while (!display.displayAnimate())
    ;
}
```

**Speed control:** The last number (`150`) sets the scroll speed. Higher = slower, lower = faster. Try values between 50–200.

**Direction options:**
- `PA_SCROLL_RIGHT` → scrolls left to right (normal reading direction)
- `PA_SCROLL_LEFT` → scrolls right to left

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing lights up | Check all 5 wires, especially DIN, CS, and CLK |
| Display upside down or mirrored | Change `FC16_HW` to `GENERIC_HW` in the hardware type define |
| Compilation error about ArduinoGraphics | Add `#define ARDUINOGRAPHICS_H` at the very top of your sketch |
| Board not uploading | Double-tap the reset button on the R4 Minima to enter bootloader mode, then upload |

---

## Ideas to Try Next

- Combine with the TTP223 touch sensor — fill the matrix row by row with each tap
- Display a scrolling score for a game
- Show a smiley face or custom pattern using `mx.setPoint()`
- Chain two MAX7219 modules together for a longer display

---

## License

MIT License — free to use, modify, and share.
