# CLAUDE.md

## Project Overview

**iotex-esp32-mrubyc** is an embedded Ruby (mrubyc) runtime environment for ESP32 microcontrollers. It enables writing IoT applications in Ruby by combining a lightweight mruby VM with C-level hardware abstraction layers for ESP32 peripherals.

The codebase is primarily maintained by Japanese developers; most code comments are in Japanese.

## Repository Structure

```
iotex-esp32-mrubyc/
├── main/                        # Application entry point and C HAL drivers
│   ├── main.c                   # app_main(), feature init, task creation
│   ├── component.mk             # Build rules (mrbc compilation of .rb -> .h)
│   ├── Kconfig.projbuild        # menuconfig feature toggles
│   └── mrbc_esp32_*.c/h         # C wrappers for ESP32 peripherals
│
├── components/
│   └── mrubyc/                  # mrubyc VM (git submodule)
│       ├── mrubyc_src/          # VM source (~43 C files)
│       └── mrubyc_mrblib/       # Ruby standard library (Array, Hash, String, etc.)
│
├── mrblib/                      # Application Ruby code
│   ├── loops/
│   │   └── master.rb            # Main event loop entry point
│   └── models/                  # Hardware wrapper classes
│       ├── gpio.rb              # GPIO abstraction
│       ├── pwm.rb               # PWM/LEDC control
│       ├── adc.rb               # Analog-to-digital converter
│       ├── i2c.rb               # I2C bus interface
│       ├── sht75.rb             # SHT75 temp/humidity sensor
│       ├── aqm0802a.rb          # AQM0802A LCD display driver
│       ├── rc8035sa.rb          # RC8035SA RTC module
│       └── irq_handler.rb       # Interrupt polling loop
│
├── example/                     # Example applications
│   ├── en/                      # English examples (master.rb.*)
│   └── ja/                      # Japanese examples (master.rb.*)
│
├── Makefile                     # Root build file (delegates to ESP-IDF)
├── partitions.csv               # Flash partition table
├── sdkconfig                    # ESP-IDF build configuration (generated)
├── .mrubycconfig                # mrubyc build settings
└── .ruby-version                # mruby-2.1.0
```

## Build System

This project uses the **ESP-IDF make-based build system**. It requires the ESP-IDF toolchain with `$IDF_PATH` set.

### Key Commands

```bash
make menuconfig    # Configure hardware features (GPIO, ADC, WiFi, etc.)
make build         # Compile firmware (C + Ruby bytecode)
make flash         # Flash to ESP32 via /dev/ttyUSB0 at 115200 baud
make monitor       # Open serial monitor
```

### Ruby Compilation Pipeline

Ruby files in `mrblib/` are compiled to bytecode during build:

1. `mrbc` compiler converts `.rb` files to `.h` header files containing bytecode arrays
2. Headers are `#include`d in `main/main.c`
3. Bytecode is loaded into the mrubyc VM via `mrbc_create_task()`

The build rule is defined in `main/component.mk`:
```
mrblib/*.rb  →  mrbc -E -B <name>  →  .h files with bytecode  →  linked into main.o
```

### Example Selection

Makefile targets symlink example files for quick testing:
```bash
make gpio-1       # English GPIO example
make gpio-1-ja    # Japanese GPIO example
make wifi         # WiFi example
make adc          # ADC example
# Also: gpio-2, i2c, pwm (with -ja variants)
```

## Hardware Feature System

Features are toggled via `make menuconfig` and guarded by `CONFIG_USE_ESP32_*` preprocessor macros in `main/main.c`.

| Feature | Config Macro | C Module | Ruby Model |
|---------|-------------|----------|------------|
| GPIO | `CONFIG_USE_ESP32_GPIO` | `mrbc_esp32_gpio.c` | `gpio.rb` |
| PWM/LEDC | `CONFIG_USE_ESP32_LEDC` | `mrbc_esp32_ledc.c` | `pwm.rb` |
| ADC | `CONFIG_USE_ESP32_ADC` | `mrbc_esp32_adc.c` | `adc.rb` |
| I2C | `CONFIG_USE_ESP32_I2C` | `mrbc_esp32_i2c.c` | `i2c.rb` |
| WiFi | `CONFIG_USE_ESP32_WIFI` | `mrbc_esp32_wifi.c` | — |
| SNTP | `CONFIG_USE_ESP32_SNTP` (requires WiFi) | `mrbc_esp32_sntp.c` | — |
| HTTP Client | `CONFIG_USE_ESP32_HTTP_CLIENT` (requires WiFi) | `mrbc_esp32_http_client.c` | — |

All features default to **enabled** in `Kconfig.projbuild`.

## Architecture Patterns

### Adding a New Hardware Module

1. Create `main/mrbc_esp32_<feature>.c` and `.h` with C wrapper functions
2. Implement `mrbc_mruby_esp32_<feature>_gem_init()` to register C methods with the VM
3. Add `#include` and `gem_init()` call in `main/main.c` under a `CONFIG_USE_ESP32_*` guard
4. Add Kconfig option in `main/Kconfig.projbuild`
5. Optionally create a Ruby model in `mrblib/models/<feature>.rb`

### C-to-Ruby Binding Pattern

C functions are registered as Ruby class methods:
```c
// In mrbc_esp32_gpio.c
mrbc_define_method(0, mrbc_class_object, "gpio_set_level", c_gpio_set_level);
```

Ruby models wrap these into OOP interfaces:
```ruby
# In mrblib/models/gpio.rb
class GPIO
  def write(value)
    GPIO.set_level(@pin, value)
  end
end
```

### Interrupt Handling

Interrupts use a software polling approach: `irq_handler.rb` runs a loop checking GPIO pin states every 10ms via `__check_handler()`.

## Code Conventions

- **C naming**: `mrbc_esp32_<module>_<function>()` for HAL functions
- **Ruby encoding**: Files use `# coding: utf-8-hfs` header
- **Ruby style**: snake_case methods, class constants for hardware config
- **Comments**: Primarily in Japanese
- **Memory**: VM uses a 40KB static memory pool (`MEMORY_SIZE` in `main.c`)

## Dependencies

- **ESP-IDF**: Espressif IoT Development Framework (make-based build, not CMake)
- **mrubyc**: Lightweight Ruby VM (git submodule from `github.com/mrubyc/mrubyc`)
- **mrbc**: mruby compiler (must be available in PATH for Ruby bytecode compilation)
- **Ruby version**: mruby-2.1.0 (see `.ruby-version`)

## Flash Configuration

- **Flash size**: 4MB
- **Mode**: DIO, 40MHz
- **Serial port**: `/dev/ttyUSB0` at 115200 baud
- **Partitions**: NVS (24KB) + PHY (4KB) + factory app (2MB)

## Testing

There is no automated test suite. Validation is done manually by flashing example applications and observing serial output. The example apps in `example/en/` and `example/ja/` cover ADC, GPIO, I2C, PWM, SHT75 sensor, and WiFi functionality.

## Important Notes for AI Assistants

- Do not modify files under `components/mrubyc/mrubyc_src/` — this is the upstream VM source
- The `sdkconfig` file is generated by `make menuconfig`; do not edit manually
- Ruby code changes require a full `make build` to recompile bytecode
- The mrubyc submodule may not be initialized; run `git submodule update --init` if needed
- When adding new `.rb` files, ensure a corresponding `#include` and `mrbc_create_task()` call exists in `main/main.c`
