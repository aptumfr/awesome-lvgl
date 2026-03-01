# Awesome LVGL [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome LVGL resources, tools, libraries, and projects.

[LVGL](https://lvgl.io/) (Light and Versatile Graphics Library) is the most popular free and open-source embedded graphics library to create beautiful UIs for any MCU, MPU and display type.

## Contents

- [Official Resources](#official-resources)
- [Ports](#ports)
- [Language Bindings](#language-bindings)
- [GUI Editors and Design Tools](#gui-editors-and-design-tools)
- [Conversion Tools](#conversion-tools)
- [Tutorials and Courses](#tutorials-and-courses)
- [Books and eBooks](#books-and-ebooks)
- [Integrations](#integrations)
- [Projects](#projects)
- [Community](#community)

## Official Resources

- [LVGL Website](https://lvgl.io/) - Official website with demos, services and blog.
- [LVGL GitHub Repository](https://github.com/lvgl/lvgl) - Main source code repository.
- [LVGL Documentation](https://docs.lvgl.io/) - Comprehensive official documentation for all versions, including 8.x and current releases.
- [LVGL Forum](https://forum.lvgl.io/) - Official community forum for discussions, help, and showcasing projects.
- [LVGL Blog](https://blog.lvgl.io/) - Official blog with monthly newsletters, release notes, and announcements.
- [lv_demos](https://github.com/lvgl/lv_demos) - Extended demo applications showcasing advanced features and use cases.
- [lvgl_project_creator](https://github.com/lvgl/lvgl_project_creator) - Official project generator to quickly bootstrap LVGL applications. *(LVGL 9.x branches)*
- [Online Demos](https://lvgl.io/demos) - Try LVGL directly in the browser with interactive demos.

## Ports

### PC Simulators

- [lv_port_pc_vscode](https://github.com/lvgl/lv_port_pc_vscode) - PC simulator project using VS Code and SDL.
- [lv_port_pc_eclipse](https://github.com/lvgl/lv_port_pc_eclipse) - PC simulator project using Eclipse CDT and SDL. Recommended on Linux and Mac.
- [lv_port_pc_visual_studio](https://github.com/lvgl/lv_port_pc_visual_studio) - Visual Studio project for Windows development.

### Linux

- [lv_port_linux](https://github.com/lvgl/lv_port_linux) - LVGL configured to work with Linux framebuffer (fbdev), DRM/KMS, Wayland, X11, and SDL2.

### ESP32

- [lv_port_esp32](https://github.com/lvgl/lv_port_esp32) - LVGL ported to ESP32 including various display and touchpad drivers.
- [lvgl_esp32_drivers](https://github.com/lvgl/lvgl_esp32_drivers) - Display and touch controller drivers for ESP32.
- [esp32_smartdisplay](https://registry.platformio.org/libraries/rzeldent/esp32_smartdisplay) - PlatformIO library supporting many ESP32 smart displays with LVGL.

### STM32

- [lv_port_riverdi_101-stm32h7](https://github.com/lvgl/lv_port_riverdi_101-stm32h7) - LVGL port for Riverdi 10.1" display with STM32H7, using LTDC and SDRAM framebuffers.

### Arduino

- [lv_arduino](https://github.com/lvgl/lv_arduino) - Legacy Arduino wrapper repository (archived/obsolete). *(LVGL 7.x legacy)*

### Drivers

- [lv_drivers](https://github.com/lvgl/lv_drivers) - TFT display and touch pad drivers for LVGL, including fbdev, DRM, SDL, X11, and Wayland backends.

## Language Bindings

### C++

- [lv](https://github.com/aptumfr/lv) - Modern C++20 zero-cost, type-safe, header-only bindings with fluent API, reactive state management, and 35 wrapped widgets.
- [lv_binding_cpp](https://github.com/lvgl/lv_binding_cpp) - Official C++ binding for LVGL (WIP).
- [lvglpp](https://github.com/vpaeder/lvglpp) - Comprehensive C++17 wrapper with classes for most LVGL features.

### Python

- [lv_binding_micropython](https://github.com/lvgl/lv_binding_micropython) - Official MicroPython bindings with auto-generated API. Runs on ESP32, STM32, Unix, and more.
- [lv_micropython](https://github.com/lvgl/lv_micropython) - MicroPython fork with LVGL bindings for embedded devices, Unix, and JavaScript.
- [lvgl_micropython](https://github.com/lvgl-micropython/lvgl_micropython) - Community-driven LVGL MicroPython spinoff focused on simpler builds, broader drivers, and device support. *(Community-maintained; LVGL version depends on branch/port)*
- [PikaScript](https://docs.lvgl.io/master/integration/bindings/pikascript.html) - PikaScript binding for LVGL, ultra-lightweight Python-like scripting. *(LVGL master docs / current)*

### Rust

- [lv_binding_rust](https://github.com/lvgl/lv_binding_rust) - Official Rust bindings. Safe, idiomatic, `#![no_std]` compatible, integrates with embedded-graphics. Available on [crates.io](https://crates.io/crates/lvgl).

### JavaScript

- [lv_binding_js](https://github.com/lvgl/lv_binding_js) - Official React-style JavaScript bindings using virtual DOM to manipulate LVGL UI components.
- [lv_web_emscripten](https://github.com/lvgl/lv_web_emscripten) - LVGL ported to Emscripten to run in the browser as JavaScript.

### Lua

- [luavgl](https://github.com/XuNeo/luavgl) - Optimized LVGL Lua binding.

### Berry

- [lv_binding_berry](https://github.com/lvgl/lv_binding_berry) - Official binding for Berry, used in Tasmota for smart home devices.

### Zig

- [zlvgl](https://github.com/vesim987/zlvgl) - LVGL binding for Zig.
- [pinephone-lvgl-zig](https://github.com/lupyuen/pinephone-lvgl-zig) - LVGL for PinePhone and WebAssembly with Zig and Apache NuttX RTOS.

### Go

- [go-lvgl](https://github.com/bjwschaap/go-lvgl) - LVGL Go bindings using CGO, tested on Raspberry Pi 4 with touchscreen.

## GUI Editors and Design Tools

- [LVGL Pro (XML Editor)](https://lvgl.io/) - Official desktop app to build LVGL components and screens in XML, manage data bindings, translations, animations, and tests.
- [LVGL Online Viewer](https://viewer.lvgl.io/) - Run the editor in your browser, open GitHub projects, and share without setup.
- [SquareLine Studio](https://squareline.io/) - Drag and drop UI editor for LVGL. *(Note: LVGL ended collaboration with SquareLine in 2024, but the tool still supports LVGL.)*
- [NXP GUI Guider](https://www.nxp.com/design/design-center/software/development-software/gui-guider:GUI-GUIDER) - Free GUI design tool by NXP enabling drag-and-drop UI creation with LVGL for NXP microcontrollers.
- [ESPHome Designer](https://github.com/koosoli/ESPHomeDesigner) - Visual drag-and-drop editor for ESPHome displays with LVGL support.

## Conversion Tools

- [Online Font Converter](https://lvgl.io/tools/fontconverter) - Free online tool to create C arrays from TTF/WOFF font files with configurable Unicode ranges and bpp.
- [lv_font_conv](https://github.com/lvgl/lv_font_conv) - Offline Node.js tool that converts TTF/WOFF/OTF fonts to compact bitmap format for embedded systems.
- [lv_utils](https://github.com/lvgl/lv_utils) - Convert images or system fonts to C arrays for LVGL.
- [lvgl_conv_tool](https://github.com/Dozingfiretruck/lvgl_conv_tool) - LVGL converter tool with both font and image conversion, written with PySide6.

## Tutorials and Courses

### Getting Started

- [Learn the Basics](https://docs.lvgl.io/master/intro/getting_started/learn_the_basics.html) - Official getting started guide from LVGL documentation. *(LVGL master docs / current)*
- [Getting Started with LVGL - EmbeddedExpertIO](https://blog.embeddedexpert.io/?p=2274) - Introduction and environment setup tutorial.
- [LVGL Tutorials for Arduino and ESP32](https://github.com/MarcoCiau/lvgl_tutorials) - Tutorial series about LVGL implementation using Arduino and ESP32.

### ESP32 Tutorials

- [LVGL on ESP32 CYD (Cheap Yellow Display)](https://randomnerdtutorials.com/lvgl-cheap-yellow-display-esp32-2432s028r/) - Getting started with LVGL on the popular ESP32-2432S028R board.
- [ESP32 TFT with LVGL: Weather Station](https://randomnerdtutorials.com/esp32-tft-lvgl-weather-station/) - Build a weather station using ESP32, TFT display, and LVGL.
- [ESP32 TFT with LVGL: Display BME280 Sensor Data](https://randomnerdtutorials.com/esp32-tft-lvgl-display-bme280-data-table/) - Display sensor data in tables using LVGL.
- [Mastering ESP32 with LVGL in PlatformIO](https://kafkar.com/projects/smart-home/mastering-esp32-2432s028r-with-lvgl-the-ultimate-beginners-guide-in-platform-io/) - Comprehensive beginner guide for ESP32-2432S028R with PlatformIO.

### STM32 Tutorials

- [Mastering Microcontroller: STM32-LTDC, LCD-TFT, LVGL (Udemy)](https://www.udemy.com/course/mastering-microcontroller-stm32-ltdc-lcd-tft-lvgl/) - Learn embedded graphics systems and LVGL on STM32.

### Arduino Tutorials

- [Creating GUIs with LVGL on Portenta H7](https://docs.arduino.cc/tutorials/portenta-h7/creating-gui-with-lvgl/) - Arduino official tutorial for building GUIs with LVGL.

### Online Courses

- [LearnLVGL Version 9 - MicroS Academy](https://microsacademy.ezycourse.com/course-detail/lvgl-version-9/11457/) - Dedicated course for embedded engineers to create UIs with LVGL v9.

## Books and eBooks

- [Learn LVGL: Build GUIs for ESP32 Projects](https://randomnerdtutorials.com/learn-lvgl-esp32-ebook/) - eBook covering GUI development for ESP32 using LVGL with Arduino IDE.

## Integrations

### PlatformIO

- [LVGL on PlatformIO Registry](https://registry.platformio.org/libraries/lvgl/lvgl) - Official LVGL library on PlatformIO.
- [LVGL PlatformIO Integration Guide](https://docs.lvgl.io/master/details/integration/frameworks/platformio.html) - Official documentation for PlatformIO setup. *(LVGL 9.x docs)*
- [pio-esp32-espidf-lvgl-example](https://github.com/maxgerhardt/pio-esp32-espidf-lvgl-example) - PlatformIO compilable example for ESP32 with ESP-IDF and LVGL.

### Arduino

- [LVGL Arduino Integration Guide](https://docs.lvgl.io/master/details/integration/frameworks/arduino.html) - Official setup guide for using LVGL with Arduino. *(LVGL 9.x docs)*

### ESP-IDF

- [LVGL ESP-IDF Integration Guide](https://docs.lvgl.io/master/details/integration/chip/espressif.html) - Official integration documentation for ESP-IDF projects. *(LVGL 9.x docs; includes 8/9 support notes)*

### Zephyr

- [LVGL Zephyr Integration Guide](https://docs.lvgl.io/master/details/integration/os/zephyr.html) - Official guide for integrating LVGL with Zephyr RTOS. *(LVGL 9.x docs)*

### STM32Cube

- [LVGL STM32 Integration Guide](https://docs.lvgl.io/master/details/integration/chip/stm32.html) - Official guide for STM32 integration (including STM32Cube workflows). *(LVGL 9.x docs)*

### ESPHome / Home Assistant

- [ESPHome LVGL Component](https://esphome.io/components/lvgl/) - Native LVGL integration for ESPHome smart home displays.
- [ESPHome LVGL Tips and Tricks](https://esphome.io/cookbook/lvgl/) - Cookbook recipes for LVGL in ESPHome.
- [esphome-modular-lvgl-buttons](https://github.com/agillis/esphome-modular-lvgl-buttons) - Modular LVGL button platform for ESPHome.

### Vendor SDKs

- [NXP MCUXpresso Integration](https://docs.lvgl.io/8.3/get-started/platforms/nxp.html) - LVGL integration with NXP MCUXpresso SDK, one-click setup with VG-Lite and PXP accelerator support. *(LVGL 8.x legacy docs)*
- [Renesas FSP](https://lvgl.io/boards) - Renesas evaluation kits with LVGL support and Dave2D GPU acceleration.
- [LVGL for reTerminal (Seeed Studio)](https://wiki.seeedstudio.com/reTerminal-build-UI-using-LVGL/) - Build UIs using LVGL on the reTerminal.

## Projects

### Smartwatches

- [InfiniTime](https://github.com/InfiniTimeOrg/InfiniTime) - Open-source firmware for PineTime smartwatch, built on FreeRTOS, LVGL, and NimBLE. Features notifications, heart rate, step counting, and OTA updates.
- [ESP32S3 GC9A01 LVGL Smart Watch](https://www.pcbway.com/project/shareproject/ESP32S3_GC9A01_LVGL_Smart_Watch_a614efc1.html) - Open-source smartwatch project using ESP32-S3 and round display.

### Weather Stations

- [M5Core2 Weather Dashboard](https://github.com/m5stack/M5Core2_Weather_Dashboard) - LVGL-based weather dashboard for M5Stack Core2.

### Dashboards

- [X-TRACK / Deck](https://lvgl.io/demos) - High-performance ESP32 dashboard featuring 60 FPS animations with LVGL on a 1.3" IPS display.

### Home Automation

- [ESPHome LVGL Weather Forecast Display](https://community.home-assistant.io/t/4-day-weather-forecast-display-using-lvgl/833898) - 4-day weather forecast display using LVGL in ESPHome with Home Assistant.

### Operating Systems

- [MicroPythonOS](https://micropythonos.com/) - Open-source MicroPython-based OS with LVGL UI, app model, OTA updates, and ESP32/desktop targets. *(Built on `lvgl_micropython`; LVGL version follows that stack)*

## Community

- [LVGL Forum](https://forum.lvgl.io/) - Official community forum for Q&A, showcase, and discussions.
- [LVGL GitHub Issues](https://github.com/lvgl/lvgl/issues) - Bug reports, feature requests, and implementation discussions.
- [LVGL on GitHub Topics](https://github.com/topics/lvgl) - Discover LVGL-related repositories on GitHub.
- [LVGL Services](https://lvgl.io/) - Commercial support, SLAs, consulting, and engineering assistance from LVGL maintainers.

## Contributing

Contributions welcome! Please submit a pull request or open an issue to add new resources.

Please make sure your contribution follows these guidelines:
- Search previous suggestions before making a new one to avoid duplicates.
- Use the following format: `- [Title](URL) - Description.`
- New categories or improvements to the existing categorization are welcome.
- Keep descriptions concise and meaningful.
