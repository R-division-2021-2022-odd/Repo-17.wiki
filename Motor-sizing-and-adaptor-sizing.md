 ## Motor Sizing
There are total of 3 motors.

1 Stepper Motor & 2 Servo Motor.

1 stepper motors will be used in rotator.

1 Servo Motors will be used for slider.

We will be using the formula for Torque as:
T= MgD/2 (where M=mass, g=acceleration due to gravity, D=diameter)

## Subsystem 1:

### Servo motor:
F=mg=d*v*g
 =1*20*10^-3*10^-6*9.81
 =0.01962 N
T=F*r
  =0.1962 N

servo motor of 4.8V is used-Tower pro SG-90

### Stepper motor:

F=mg

 =1*10*10^-3*10^-6*9.81

 =
T=
stepper motor of 5V is used-28BYJ-48 Stepper motor is used.


## Adapter sizing 
servo motor,stepper motor,arduino,sensors and LED:5V,2A adapter is required

## Adapter sizing components used:
|sl.no|components|capacity|quantity|total capacity|
|-----|----------|--------|--------|--------------|
|1|Arduino|5V,100mA|1|100mA|
|2|Servo motor|4.8V,650mA|1|650mA|
|3|Servo motor|5V,650mA|1|650mA|
|4|LED|5V,30mA|10|300mA|
|5|Sensor|5V,60mA|8|480mA|

##  Total Rating:
|Voltage Rating|Current Rating|
|--------------|--------------|
|12V|600 mA|
|5V|2180 mA or 2.18 A|

## Applying Factor of Safety(FOS):
FOS=1.2

|Voltage Rating|Current Rating|
|--------------|--------------|
|12V|720 mA|
|5V|2616 mA or 2.616 A|


For our course project, we will be using 2 Adapters: 12V and 5V
Adapter 1: 12 V, 2 A
Adapter 2: 5 V, 3 A






