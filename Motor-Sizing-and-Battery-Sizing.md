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
|component|capacity|quantity|total capacity|
|---------|--------|--------|--------------|
|Motors for wiping|	300	|1|	300 mah|
|led|	20|	1|	20 mah|
|total||			320 mah|
required mah= number of hours* total capacity

so we need it for ** 2 hours **

so required mah= 2*320 => 640 mah

Therefore we require around 640 mah ,12 v battery to run our bot for 2 hours