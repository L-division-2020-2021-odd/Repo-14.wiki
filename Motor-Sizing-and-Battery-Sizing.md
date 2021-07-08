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
|component|capacity|voltage|quantity|total capacity|
|---------|--------|-------|--------|--------------|
|Motors for wiping|	300	|5v|1|	300 mah|
|led|	20|3v|	1|	20 mah|
|Arduino UNO|100mA|5v|1|100mah|
|Flex sensor| 100mA|5v|2|200mah|
5v Total= 600mah.
3v total= 20mah
required mah= number of hours* total capacity

so we need it for ** 2 hours **

so required mah 5V= 2*600=> 1200 mah
mah 3v= 2*20= 40mah
Therefore we require around 640 mah ,12 v battery to run our bot for 2 hours