# Required components
* **Raspberry Pi 3 Modell B** 
[Amazon Link](https://www.amazon.de/Raspberry-Pi-Model-EU-Produktion/dp/B01CCM66YM/ref=sr_1_7?s=computers&ie=UTF8&qid=1510496481&sr=1-7&keywords=raspberry+pi+3&dpID=51szympuA4L&preST=_SY300_QL70_&dpSrc=srch)

* **Raspberry Case - OneNineDesign**
[Amazon Link](https://www.amazon.de/Raspberry-Pi-Geh%C3%A4use-OneNineDesign-bel%C3%BCftet/dp/B00W7S1BFG/ref=sr_1_1?ie=UTF8&qid=1510496435&sr=8-1&keywords=OneNineDesign&dpID=31r-qDTdCYL&preST=_SX300_QL70_&dpSrc=srch)

* **Jarolift 8 channel remote control TDRC-08W** )
[Jarolift Link](https://www.jalousiescout.de/Funktechnik-/-Funksteuerung/Auswahl-nach-Hersteller/Jarolift/Jarolift-Funkwandsender-TDRC-08W.html)

* **Step motor driver board ULN2003** [Amazon Link](https://www.amazon.de/DC-5V-Elektro-28BYJ-48-Modulplatine/dp/B00DGNO6PI/ref=pd_sim_107_2?_encoding=UTF8&psc=1&refRID=Q79CG1XPPN1YSFAM9N1P)

# Step by Step Instructions
1. Disasemble Jarolift remote control. 
2. Remove round cell battery
3. Soldering of wires to the function buttons of the remote control. (up, stop, down, channel +)
4. Soldering of wires to power supply (back side)
5. Slightly cut the housing to pass through the cables.
6. Reassemble the remote control
7. Connect the power supply of the remote control to the power supply of the driver board
8. Connect cables for the remote control functions to the outputs of the driver board
9. Connect the power supply of the driver board to the power supply of the raspberry. (+ = PIN 17 and ground = PIN 40)
10. Connect input pins of the driver board with raspberry gpios (e.g. PIN37, PIN35, PIN33, PIN31)