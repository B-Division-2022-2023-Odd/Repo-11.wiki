6.1 FLOW CHART:
--------------------------------------------
6.1.1 Sensing process.
-----------------------------
![image](https://user-images.githubusercontent.com/119655396/213251343-5ec3d18f-4f5c-4ca9-8477-19ef593e47b3.png)


6.1.2 Folding Process
------------------------------------------
![image](https://user-images.githubusercontent.com/119655396/213251637-0f457387-0cc5-4202-877d-1779fbe4f6b5.png)

6.1.3 Despensing process.
---------------------------------------
![image](https://user-images.githubusercontent.com/119655396/213251809-eb69327a-e511-402d-b15c-a2034b044985.png)


6.2 BILL OF MATERIALS (BOM).
---------------------------------------------------------
|SL.NO|  PART NAME     |   MATERIAL WITH WHICH THE PART IS MADE UP OF  | DESRIPTION ABOUT PART  |  QUANTITY REQUIRED  |
|-----|----------------|-----------------------------------------------|------------------------|---------------------|
|01|Button|Plastic|Rough and high strength|1|
|02|PIR sensor|Plastic and glass fibers with electric materials|Rugged high speed sensor sensing the ranges up to 200m|2|
|03|Hinges|steel,rod|2cm long with have net bolts|5|
|04|Flipping boards|Acrylic sheet and plastic|(10x20)m,(10x10)m|4|
|05|Micro servo motor|-|10gm-cm,360|4|
|06|DC-Motor|-|12v,10rpm|4|
|07|Pinion(motor)|Steel|High strength,rough in circular shape|2|
|08|Rock|Steel|10m,Length|2|
|19|LED|-|2mm,high volt|2|
|10|Trey|Made up of plastic|(5x5x5x5)m|1|
|11|Net and Bolts|Steel,Rod|its used on hinges|20|
|12|Flipping Mechanism |made up of mechatronics|High strength and 2x2m, automatic despensing the cloths after folding process completed|1|3

6.3 Circuit Diagram.
--------------------------
6.3.1 Sensing Process.
![image](https://user-images.githubusercontent.com/119655396/214655051-15944d71-c6f2-44a7-ad07-ea89d2b06738.png)


6.3.2 Folding Process.
![WhatsApp Image 2023-01-25 at 23 54 13](https://user-images.githubusercontent.com/119655396/214651854-cdc33427-e863-4bae-8e3e-8ed02ec9801f.jpg)

6.3.3 Despensing Process.
![WhatsApp Image 2023-01-25 at 23 55 58](https://user-images.githubusercontent.com/119655396/214652497-6f471f7d-354e-48d3-9d1c-cf381c08f9c6.jpg)

6.3.4 Integrated Part of Cloth Folding Machine.
![image](https://user-images.githubusercontent.com/119655396/213926874-1e598482-4da0-46b8-a336-85cc0f353650.png)
 

6.4 Gear sizing.
--------------------------------------------------------

1.Flip board(left and right)
  height=0.01m
  length=0.4m
  width=0.25m 
Volume=(h*l*w)*2
Volume=(0.01*0.4*0.25)*2
    V1=0.002m^3

2.Flip board(on top)
  height=0.01m 
  length=0.3m
  width=0.25m
Volume=(h*l*w)
    V2=0.00075m^3

3.Flip board(fixed)
  height=0.01m
  length=0.3m
  width=0.25m
Volume=(h*l*w)
    V3=0.00075m^3

4.Gear
  Radius=0.025m
  Thickness=0.015m
  V4=(4/3)*3.14*(0.025)^3
  V4=0.0000156m^3

5.Rods
  Radius=0.01m
  h=0.5m
  V5=3.14*r^2*h
  V5=0.000157m^3

6.Despensing Box
  height=0.3m
  length=0.3m
  width=0.025m
  V6=0.00225m^3 


Mass: 
M1=density*V1
M1=1200*0.002
M1=2.4kg

M2=density*V2
M2=1200*0.00075
M2=0.9kg

M3=density*V3
M3=1200*0.00075
M3=0.9kg

M4=density*V4
M4=7800*0.0000156
M4=0.12168kg

M5=density*V5
M5=7800*0.000157
M5=1.2246kg

M6=density*V6
M6= 940*0.0225
M6=2.115kg

M=M1+M2+M3+M4+M5+M6
M=7.66kg

F=m*g
F=7.66*9.8
F=75.068N
F=u*m*g
F=0.6*7.66*9.8
F=45.04N

