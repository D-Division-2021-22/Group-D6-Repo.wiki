# CALCULATION :
## 1.BASE:

length=60 cm

width=60 cm

thickness=0.4 cm

v=60x60x0.4

 =1440 cm3

## 2.ROLLER:

radius=7.5 cm

thickness=0.4 cm

v=3.142x7.5x7.5x0.4

 =70.68 cm3

## 3.SUPPORT:

height=22.5 cm

thickness=0.4 cm

width=2.5 cm

v=22.5x0.4x2.5

 =22.5 cm3
  
## 4.BOX:

height=7.5 cm

width=0.4 cm

height=7.5 cm

v=(7.5x7.5x0.4x3)-22.5

  =45 cm3

## 5.ROLLER SUPPORT:

height=30 cm

thickness=0.4 cm

length=15cm

b=20 cm

v=0.5x15x10
=30 cm3

v=20x15x0.4
 =120 cm3

Total=120+30
     =150 cm3

### Total Volume
=1440+70.86+22.5+45+150
            =1728.36 cm3

### MASS:

Density*Volume

=1.15*2(70.68)
=0.162gms

### Force:

frictional force=0.4*141.36

 =0.06kg(0.4 is a coefficient of friction for acrylic and steel)

 F=f+m
 =0.06+0.162
 =0.222 kg

### Torque:

T=0.162x7.5x1.2(1.2 is a factor of safety)
 =1.99kg-cm

Motor required according to calculation is of 100rpm , but according to our requirement we need motor of 30 rpm. 

## ADAPTER SELECTION
###  For actuators:
->DC motor current is of 300mA

->Total current is = 300* 1.5
  
                     =0.45

->Adapter needed according to this is 5v 1amp .

But we are using DC motor so the adapter needed is is of 12v and 2.5amps.

### For sensors:

->Current through arduino is 200mA

->current through IR sensor is 200mA 

->current through LCD is 200mA

->Total current is(3*200+200+200)*1.5=1500mA

->Adapter needed for sensors is 5v and 1.5amps
          
