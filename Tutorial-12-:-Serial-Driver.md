In Morey_os Serial.h is the driver that we are going to learn about. In order to use this driver we need to include header file :

**#include "Serial.h"**

Please note S is capital, while all other letters are in small letters.

Serial driver supports following functions :

1. Serial.begin(baud_rate,SERIAL_8N1)
2. Serial.available()
3. Serial.read()
4. Serial.print("Output String")
5. Serial.println("Output String")
6. Serial.constPrint("Output String")
7. Serial.constPrintln("Output String")