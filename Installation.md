Here are the steps to install BerryNet on RPi:

1. Get BerryNet source codes

    ```
    $ git clone https://github.com/DT42/BerryNet.git
    $ cd BerryNet
    ```

1. Execute installation script

    ```
    $ ./configure
    ```

The installation will take a while.

---
We are packaging BerryNet and its dependencies to be Debian packages. The long-term goal is that user only needs to execute 

    $ sudo apt install berrynet