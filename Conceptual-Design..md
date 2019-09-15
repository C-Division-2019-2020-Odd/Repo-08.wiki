# Problem definition
Design a mechanical clock as light as possible which should be easily portable. It should also have a cubical design with a decent display. The size of the clock should be of 1.5ft x 1.5ft x 1.5ft. The clock should be designed within two months and within a budget of Rs 3500. Also the clock should contain only two hands.The clock should be visible in the dark hence should have glow in the dark hands. After every hour the clock should indicate the completion of the hour with the number of rings corresponding to the hour.
## **BLACK BOX**
* **Inputs**
1. Electrical Energy
2. Set time
* **Outputs**
1. Mechanical energy
2. Time
3. Sound

![black box](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/black3.png)




### List Of functions
1. Provide a provision for switch connection.
2. Proper frame design to contain the components and parts of the clock.
3. The frame should be removable so that it can be easily repaired.
4. A ticking sound by the clock even though the second's hand is absent.
5. The clock should be portable and the weight of its components should be as less as possible.
6. the hands of the clock should glow in the dark.
7. Indicate the presence of completion of the hours with the number of rings indicating the hour.
8. The clock should generate sound after the completion of every hour only during day time i.e PM (And not during the night time. 

 ### Functional Tree 
![Functional tree](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/funtree.png)

 ### User action and Machine behavior
|S.NO| USER INTERACTION| MACHINE BEHAVIOR|
|---|---------|---------------|
|1| Set the time| Convert the electrical energy|
|2| -------| display time as output|
|3|-----| generate seconds ticking sound even if the second's hand is absent|
|4|-----| generate sound after every hour corresponding to the number of hours (only during day time)|


 ### Glass Box Representation
![GLASS BOX](https://github.com/C-Division-2019-2020-Odd/Repo-08/blob/master/Untitled.jpg)

### MORPHOLOGICAL CHART
|S.NO |FUNCTIONS|MEAN 1| MEAN 2| MEAN 3|
|----|---------------|-------|------|-------|
|1|Glow in dark hands.| Glowing paint application.|Glow in dark sticker|--------|
|2|Generate sound| Bell | Buzzer |-------|
|3|Rotation of hands.| Gears | DC motor|Stepper motor|
|4|Portability| folding handle | Hard Grip Material | Top bar handle|
|5|Frame placement|Through magnet | screw and bolt | Super glue frame attachment|
|6| Weight factor of clock| less weighted outer frame |Less weighted inner components|-------|
|7| Decent display| Using Glass as display | Using fiber | ------|
|8| Indication of number of hours through rings as per the time| set through program | set mechanically |------|
