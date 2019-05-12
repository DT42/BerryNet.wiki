# Goal

This tutorial will share how to create a simple surveillance system in your home.

# Hardwares

In this tutorial, we will use these HWs:

* Raspberry Pi 3
* RPi camera v2

# Setup

After followed the steps in [[Installation]], your RPi3 should be ready to run BerryNet.

# Run BerryNet as Surveillance Application

## Launch BerryNet

BerryNet starts an example detection application by default:

```
$ sudo supervisorctl status all
camera                           RUNNING   pid 12804, uptime 0:12:08
darknet-service                  RUNNING   pid 12800, uptime 0:12:11
freeboard                        RUNNING   pid 11981, uptime 0:20:46
```

All the services' status should be "RUNNING":

![](https://user-images.githubusercontent.com/292790/57577657-bddcb380-74ae-11e9-948c-7b09130a2b6f.png)

## Launch Dashboard Client

We will see the detection result on Freeboard by following the [steps 
in README](https://github.com/DT42/BerryNet#dashboard-freeboard).

If you are interested in more details, please refer to the [open dashboard on your computer](https://github.com/DT42/BerryNet/wiki/Dashboard#open-dashboard-on-your-computer) section in the [[Dashboard]] document.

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