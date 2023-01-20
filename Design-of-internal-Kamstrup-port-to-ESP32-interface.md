![circuit 4](https://user-images.githubusercontent.com/1131182/213644387-236bc86a-b331-4fe6-9f84-e8b3c954d979.png)

# BoM
* 2x3 pin header for input from Kamstrup
* 4x1 pin header for output to ESP32
* Low-dropout voltage regulator [LF33CV](https://se.farnell.com/stmicroelectronics/lf33cv/ic-v-reg-ldo-3-3v-to-220-3/dp/9755322)
* 0.1uF input capacitor for Voltage Supervisor
* 0.1uF input capacitor for LDO
* 2.2uF electrolytic output capacitor for LDO
* Supercap for power backup, -40C to 60C, 1F, 5.5V, [DDL105S05F1JRRDAPZ](https://se.farnell.com/samxon/ddl105s05f1jrrdapz/cap-1f-5-5v-double-layer-radial/dp/2800112)
* Connector, IDSD-03, e.g. [IDSD-03-D-06-00-T](https://se.farnell.com/samtec/idsd-03-d-06-00-t/cable-assy-idc-rcpt-idc-rcpt-6pos/dp/2856065)
* Voltage supervisor, e.g. [MCP102-300E/TO](https://www.mouser.se/ProductDetail/Microchip-Technology/MCP102-300E-TO?qs=sX%2FisSQq3c5BLU9tsUGWmw%3D%3D)