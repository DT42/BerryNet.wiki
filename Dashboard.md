**IMPORTANT: This page is being updated and the content might not be 100% correct.**

Dashboard is the place for displaying BerryNet's status, and the default dashboard is [Freeboard](https://freeboard.io/) which is a browser-based dashboard.

# Open Dashboard on your computer

Open browser and enter the URL:

    http://<gateway-ip>:8080/index.html#source=dashboard.json

Your screen will look like

![](https://user-images.githubusercontent.com/292790/33527062-a79156cc-d80f-11e7-86d6-1b8911ddade8.png)

The timestamps of the upper-right data sources are "never", which means that dashboard can not get their status. This is because their default IPs are set to `localhost`, but their real IPs should be RPi's IP (BerryNet and these clients are running on the same RPi).

To fix this problem, please click each name of the data sources, and change MQTT broker's IP address to RPi's IP:

![](https://user-images.githubusercontent.com/292790/33527165-80398354-d811-11e7-8540-c9ac4e144163.png)

and press "SAVE" and "CANCEL" sequentially. There are two UX issues here:

1. Press "SAVE" but nothing will happen?

    After pressed "SAVE", the updates will will be saved correctly, but user will not get any feedback. This is a Freeboard's issue.

1. Press "SAVE" but the dialog still exist, and there is not "QUIT" or "EXIT"?

    You need to press "CANCEL" to leave the dialog. Because "SAVE" has beep pressed, your updates have been saved.

To make dashboard to use the new configuration, please save the configuration and reload it in the dashboard:

![](https://user-images.githubusercontent.com/292790/33527240-cbf5e03e-d812-11e7-95f3-be7d359ccfbb.png)

You will see that the clients' status can be displayed correctly:

![](https://user-images.githubusercontent.com/292790/33527267-5d5533fe-d813-11e7-8c3a-e2fc89734ae5.png)

Now your dashboard is ready to receive the inference results from BerryNet.

# Open Dashboard on RPi3 with touchscreen

Open browser and enter the URL:

    http://localhost:8080/index.html#source=dashboard.json

The default dashboard configuration file will be loaded.

# Open Dashboard with default configuration

If you want to open Freeboard with a configuration directly instead of clicking "LOAD FREEBOARD", here are the steps

1. Rename your config file to `dashboard.json`

    ```
    rpi $ mv <your-freeboard-config> dashboard.json
    ```

1. Copy `dashboard.json` to `/usr/lib/berrynet/dashboard/www/freeboard/`

    ```
    rpi $ sudo cp dashboard.json /usr/lib/berrynet/dashboard/www/freeboard/
    ```

1. Open browser with the URL: `http://localhost:8080/index.html#source=dashboard.json`
    * If you open browser on your computer, remember to change `localhost` to RPi's IP address.

# Frequent Questions

* Q1: I can not see anything on dashboard?
* A1: If the data sources look like:

    ![](https://user-images.githubusercontent.com/292790/33527319-1f812c3a-d814-11e7-831b-70158c7c88f8.png)

    please follow the steps in [this section](https://github.com/DT42/BerryNet/wiki/Dashboard/_edit#open-dashboard-on-your-computer).

* Q2: The status of the data sources look good, but I still can not see anything on dashboard?
* A2: Please [open an issue](https://github.com/DT42/BerryNet/issues/new) and share RPi's system log (`/var/log/syslog`) with us. We will help check the issue.

* Q3: Can BerryNet support any other dashboard?
* A3: Yes, if a dashboard supports MQTT, BerryNet can support it technically. Please [share](https://github.com/DT42/BerryNet/wiki/Troubleshooting-And-Questions) your favorite dashboard with the community, and we can try to integrate it into BerryNet.

# Customization

For more details about configuration (e.g. how to add widgets), please refer to [Freeboard project](https://github.com/Freeboard/freeboard).