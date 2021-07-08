# Calculating the weight of the bot:

Volume of base  = base * height * width = 150 * 150 * 12 = 270,000 mm^3 = 0.00027 m^3


Volume of stand  = base * height * width =  50 * 20 * 150 = 150,000 mm^3 = 0.00015 m^3


Volume of holder = base * height * width = 50 * 100 * 10  = 50,000 mm^3 = 0.00005 m^3

Volume of nylon of rod = pi * radius * radius * height = 3.142 * 25 * 25 * 150 = 294,375 mm^3 = 0.000294375 m^3

Volume of squeeze = base * height * width = 50 * 100 * 10 = 50,000 mm^3 = 0.00005 m^3

Total mass of base, holder, stand = (density of foam board) * (volume of base + volume of stand + volume of holder)
 
                                  = 50 * ( 0.00027 + 0.00015 + 0.00005) =  0.00292 Kg

Total mass of nylon rod = (density of nylon) * (volume of nylon rod) = 1150 * 0.000294375 =  0.33853125 Kg
Total mass of squeeze = ( density of rubber) * ( volume of squeeze) =  1522 * 0.00005 = 0.0761 Kg

Total mass of bot = Total mass of base, holder, stand + Total mass of nylon rod + Total mass of squeeze

                  =  0.00292 +  0.33853125 +  0.0761 = 






# Motor Sizing
Our bot is around 2kg (W).

Wiper is of rubber and glass' co-efficient of friction (mu) is around 0.5 to 0.6.

Therefore F=(mu)*W.

F=0.6*2=>1.2 N

Torque=F*D/2

T=1.2*2.8

T=3.36 Kg-cm.

therefore total torque = 3.36 Kg-cm.

we are using 1 motors for wiping so divide the torque by 1.

so 3.36/1= 3.36 Kg-cm.

Therefore we need 3.36 Kgcm motor which is equivalent to 30 rpm motor of 12 v.

# Battery sizing
|component|Maximum current|operating voltage|
|---------|--------|-------|
| 1 DC motor|	300mA	|5v|
| 1 led|	20mA|3v|	
| 1 Arduino UNO|100mA|5v|
| 2 Flex sensor| 200mA|5v|


FOS= 1.2


After multiplying FOS we get,

5V- 0.72A


3V- 0.024A

so we need it for 2 hours

Therefore the battery capacities which we require will be,


5V- 1.44Ah

3V- 0.048 Ah
