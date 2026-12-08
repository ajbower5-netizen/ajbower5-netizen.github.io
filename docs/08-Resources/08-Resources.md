---
title: Resources
---

## Overview
This page contains the final MPLAB X project used to test and operate the pet feeder dispense system.

## Final MPLAB X Project
WHat the Code does:
* Read a signal through RF6
* Runs the motor if it reads a 1 from RF6
* IF RB5 reads a 1 then the motor will go back and forward until RB5 reads a 0
* Once RF6 reads a 0 then the motor stops
* Once the motor stops then it will send a signal to RC0
* RF7 is to show that the board can recive a signal and turns on a led to show it is reading a signal

Download the final MPLAB X project ["here"](https://github.com/ajbower5-netizen/ajbower5-netizen.github.io/blob/141c1cbace7a4fefb902e8028de18b2bc2e3bd50/docs/08-Resources/Petfeeder_despencer.X.zips.zip)
