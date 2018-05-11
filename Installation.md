# Steps for JavaScript Codebase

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

If the installation is completed successfully, next step is to [configure](https://github.com/DT42/BerryNet/wiki/Configuration) your BerryNet.

---
# Steps for Python Codebase

1. Get BerryNet source codes

    ```
    $ git clone https://github.com/DT42/BerryNet.git
    $ cd BerryNet/berrynet
    ```

1. Build Python Wheel package

    ```
    $ python3 setup.py bdist_wheel
    ```

1. Install Wheel

    ```
    $ pip3 install dist/berrynet-<version>-py3-none-any.whl
    ```

    Note: Example clients are also included.

---
# Enable BerryNet Repository

Our goal is to push BerryNet SW components into Debian repository as many as possible. Before the process is completed, or some components will not be accepted because of Debian policy violation (e.g. close sourced Movidius SDK), you can install these SW components from [BerryNet repository](https://github.com/DT42/BerryNet-repo).

Steps to enable BerryNet repository:

1. Add repository source config

    ```
    $ sudo cat "deb [arch=armhf] https://raw.githubusercontent.com/DT42/BerryNet-repo/master stretch main" > /etc/apt/sources.list.d/berrynet.list
    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A3211A87D7ACFE23
    $ sudo apt-get update
    ```

---
# Meet Troubles

If the installation fails, you can

1. Check is it an [known issue](https://github.com/DT42/BerryNet/issues)
1. [Create an issue report](https://github.com/DT42/BerryNet/issues/new)
1. Share the problem with the [community](https://github.com/DT42/BerryNet/wiki/Troubleshooting)

and we will try our best to check it.

---
# In The Future

We are packaging BerryNet and its dependencies to be Debian packages. The long-term goal is that user only needs to execute 

    $ sudo apt install berrynet