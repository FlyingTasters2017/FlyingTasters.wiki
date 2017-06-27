Prototype for communication using the socket-client v3 integrated with the PixyCam.

## Interface view

![interface view 3](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control3.PNG)

## Main functions

### cClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **takeoff [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### gcs

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **displaySensor[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Pixycam

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **processData[RI]:** [PixyProcess](#PixyProcess)
* **rawdata[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### PixyProcess

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **processData[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### socketClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **readStabilizerSendThrust [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

It has a similar functions to other prototypes of socketClient: [A](link-to-A), [B](link-to-B).

### supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **displaySensor[RI]:** [gcs](#gcs)
* **pulse[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **pixyPulse[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **rawdata[RI]:** [Pixycam](#Pixycam)
* **readStabilizerSendThrust [RI]:** [socketClient](#socketClient)
* **takeoff[RI]:** [cClient](#cClient)
