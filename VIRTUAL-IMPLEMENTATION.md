## SUBSYSTEM 1 : (For Time Display)
![subsystem 1](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/subsystem1.png)

## SUBSYSTEM 2 : (For Sound Generation)
![subsystem 2](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/PIEZO.jpg)

## FINAL 3D MODEL 
![Final Model](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/FINALWITHPIEZO.jpg)

## CIRCUIT:
## For Subsystem number 1: (Two unipolar Stepper motor with IR sensor)
![subsys1flow](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/sub1Screenshot.png)

## For Subsystem number 2: ( A Piezo Buzzer)
![subsys2flow](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/subsys2screenshot.png)

## Final Combined Circuit For the Prototype:
![finalflowchart](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/subfinalscreenshot.png) 

## FLOW CHARTS:
## Flow chart for subsystem number 1:
![flow1sc](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/flow1Screenshot%20(10).png)


## Flow Chart for subsystem number 2:
![flow2chart](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/flow2shot%20(8).png)

## Final Flow chart:
![finalflow](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/finalScreenshot%20(13).png)


## Bill Of Materials :  
|SI | Part name | Material of the part | Description | Quantity | Fabrication process |
|----|---------|---------|------------|-------|--------|
|1   | stepper motor | -- |        |   2   |  -- |
|2 | Minute shaft | Nylon rod | 14 cm | 1 | Lathe machine |
|3| Minute needle | Acrylic sheet/foam | 12 cm | 1 |   | 
|4 | Hour Shaft |  Nylon rod | 14 cm | 1 | Lathe machine |
|5 | Hour needle | Acrylic sheet/foam | 4.2 cm | 1 |    |
|6|  Minute dial| Foam  |  R= 15 cm | 1 | Cutting
|7| Hour dial | Foam  | R = 6 cm | 1 |Cutting |
|8| Base of clock | Acrylic sheet | 25 cm * 35 cm | 1 | Laser cutting |
|9| Body of clock | Foam | 25 cm * 35 cm | 2 | cutting
|10| Front frame only | foam  | 35 cm * 35 cm | 1 | cutting | 
|11| knob (time setting )| Acrylic sheet | R = 1.5 cm | 2 | --  |
|12| Rubber for knob |  --- | 3-4 cm | 1 |  --  |
|13| Micro controller | Arduino mega | AT2560 | 1 | ---| 
|14| tweeter |  -- | -- |  --  |
|15|wall adapter| ---| ----|----|
|16|usb cable A to B | --- |-- | --- |
|18| shaft | nylon rod |9 mm (6 cm) | 4 | Cutting | 
|19| L clamp | steel  | 1 inch | 12 | --- | 
|20|  nut | ---  | M3 : 4MM | 12 + 32 | --- |
|21| bolt |---| M3 : 15 MM | 12 + 36 | --- |
|22| sheet metal | --- | 10*10 cm | 1 | cutting |
|23| foam sheet( 8 mm)  | --- | 25*25 cm   | 2 | cutting |
|24| foam sheet( 8 mm)  | --- | 20*25 cm   | 2 | cutting |

## MOTOR SIZING:
 Number of motors used in our mechanical clock are mentioned below:

| SI.no|  Number of Motors used | Placement of motors |  Selected Motor type|
|---|----|----|----|
|1. |  1  | Hour needle rotation (Behind hour dial)  | Uni-polar stepper motor  |
|2. |  1  | Minute needle rotation ( Behind Minute dial) | Uni-polar stepper motor |

| SI.no|  Motors used |  motor rated voltage | Insulated power|
|---|----|----|----|
| 1.| Stepper motor | 5 V | 600 VAC |

## JUSTIFICATION :
  Mass of the each 6 cm nylon rod (9 mm)  = 0.044 kg
  for each motor there are two nylon rods so : (0.044*2) = 0.088 kg
  Mass 0f each magnet is 0.03 kg
  Mass of two magnets = 0.06 kg
  Mass of Hour needle :6 gram : 0.006 kg
  Mass of Minutes needle :15 gram : 0.015 kg
So, Torque = total mass(kg)*Radius of nylon rod(mm)

## MOTOR 1: ( Minute needle connection)
  =  Mass of two nylon rods + mass of two magnets + Mass of the respective needle
  = 0.088 kg + 0.06 kg + 0.015 kg
   = 0.163 kg

   Total force = total mass*friction(static friction between nylon and stepper shaft made of steel)
                =0.163(0.4)
                =0.0652 N
  Load Torque = Total force*radius of nylon rod 
                 = 0.0652*0.9 cm 
                  =0.0586 kg-cm

## MOTOR 2: ( Hour needle connection)
  = Mass of two nylon rods + mass of two magnets + Mass of the respective needle
  0.088 kg + 0.06 kg + 0.006 kg
  =0.154 kg

    Total force = total mass*friction(static friction between nylon and stepper shaft made of steel)
            = 0.154(0.4)
            = 0.061 N
     Load Torque = Total force*radius of nylon rod 
             = 0.061*0.9cm
              =0.055 kg-cm