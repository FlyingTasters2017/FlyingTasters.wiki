The technical documentation reflects the design decisions made during the development of FlyingTasters. Two different approaches were followed, a top-down and a bottom-up approach, both aiming to have similar results and contributing to each other during the development phase. Integration between them is still an ongoing task.

## Terminology

In order to prevent confusion about certain terms you can check the [**Glossary**](Glossary) with the most used terms in the FlyingTasters project. Also, find the list of the most relevan [**Acronyms**](acronyms).


## Top-down approach

The Top-down approach of the FlyingTasters reflects its system architecture, with three concurrent processes that take care of accessing the data in the drones and the sensors, and producing the necessary commands that enable the formation flight.

To control those concurrent processes, FlyingTasters uses "supervisor" TASTE functions.

![dummyWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dummy_sharedWM.JPG)

## Bottom-up approach

The Bottom-up approach of the FlyingTasters reflects an agile development on its functions . . . 