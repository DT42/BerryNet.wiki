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

    * Choose `5 Interfacing Options` -> `P1 Camera` -> `Yes`

# For BerryNet v2

All the configurations are in `config.js`.

* Choose AI Engine.

  * Two types of AI engines currently: object classifier and object detector.

* Client Configurations

  * Please refer to [BerryNet clients](https://github.com/DT42/BerryNet/wiki) for more details.

* MQTT topics.