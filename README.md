# PIC microcontroller projects

Seven small projects in C for the PIC16F886 microcontroller. Each one was simulated and also built on real hardware. They are lab work from 2019 at CETI, a technical school in Guadalajara, Mexico.

<p>
  <img src="Temperature%20Control/Circuit.jpg" height="320" alt="The temperature project on a breadboard, showing the target and the measured temperature">
  <img src="Counter%20with%20memory/Circuit.jpg" height="320" alt="The counter project on a breadboard, counting up to a chosen limit">
</p>

## The projects

Listed from simplest to most involved. Each folder has the code, a photo of the circuit and a picture of the simulation.

| Project | What it does | What it practises |
| --- | --- | --- |
| [4 Bit Walk](4%20Bit%20Walk) | Moves a light back and forth along four LEDs. A knob sets the speed. | Outputs, analogue input |
| [Matrix Keyboard](Matrix%20Keyboard) | Shows which key was pressed on a 16-key keypad. | Keypad scanning, LCD |
| [Temperature Control](Temperature%20Control) | Compares the temperature with a target you set with buttons, and lights an LED for below, equal or above. | Temperature sensor, buttons |
| [Level Control](Level%20Control) | Uses a knob to stand in for a water level, compares it with a target, and shows whether to fill or empty. | Analogue input, keypad |
| [Counter with memory](Counter%20with%20memory) | Counts up to a number you choose, at a speed you choose. Press a button to save the count, and it carries on from there after a reset. | Permanent memory (EEPROM) |
| [256 datapoints table in EEPROM](256%20datapoints%20table%20in%20EEPROM) | Stores up to 256 numbers, each at an address you choose, and reads them back. | Permanent memory, menus |
| [Unidirectional Communication](Unidirectional%20Communication) | Links two microcontrollers. You pick one of five knobs on the first, and the second sends back its reading. | Serial link, interrupts |

## Reading the displays

The text on the displays and in the code is in Spanish.

| On the display | Meaning |
| --- | --- |
| SP | Target value (set point) |
| L, V, E | Fill (*llenar*), empty (*vaciar*), balanced (*equilibrio*) |
| Contar hasta / Cuenta | Count up to / current count |
| Dato / Dirección | Value / memory address |
| Elija canal | Choose a channel |

## Building the code

The code is written for the CCS C compiler and a PIC16F886 running at 4 MHz. Every project except 4 Bit Walk also needs an LCD driver file called `LCD1.C`, which is not included here.

## Credits

Made by Lázaro Fabricio Torres Orozco and Ricardo Del Río. The display text in the receiver program for Unidirectional Communication also names Priscila Vázquez and Óscar López.
