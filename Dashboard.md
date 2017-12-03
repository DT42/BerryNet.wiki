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


# Troubleshooting



# Customization

For more details about configuration (e.g. how to add widgets), please refer to [Freeboard project](https://github.com/Freeboard/freeboard).