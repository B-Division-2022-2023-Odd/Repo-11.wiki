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
|03|Hinges|steel,rod|2cm long with have net bolts|6|
|04|Flipping boards|Acrylic sheet and plastic|(10x20)m,(10x10)m|4|
|05|Micro servo motor|-|10gm-cm,360|4|
|06|DC-Motor|-|12v,10rpm|4|
|07|Pinion(motor)|Steel|High strength,rough in circular shape|2|
|08|Rock|Steel|10m,Length|2|
|19|LED|-|2mm,high volt|2|
|10|Trey|Made up of plastic|(5x5x5x5)m|1|
|11|Nut and Bolts|Steel,Rod|its used on hinges|20|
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
 

6.4 MOTOR SIZING.
--------------------------------------------------------

Mass=Density * Volume

Mass= 1.18 * (25 * 8.5 * 0.5)

=125g i.e 0.125kg

TORQUE= Radius * Force

We Know That,

Force=Mass * Gravity

:.T1=8.5 * 0.125 * 9.8

:.T1=10.4125Nm

T1*Factor of safety

We Know that,

Factor of safety=1.5

:.T1 * 1.5=15.61875Nm ~ 16Nm

:.SERVO MOTOR 1 and 2= 100rpm

Mass=Density*Volume

Mass= 1.18 * (10 * 17 * 0.5)

=100.3g i.e 0.100kg

TORQUE= Radius*Force

We Know That,

Force=Mass*Gravity

:.T2=17 * 0.100 * 9.8

:.T2=16.70998Nm

T2 * Factor of safety

We Know that,

Factor of safety=1.5

:.T1 * 1.5 = 25.06497Nm ~ 25Nm

:.SERVO MOTOR 3, 4 and 5= 100rpm