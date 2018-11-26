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
| 6        | 34AS | Steeringwheel control IN0 | 563,10      |
| 7        | 34AP | Steeringwheel control L0  | 563,4       |

### 653 Interior display
| ﻿PIN | Code | Clio III Ph2 | Megane III | Kangoo II | Trafic II | Twingo II Ph2 | Koleos I |                                               |                                         |
|-----|------|--------------|------------|-----------|-----------|---------------|----------|-----------------------------------------------|-----------------------------------------|
| 1   | 34HY | *            | *          | *         | *         | *             | *        | Multimedia Stop/Start Control                 | 261,5                                   |
| 2   | BT5  | *            | *          | *         | *         | *             | *        | +12V Switched                                 | R369,11                                 |
| 3   | BCP4 | *            | *          | *         | *         | *             | *        | +12V Battery                                  | R369,20 261,A4 1959,3 Voltage regulator |
| 4   | 34AP | *            | *          | *         | *         | *             | *        | Steeringwheel control L0                      | 325,7                                   |
| 5   | 34AQ | *            | *          | *         | *         | *             | *        | Steeringwheel control L1                      | 325,5                                   |
| 6   | 34AR | *            | *          | *         | *         | *             | *        | Steeringwheel control L2                      | 325,3                                   |
| 7   | 34AO | *            | *          | *         |           |               |          | Steeringwheel control L3                      |                                         |
| 8   | 34AU | *            | *          | *         | *         | *             | *        | Steeringwheel control IN2                     | 325,4                                   |
| 9   | 34AT | *            | *          | *         | *         | *             | *        | Steeringwheel control IN1                     | 325,2                                   |
| 10  | 34AS | *            | *          | *         | *         | *             | *        | Steeringwheel control IN0                     | 325,6                                   |
| 11  | 34HU | *            | *          | *         | *         | *             | *        | Multimedia Wake-Up Signal                     | 261,6 1959,4                            |
| 12  | NAM  | *            | *          | *         | *         | *             | *        | Ground                                        | R369,1 261,A8, 1959,7 Voltage regulator |
| 13  |      |              |            |           |           |               |          |                                               |                                         |
| 14  | 96C  |              |            | *         |           |               |          | + Driver's Seatbelt Reminder Light            | 1601,4                                  |
| 15  | 107X | *            | *          | *         | *         | *             | *        | Multimedia CAN L Signal                       | R369,17 261,1 1959,2                    |
| 16  | 107W | *            | *          | *         | *         | *             | *        | Multimedia CAN H Signal                       | R369,16 261,2 1959,1                    |
| 17  | 137G | *            | *          | *         | *         | *             | *        | CAN L Signal                                  | R369,13                                 |
| 18  | 137H | *            | *          | *         | *         | *             | *        | CAN H Signal                                  | R369,12                                 |
| 19  | 60PC | *            | *          | *         |           |               |          | Passenger Airbag Off Warning Light Control    | 1601,1                                  |
| 20  | 60PB | *            | *          | *         |           |               |          | Passenger Airbag Off Warning Light + Feed     | 1601,2                                  |
| 21  | 96L  | *            | *          | *         |           |               |          | Driver's Seatbelt Reminder Light Control      | 1061,3                                  |
| 22  | 60PD |              | *          |           |           |               |          | Passenger Airbag On Warning Light Control     |                                         |
| 23  | 47C  |              |            |           | *         |               |          | External Temperature Sensor + Signal          |                                         |
| 24  | 47D  |              |            |           | *         |               |          | External Temperature Sensor Zero Volts Signal |                                         |

### 261
#### ISO Connectors
| ﻿Position | Code | Description           | Destination                                   |
|----------|------|-----------------------|-----------------------------------------------|
| A4       | BCP4 | +12V Battery          | R369,20 563,3 1959,3                          |
| A8       | NAM  | Ground                | R369,1 563,12 1959,7 Voltage regulator Ground |
| B1       | 34D  | Right Rear Speaker +  | 189,1                                         |
| B2       | 34C  | Right Rear Speaker -  | 189,2                                         |
| B3       | 34E  | Right Front Speaker + | 191,1 365,1                                   |
| B4       | 34F  | Right Front Speaker - | 191,2 365,2                                   |
| B5       | 34G  | Left Front Speaker +  | 192,1 366,1                                   |
| B6       | 34H  | Left Front Speaker -  | 192,2 366,2                                   |
| B7       | 34A  | Left Rear Speaker +   | 190,1                                         |
| B8       | 34B  | Left Rear Speaker -   | 190,2                                         |

#### Mini ISO Connectors
| ﻿Position | Code | Description                       | Destination           |
|----------|------|-----------------------------------|-----------------------|
| 1        | 107X | Multimedia CAN L Signal           | 563,15 1959,2 R369,17 |
| 2        | 107W | Multimedia CAN H Signal           | 563,16 1959,1 R369,16 |
| 5        | 34HY | Multimedia Stop/Start Control     | 563,1                 |
| 6        | 34HU | Multimedia Wake-Up Signal         | 563,11 1959,4         |
| 13       | 107F | Multimedia Microphone Signal      | R675,2                |
| 14       | 107G | Hands Free Telephone Microphone + | R675,3                |
| 15       | 107J | Telephone Microphone Screening    | R675,1                |
| 17       | 34EC | + Line In Right                   | 1959,2                |
| 18       | 34EE | + Line In Left                    | 1959,3                |
| 19       | 34ET | - Line In                         | 1959,7                |
| 20       | TB37 | Line In Shielding                 | 1959,6                |