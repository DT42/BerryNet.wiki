# Goal

This tutorial will share how to create a simple surveillance system in your home.

# Hardwares

In this tutorial, we will use these HWs:

* Raspberry Pi 3
* RPi camera v2

# Setup

After followed the steps in [[Installation]] and [[Configuration]], your RPi3 should be ready to run BerryNet.

# Run BerryNet as Surveillance Application

## Launch BerryNet

Let's start BerryNet and check its working status

```
$ berrynet-manager start
$ berrynet-manager status
```

All the services' status should be "active (running)":

![](https://user-images.githubusercontent.com/292790/33604650-572b71b8-d97c-11e7-883c-ac3b217a526e.png)

Now BerryNet is ready to connect with clients.

## Launch Dashboard Client

Please refer to the [open dashboard on your computer](https://github.com/DT42/BerryNet/wiki/Dashboard#open-dashboard-on-your-computer) section in the [[Dashboard]] document for the details.

## Launch Camera Client

Start to capture video stream from the onboard RPi camera:

```
$ mosquitto_pub -h localhost -t berrynet/event/camera -m stream_boardcam_start
```

The dashboard will keep updating the inference image and text results on it:

![](https://user-images.githubusercontent.com/292790/33605957-5e57336e-d981-11e7-947c-ec89b1ad30eb.png)

Please refer to the [[Cameras]] document for more details.

## Next

To stop the system, you can execute

```
$ berrynet-manager stop
```

If you want to do some data analysis, you can also enable [[Data Collector]] to collect the inference results.

Hoping that this starting point can help you create your own interesting project!