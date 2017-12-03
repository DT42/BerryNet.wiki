# Installation Steps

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

If the installation is completed successfully, next step is to optionally [configure](https://github.com/DT42/BerryNet/wiki/Configuration) your BerryNet.

---
# Installation Fails

If the installation fails, you can

1. Check is it an [known issue](https://github.com/DT42/BerryNet/issues)
1. [Create an issue report](https://github.com/DT42/BerryNet/issues/new)
1. Share the problem with the [community](https://github.com/DT42/BerryNet/wiki/Troubleshooting)

and we will try our best to check it.

---
# Installation in The Future

We are packaging BerryNet and its dependencies to be Debian packages. The long-term goal is that user only needs to execute 

    $ sudo apt install berrynet