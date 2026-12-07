---
title: Power Budget
---

## Overview
The power budget was helping me choose the correct power plug and regulator to run the system that were going to be on the board. This is also to organize which component needs which line so we don't accidently fry any of the components when powering the board. With the motor and servo motor, I want to give them the necessary power needed to run while still using the less amount of powered rails. Sense the curiosity Nano board and the FAN8100N are able to run at 5 volts rail and the minimum for the servo is also 5 volts, I made the servo motor run on 5 volts and put the motor on a 9 volt rail so it has the power needed to run if the load was high than expected. For the FAN8100N, seen I was only using on side of the component, then we can only worry about half the current needed to run the part. 

> Capture your power budge as a image to display. Take time to get clean breaks and a well organized layout.

<img width="728" height="608" alt="image" src="https://github.com/user-attachments/assets/915e6209-93ff-4b7f-84d1-c93b410244ab" />

<img width="731" height="732" alt="image" src="https://github.com/user-attachments/assets/a2b5c458-50ac-4b48-8e88-adb9e518de49" />

<img width="727" height="557" alt="image" src="https://github.com/user-attachments/assets/109ea139-0bfb-4c7a-a2a4-c94fd2e61c44" />

## Conclusions

With what I went over in the power budget, the power plug needed to run this circuit is 9 volts and 3 amps while the regulator needed is 5 volts and 3 amps. Now there are minor components not in this part of the power budget sheet but I consider that fact by focusing on the max amps because most of the time running not all the systems are going to be running at once but in different parts.

From the prepare Power Budget, .....

## Resouces

The power budget as a PDF download is available [*here*](https://github.com/ajbower5-netizen/ajbower5-netizen.github.io/blob/main/docs/05-Power-Budget/Power%20Budget%20-%20Sheet1.pdf), and a Microsoft Excel Sheet [*here*](https://github.com/ajbower5-netizen/ajbower5-netizen.github.io/raw/refs/heads/main/docs/05-Power-Budget/Power%20Budget.xlsx).
