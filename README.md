# Personal Password Manager

A two-board Arduino prototype that stores credentials locally and types a selected username or password into a computer as USB keyboard input.

[Watch the project demo](https://youtu.be/ZBcULP91dFY)

![Project poster](project_poster.png) 

[Watch the project demo](https://youtu.be/ZBcULP91dFY)

I built this project for the final exam of **Embedded Software for the Internet of Things** at the **University of Trento**. The goal was to bring together persistent storage, a physical user interface, fingerprint sensing, and USB keyboard output in one embedded system. Despite the course name, the implemented workflow is local: it does not require a network connection or a cloud service.

## What it does

- Stores a title, username, and password for each entry in two external EEPROM chips.
- Lets you browse entries with a joystick and a 16×2 LCD, then select either the username or the password.
- Prompts for a fingerprint when you select a field and uses a buzzer for feedback after sending it.
- Types the selected field into the active application on the connected computer. The Pro Micro also sends a newline, which can submit a form depending on where the cursor is.
- Provides a separate Serial Monitor interface for adding, inspecting, deleting, and erasing credentials.
- Checks the EEPROM copies at startup and stops normal operation if it detects a mismatch.

## Architecture

The **Arduino Leonardo** runs the application: it reads the joystick and fingerprint sensor, drives the display and buzzer, and manages the EEPROMs. The **Pro Micro** has one job: receive a field from the Leonardo over serial and type it into the host computer as a USB HID keyboard. The host does not need a companion application.

| Connection | Interface | Role |
| --- | --- | --- |
| Leonardo → LCD and two EEPROMs | I²C (`Wire`) | Display menus and keep two copies of the credential records. |
| Leonardo ↔ fingerprint sensor | Hardware UART (`Serial1`) | Communicate with the fingerprint module using the Adafruit Fingerprint Sensor Library. |
| Joystick → Leonardo | Analog inputs | Navigate entries and choose which field to type. |
| Leonardo → buzzer | Digital output | Provide audible feedback after sending a field. |
| Leonardo → Pro Micro | `SoftwareSerial` | Send the selected field as a newline-delimited message. |
| Pro Micro → computer | USB HID (`Keyboard`) | Turn the message into keystrokes in the currently focused application. |

The second EEPROM is a **mirror**, not extra storage. The management sketch writes the same records to both chips. At runtime the Leonardo reads from the first chip; it does not automatically switch to the second one. Mirroring helps detect some storage inconsistencies, but it does not encrypt credentials or make updates atomic. This can be added later, even better with dedicated registers on more advanced microcontrollers.

## How the firmware is organized

| Path | Purpose |
| --- | --- |
| [`enroll_fingerprint/`](enroll_fingerprint/) | Leonardo sketch for enrolling a fingerprint with the sensor. |
| [`memory_management/`](memory_management/) | Leonardo sketch for managing EEPROM contents from the Arduino Serial Monitor. |
| [`password_injector_code/`](password_injector_code/) | Leonardo runtime sketch for startup checks, menu navigation, and credential output. |
| [`pro_micro_repeater/`](pro_micro_repeater/) | Pro Micro sketch that translates serial messages into USB keystrokes. |
| [`libraries/`](libraries/) | Bundled Adafruit Fingerprint and LiquidCrystal_I2C libraries, plus the project's `MyLibPasswordInjector` library. |
| [`test_files/`](test_files/) | Development sketches for testing EEPROM access and the LCD, and for scanning the I²C bus. |

The firmware is written in **Arduino C++**. Two implementation details distinguish it from a typical Arduino sketch: the shared library reads the joystick using AVR ADC registers directly, and it stores fixed-size credential records byte by byte over I²C, with a delay after each EEPROM write. Enrollment, maintenance, and everyday use are separate sketches, so changing the Leonardo's role requires re-flashing it. this is a main limitation that could be solved by merging the 3 firmware and add a user protected user space accessible via the lcd screen. But for the Arduino Leonardo that hasn't so much program memory aviable is not currently possible, maybe with an esp32 or other board. 

## Hardware and setup

**Parts:** Arduino Leonardo, Pro Micro, joystick with push button, 16×2 I²C LCD, buzzer, fingerprint sensor, and two external I²C EEPROMs. See the [KiCad wiring diagram](wiring_kicad.pdf) for connections and the [STL files](stl_files/) for the printable base and lid.

1. Wire the hardware using the diagram and install the libraries from [`libraries/`](libraries/) in the Arduino IDE.
2. Upload `enroll_fingerprint` to the Leonardo and enroll a fingerprint if the sensor does not already have one for the demo.
3. Upload `memory_management` to the Leonardo. Open the Serial Monitor at `115200` baud with newline line endings and use `add` to create a **dummy** entry. The management sketch trims input and replaces spaces with underscores, so it does not preserve every credential verbatim.
4. Upload `password_injector_code` to the Leonardo and `pro_micro_repeater` to the Pro Micro.
5. Connect the Pro Micro to a computer you control. Focus a blank text editor before selecting a field on the device so you can see exactly what it types without submitting a form.

## What I learned

- **Debug one interface at a time.** An I²C scanner and small EEPROM and display test sketches give me a way to isolate wiring or peripheral problems before debugging the full application.
- **Separate responsibilities at the hardware boundary.** Keeping the menu, storage, and sensors on the Leonardo and keyboard output on the Pro Micro made it possible to reason about each board's role independently.
- **Storage redundancy and security solve different problems.** Two matching EEPROM copies can help detect some inconsistencies, but they do not protect the contents. Likewise, integrating a fingerprint sensor is not the same as correctly enforcing authentication.
- **Keyboard output depends on the host.** Emulating a keyboard avoids writing a desktop app, but the firmware does not know which window or field has focus. The keyboard layout and the trailing newline matter.

## What I would improve next

1. **Make authentication fail closed.**  Keep match results separate from sensor error codes and test rejection, timeouts, and disconnected hardware.
2. **Stop exposing credentials in logs and storage.** Remove password output from routine diagnostics, define what physical access and maintenance access mean for the threat model, and design authenticated encryption together with a realistic key-management plan.
3. **Make storage updates recoverable.** Validate record lengths and indices, handle an empty store explicitly, and test power loss between writes to the two EEPROMs. Verify both copies even when storage is full, and require explicit confirmation before overwriting either copy during recovery.
4. **Make keyboard output deliberate.** Remove the automatic newline by default, test punctuation on different keyboard layouts, and require a clear user action before typing.
5. **Make the build reproducible.** Add exact part numbers and board variants, a pinout table, and a short end-to-end test checklist. Once the workflow is stable, consider combining enrollment and maintenance into a dedicated mode rather than requiring a reflash.

## License

[MIT](LICENSE)
