# Rolladenboard

Das Rolladenboard ist für den direkten Einsatz in einer Dose am Rolladen konzipiert. Es enthält 3 Relais und 2 Optokoppler als Taster. Dadurch ist die Bedienung des Rolladen bei ausgefallener HCAN Stromversorgung immer noch möglich. Der Schalter am Rolladen bleibt wie er ist.
Ein Nachteil ist, dass auf dem Board mit 230V hantiert wird.
Die Leiterplatte ist doppelseitig, müsste man also herstellen lassen.

![rl_board bottom](https://cloud.githubusercontent.com/assets/4243148/11915053/0de9225e-a696-11e5-870e-b57f564a443f.jpg)

![rl_board top](https://cloud.githubusercontent.com/assets/4243148/11915054/0dec52c6-a696-11e5-91d7-6e401a2cd5af.jpg)

![rl_v58_b_bot](https://cloud.githubusercontent.com/assets/4243148/11915055/0ded5f36-a696-11e5-8ba4-b43d448baec9.png)

![rl_v58_b_top](https://cloud.githubusercontent.com/assets/4243148/11915056/0dee20d8-a696-11e5-8ced-65eec37d59c3.png)

![rl_v58_sch](https://cloud.githubusercontent.com/assets/4243148/11915057/0e00b464-a696-11e5-9a0f-bd444a3b304d.png)

Die Spannungsversorgung erfolgt über den HCAN Bus. Die Optokoppler erkennen die durch die Taster geschalteten 230V. Das Relais K3 trennt daraufhin den Motor von den Tastern und steuert mit K1 und K2 die Laufrichtung. Sollte der Controller nicht reagieren (kaputt oder keine Versorgungsspannung) dann steuern die Taster den Motor direkt.

# Anschlüsse

Links:

*  CAN-H

*  CAN-L

*  GND

*  +12V oder 24V

Rechts:

*  Taster1

*  Taster2

*  Phase

*  Phase

*  Null

*  Schutzleiter

*  Schutzleiter

*  Null

*  Motor1

*  Motor2

Die obersten 3 sind das Kabel zum Taster, die 2. 3 sind die Versorgung und die unteren 4 der Rohrmotor.

ISP:

*  MOSI

*  MISO

*  SCK

*  RESET

*  +5V

*  GND

Es kann noch ein 1Wire Sensor bestückt werden.

Die Firmware ist eine andere als auf dem Controller-1612.