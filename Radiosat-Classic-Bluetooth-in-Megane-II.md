This page describes how to put a headunit from a Clio III Ph2 into a Megane II.

![Schematic](https://github.com/fparmentier/renaultstuff/blob/master/Diagrams/Wiring-Loom_Radiosat-Classic-Bluetooth-MeganeII.svg)


### R369 Multimedia connection behind dashboard

| ﻿Position | Code | Description                 | Destination                                   |
|----------|------|-----------------------------|-----------------------------------------------|
| 1        | MAN  | Ground                      | 563,12 261,A4 1959,7 Voltage regulator Ground |
| 11       | BPT  | +12V Switched               | 563,2 Voltage regulator In                    |
| 12       | 133B | CAN H Signal                | 563,18                                        |
| 13       | 133C | CAN L Signal                | 563,17                                        |
| 16       | 107W | Multimedia CAN H Signal     | 563,16 261,2 1959,1                           |
| 17       | 107X | Multimedia CAN L Signal     | 563,15 261,1 1959,2                           |
| 19       | 34AM | +12V 300mA Aerial Amplifier | Voltage regulator Out                         |
| 20       | BCP4 | +12V Battery                | 563,3 261,A8 1959,3                           |

### 325 Steeringwheel controls
| ﻿﻿Position | Code | Description               | Destination |
|----------|------|---------------------------|-------------|
| 2        | 34AT | Steeringwheel control IN1 | 563,9       |
| 3        | 34AR | Steeringwheel control L2  | 563,6       |
| 4        | 34AU | Steeringwheel control IN2 | 563,8       |
| 5        | 34AQ | Steeringwheel control L1  | 563,5       |
| 6        | 34AS | Steeringwheel control IN0 | 563,1       |
| 7        | 34AP | Steeringwheel control L0  | 563,4       |