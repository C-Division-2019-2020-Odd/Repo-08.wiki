## SPRINT 1 :
## A) SUB SYSTEM NAME :
  Time Display Unit.
 
## B) FABRICATION PLAN:
| Part | Off the shelf part/ Custom made part | Type of material  | Fabrication process needed |  Approximate time needed| 
|------|--------|--------|--------|---------|
| 1. | L-shaped motor Holder | Acrylic sheet | L-clamp placement or use gluegun| 20 minutes |
| 2.| Rod as shaft for each motor | Nylon rod | lathe machine | 15 minutes |
|3.| Magnets | Neo-dynium magnets | --- | 10 minutes | 
|4. | hour needle | steel | cutting | 20 minutes |
|5. | minutes needle | steel | cutting | 20 minutes |

## C) Interaction aspect details : 
|Subsystem number 1 ( Time display unit)  |  subsystem no 2(sound generating unit) |
|------|--------|
|Energy Interaction | 0 |
|Data Interaction | 1 | 
|Material Interaction | 0 | 
|Spatial Interaction | 1 |

Reasons:
* Data interaction : because the minutes needle completes its 360 degree rotation the IR sensor detects it and then the sound generating process takes place.

* Spatial interaction : because the buzzer makes sound as soon as the minutes needle finishes its 360 degree rotation.
 

## D) PROGRAM for the Subsystem 1 individually:
![hour](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(19).png)

![minute](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(21).png)

## E)  BUILT Subsystem 1 Image:
![subsys1](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(17).png)
 
## SPRINT 1 TESTING PHASE:
## FUNCTIONALITY TESTING REPORT :
|SI.NO|Planned inputs for the function| Test procedure| Expected output| Actual output| PASS/FAIL|
|----|----|----|----|----|-----|
|1.|  Minute needle rotation| checking the minute hand rotation with real time reference | real time and the prototype needle are at same position | the prototype needle and real time clock are at same position after a while | PASS |
|2.| IR sensor detection | check whether the IR sensor detects minute hand every hour | the IR sensor is expected to identify minute needle as an obstacle and thus function | the IR sensor detects the minutes needle after every hour | PASS|
|3. | Hour needle rotation |  check whether hour needle rotates by 30 degree| the hour needle is expected to rotate by 30 degree after the IR sensor detects minutes needle after every hour| After the IR sensor detects the minutes needle as an obstacle the hour needle does step by 30 degree | PASS |





## SPRINT 2 :
## A) SUB SYSTEM NAME :
 Sound generating Unit.
## FABRICATION PLAN:
| Part | Off the shelf part/ Custom made part | Type of material  | Fabrication process needed |  Approximate time needed|
|------|--------|--------|--------|---------|
| 1. |piezo buzzer | --- | -----| 5 minutes |

## PROGRAM for subsystem 2:
![subsys2](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(24).png)


## Built subsystem 2 Image:
![subsys2](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(16).png)

## SUBSYSTEM 2 TESTING PHASE 
## FUNCTIONALITY TESTING REPORT ( for subsystem 2 ) :
|SI.NO|Planned inputs for the function| Test procedure| Expected output| Actual output| PASS/FAIL|
|----|----|----|----|----|-----|
|1.| give an input pin for piezo buzzer, delay| check whether the sound/beep is generated | a sound is expected to be generated after certain given delay | A beep/sound is heard after the given delay accordingly | PASS | 

## INTEGRATION TEST :
   The subsystem 1 and subsystem 2 of the clock work perfectly after integration of the programs. None of the subsystem creates a problem either. Time is also displayed properly as compared to real time as well.

## PERFORMANCE TEST : 
 Model has passed the performance test ( for about 1.5 hours in first test and 2 hours in the next)  and is capable of running easily for hours without external interference.

## FINAL PROTOTYPE PROGRAM :
![final program](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Screenshot%20(25).png)

# Prototype Image
![final](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/SCREEN.jpg)