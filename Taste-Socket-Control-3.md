Prototype for communication using the socket-client v3  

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

* **pulse[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **pixyPulse[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **takeoff[RI]:** [cClient](#cClient)
* **displaySensor[RI]:** [gcs](#gcs)
* **rawdata[RI]:** [Pixycam](#Pixycam)
* **readStabilizerSendThrust [RI]:** [socketClient](#socketClient)