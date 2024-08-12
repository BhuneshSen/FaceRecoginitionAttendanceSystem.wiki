In Morey_os Serial.h is the driver that we are going to learn about. In order to use this driver we need to include header file :

**#include "Serial.h"**

Please note S is capital, while all other letters are in small letters.

Serial driver supports following functions :

* Serial.begin(baud_rate,SERIAL_8N1)
* Serial.available()
* Serial.read()
* Serial.constPrintln("Output String");
