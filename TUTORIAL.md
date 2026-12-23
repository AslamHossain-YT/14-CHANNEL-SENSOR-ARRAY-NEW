# How the code works

This repo is the updated version of the 14-channel IR sensor array demo (ESP32 / Arduino Nano / STM32 Blue Pill), reading all 14 sensors through a single 74HC4067 multiplexer. It is the same basic idea as the `14-Channel-Demo` repo, reorganized to offer both an analog and a digital readout mode.

## Shared design: one multiplexer, one analog pin
Each sketch defines 4 digital "select" pins (`S0`–`S3`) and one shared analog pin (`SIG_PIN`). `selectChannel(channel)` writes the binary form of `channel` (0–13) across `S0`–`S3`, which tells the 74HC4067 which one of the 14 physical sensors to connect through to `SIG_PIN` at that moment — so all 14 sensors can be read with just 5 microcontroller pins total instead of 14.

Pin mapping per board:
- **ESP32**: `S0–S3` = 27/26/25/33, `SIG_PIN` = 32
- **Arduino Nano**: `S0–S3` = 7/6/5/4, `SIG_PIN` = A7
- **STM32 Blue Pill**: `S0–S3` = PA7/PA6/PA5/PA4, `SIG_PIN` = PA3 (read with `analogReadResolution(12)`, so values go 0–4095 instead of 0–1023 on the other two boards)

## `loop()`
Every pass calls `analogValue()`, which cycles through all 14 channels, reads the raw ADC value for each with `analogRead(SIG_PIN)`, and prints all 14 numbers to Serial separated by spaces — this is what you watch in the Serial Monitor to see each sensor's raw brightness reading over a line vs. background.

## `digitalValue()` (present but commented out by default)
A second function thresholds each sensor's analog value against a `reference[]` array (currently all zeros/unset) to turn it into a plain `1`/`0` ("sees line" / "doesn't"). It's left commented out in `loop()` because the `reference[]` values need to be filled in for your own floor and lighting first — swap the `analogValue();` line for `digitalValue();` once you've measured and set sensible reference thresholds for each of the 14 sensors (look at the raw analog numbers first, then pick a middle value between the "on line" and "off line" readings for each).

## Using it
1. Flash the sketch matching your board.
2. Open the Serial Monitor and watch the 14 raw values while moving the sensor over your line and background — this confirms the wiring and tells you good `reference[]` thresholds.
3. If you want digital (line/no-line) output instead of raw numbers, fill in `reference[]` with values between your line and background readings, then switch `loop()` to call `digitalValue()`.

See the included PDF (`User Manual 14 CH SENSOR.pdf`) and the wiring photos for each board for connection diagrams.
