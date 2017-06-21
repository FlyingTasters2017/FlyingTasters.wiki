Welcome to **FlyingTasters** -the open source solution for [CrazyFlie](https://www.bitcraze.io/crazyflie-2/)formation flight developed by [TU-Eindhoven](https://www.tue.nl/) and [ESA](http://www.esa.int/ESA). This project is powered by the [TASTE](http://taste.tuxfamily.org/) tool chain.

This wiki is the mains source to documentation for developers working with (or contributing to) FlyingTasters project. If it is the first time you learn about FlyingTasters we recommend you check our Facebook [page](https://www.facebook.com/flyingtasters/).

## Quick navigation

| About | Terminology | Setup guide | Project map | Technical documentation |
|:-:|:-:|:-:|:-:|:-:|
| ![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/about200.png) | ![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dictionary200.png) | ![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/drone200.png)| ![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/compass200.png) | ![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/docs200.png) |
| [About](About) | [Terminology](Terminology) | [Setup guide](Setup-guide) | [Project map](Project-map) | [Technical documentation](Technical-documentation) |
| Introducing FlyingTasters, why we built it and its purpose | The concepts FlyingTasters is based on | A step-by-step guide to running FlyingTasters | A description of the contents inside the repository of FlyingTasters | Detailed documentation on FlyingTasters and its components |

## LICENSE

Licensed under the GNU GENERAL PUBLIC LICENSE, Version 3; you may not use this file except in compliance with the License. You may obtain a copy of the License at:

<https://www.gnu.org/licenses/licenses.html>

***

## 1. About

FlyingTasters is a solution that provides formation flight capabilities to a set of [CrazyFlie](https://www.bitcraze.io/crazyflie-2/) drones . It started as a colaboration between PDEng trainees from TU-Eindhoven and ESA developers. The goal of such collaboration was to use the [TASTE](http://taste.tuxfamily.org/) toolchain  during the process and result in a demo [link] presented to the public at the ESA open days.

In this repository you will find detailed description of:

* The rationale and design decisions used,
* the process to build your own FlyingTasters,
* the steps required in order to make changes and extend the FlyingTasters system.

## 2. Terminology

In order to prevent confusion about certain terms you can check [here](Glossary) a glossary with the most used in the FlyingTasters project. Also, find [here](acronyms) the list of the most relevant acronyms.

## 3. Tools and Technologies
## 4. Architecture of the system



### 4.1. Use cases

[here](use-cases)

### 4.2. [Requirements](requirements)
### 4.3. [System Architecture](System-Architecture)

We base our design on the idea of having three main concurrent processes: obtaining data from the drones, obtaining data from the mission sensors (camera) and producing commands to send to the drones.

## 5. Manuals
### 5.1. How to setup the project
#### 5.1.1. Getting the Radio dongle ready
#### 5.1.2. Getting the PixiCam ready
#### 5.1.3. Getting the Flight area ready
#### 5.1.4. Loading the right firmware on the drones
#### 5.1.5. Configuring the mission
#### 5.1.6. Adding drones to the system
### 5.2. Running FlyingTasters