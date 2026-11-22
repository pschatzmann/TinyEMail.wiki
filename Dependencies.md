Everything TinyEMail needs, and what each part is used for.

## The library

TinyEMail is header-only. Its core (SMTP, IMAP, MIME, text helpers) needs only an Arduino core: the `Client`, `Stream` and `Print` classes, and `String`.

| Dependency | Needed by | Version |
| --- | --- | --- |
| Arduino core (ESP32 Arduino core) | everything on the board | 4.0.0 tested |
| TLS client (`WiFiClientSecure`) | every connection to a mail server over TLS | ESP32 core; TinyTLS on the desktop |

## Desktop build (tests and examples)

| Dependency | Needed by | Version |
| --- | --- | --- |
| CMake | the build | 3.14 or newer |
| C++ compiler | the build | a C++11 compiler (GCC 13 tested) |
| [Arduino-Emulator](https://github.com/pschatzmann/Arduino-Emulator) | the Arduino API on the desktop, fetched by CMake | pinned to `0410982` in `CMakeLists.txt` |
| [TinyTLS](https://github.com/pschatzmann/TinyTLS) | TLS on the desktop (`TINYEMAIL_TLS`, on by default for the examples) | 0.2.0 tested; fetched by the emulator build; use `-DFETCHCONTENT_SOURCE_DIR_TINYTLS=<path>` for a local checkout |
| Docker, with `greenmail/standalone:2.1.2` | the integration test against a mail server (`TINYEMAIL_INTEGRATION`) | 2.1.2 |
| Doxygen | the API documentation (`docs` target, optional) | any recent version |

## The GUI

The GUI (`TinyEMailGUI.h`) adds these libraries. Only sketches that include it need them.

| Dependency | Needed by | Version |
| --- | --- | --- |
| [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign) | the widgets, the theme and the WiFi page | 0.3.0 tested |
| [TinyGPU](https://github.com/pschatzmann/TinyGPU) | the displays and the surfaces, used by TinyMaterialDesign | 0.4.0 tested |
| [TinyFonts](https://github.com/pschatzmann/TinyFonts) | the text of the mail views and the badges | 0.1.1 tested |
| [TinyFATFS](https://github.com/pschatzmann/TinyFATFS) | the storage of the mails (SD card or disk image) | 0.3.0 tested |
| [TinyJPEG](https://github.com/pschatzmann/TinyJPEG) | JPEG pictures in attachments | 0.2.0 tested |
| SDL2 | the desktop window (desktop only) | any SDL2 2.x |
| Board support for the Hosyond ESP32-S3 2.8" (ILI9341) | the display of the board, through TinyGPU | - |
| ESP32 SD and WiFi libraries | the SD card and the WiFi on the board | from the ESP32 core |

On the desktop, CMake finds TinyMaterialDesign, TinyFonts, TinyFATFS and TinyJPEG in the folder next to this repository (`../TinyMaterialDesign` and so on); when they are missing, it fetches them from GitHub. TinyGPU is fetched by TinyMaterialDesign.

## Tools

| Tool | Used for |
| --- | --- |
| arduino-cli | compiling the sketches for the boards, e.g. `esp32:esp32:esp32s3` |
| Python with Pillow | the test data for pictures, and the screenshots of the documentation (optional) |

## Installing the libraries for arduino-cli

The GUI sketches need the libraries above in the Arduino libraries folder. The sketches compile for the desktop with CMake and for the board with arduino-cli:

```sh
arduino-cli compile --fqbn esp32:esp32:esp32s3 examples/MailGUI
```
