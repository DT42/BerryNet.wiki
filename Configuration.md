# For BerryNet v3

Default configuration is installed in `/etc/supervisor/conf.d/berrynet-darknet.conf`. Configuration describes what are the services consisting of the AI application.

Configuration examples are available in `<berrynet-dir>/config/supervisor/conf.d/`.

## Raspberry Pi Configurations

If you install BerryNet by image, RPi configurations will have been set.

If you install BerryNet from source, please configure RPi by the steps:

1. Open `raspi-config` in terminal

    ```
    rpi $ sudo raspi-config
    ```

1. Enable RPi camera

    ```
    5 Interfacing Options
    `-- P1 Camera
        `-- Yes
    ```

1. Enable GL Driver

    ```
    7 Advanced Options
    `-- A7 GL Driver
        `-- G2 GL (Fake KMS)
    ```

1. (Optional) Enable SSH

    ```
    5 Interfacing Options
    `-- P2 SSH
        `-- Yes
    ```

1. (Optional) Change locale from UK to US

    ```
    4 Localisation Options
    `-- I1 Change Locale
        `-- Cancel en_GB.UTF-8 and select en_US.UTF-8
            `-- Choose en_US.UTF-8 as default locale
    ```

1. (Optional) Change keyboard layout from UK to US

    ```
    4 Localisation Options
    `-- I3 Change Keyboard Layout
        `-- Generic 105-key (Intl) PC
            `-- English (US)
                `-- The default for the keyboard layout
                    `-- No compose key
                        `-- No X server termination hotkey
    ```

# For BerryNet v2

All the configurations are in `config.js`.

* Choose AI Engine.

  * Two types of AI engines currently: object classifier and object detector.

* Client Configurations

  * Please refer to [BerryNet clients](https://github.com/DT42/BerryNet/wiki) for more details.

* MQTT topics.