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
