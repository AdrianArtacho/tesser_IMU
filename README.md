# HyperIMU + MaxMSP

In order to use [HyperIMU](https://play.google.com/store/apps/details?id=com.ianovir.hyper_imu&hl=en&gl=US) inside ableton Live you can use the custom device [tesser_IMU](https://bitbucket.org/AdrianArtacho/tesser_imu) device.

---

## Setting Up *Ableton Live*

Download these custom MaxForLive devices:

> - [Tesser_IMU.amxd](https://drive.google.com/file/d/1tBKkyioZd4x-Q4ljIbRpeW2o0rO5PxXl/view?usp=sharing)
> 
> - [Map-8.amxd](https://drive.google.com/file/d/1Szf8003mJ5wH3KxKJW5d3QZqBFj4qAvp/view?usp=sharing)

You can ad them to a Live set just *dragging & dropping* it on a midi track.

![track.png](images/track.png)

It is important that `Map-8` goes *after* `tesser_IMU`, so that the midi flows from the latter into the first one.

---

### Install HyperIMU

Install [HyperIMU](https://play.google.com/store/apps/details?id=com.ianovir.hyper_imu&hl=en&gl=US) (if you have an android Smartphone) on your device.

---

### Set up HyperIMU

Use the information shown on the `tesser_IMU` device to set the *HyperIMU* App. 

![](images/public_a.png)

The most important settings are:

> **Protocol**: UDP
> 
> **IP address**: (see `tesser_IMU` device info)
> 
> **Port Number**: 2055 (default)

---

## Choose sensors

1. Go to HyperIMU's Menu. 

2. Enter **Sensors List**, and choose the sensor(s) of your choice (for example *gyroscope*)...

3. Turn on HyperIMU to start receiving data by pressing to start...

![public_b](images/public_b.png)

---

You will notice that data begins to be displayed in the device (on the following picture the first 6 sliders are receiving data).

![sliders](images/sliders.png)

Then choose which parameters you want to use (in the previous picture `1z` and `2x`).

---

The parameters `1z` (24 CC) and `2x` (104 CC) go as midi data into the `Map-8` device (knobs 3 and 5 in the following picture).

![Map-8](images/map-8.png) 

---

Press then on the `[ Map ]` buttons to map a parameter to a GUI element of any other device (filter parameters, etc.). 

![mapping](images/mapping.png)

---