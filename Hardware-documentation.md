
# Existing interfaces

The AmsToMqttBridge project has a brilliant wiki page summarizing the known relevant hardware projects at [AmsToMqttBridge hardware wiki](https://github.com/gskjold/AmsToMqttBridge/wiki/hardware).

The people at [amsleser.no](https://amsleser.no) have constructed a device [POW-K+](https://amsleser.no/hjem/1-pow-k-kamstrup.html), with is very close to what we probably want.

All of the existing hardware projects either require external power, or are missing an external antenna connector.

# Options for connecting to the Kamstrup meter

The meter we have is a [Kamstrup Omnipower Three-phase Meter](https://www.kamstrup.com/se-se/ellosningar/smarta-elmatare/meters/omnipower-three-phase-meter/documents) with a [Kamstrup HAN-NVE interface](https://www.kamstrup.com/se-se/ellosningar/smarta-elmatare/modules/han-nve/documents). Unfortunately, there is no power available in the steel enclosure located at the utility pole, about 10m from the main building.

I can see three possible ways to interface to the meter:

1. Using the M-BUS port, as it comes out of the HAN-NVE interface
2. Replacing the HAN-NVE interface with the Kamstrup [HAN-P1 interface](https://www.kamstrup.com/se-se/ellosningar/smarta-elmatare/modules/han-p1/documents)
3. Removing the HAN-NVE interface and connecting to the internal port

Option 1 has a problem in that the M-BUS protocol is a bit weird, with 24/36V signalling, and the Kamstrup interface can supply the bare minimum specified power (144mW), according to the data sheet
[Kamstrup HAN-NVE module data sheet](https://github.com/rickardholmberg/kamstrup-esp32/files/10455386/Kamstrup.HAN-NVE.module.data.sheet.pdf)
. Thus, it would very likely require wiring external power to the utility pole.

Option 2 is attractive, since the P1 port is a much simpler port with many existing interfaces. However, the Kamstrup HAN-P1 interface does not supply any power whatsoever, but only relies on injecting power to the P1 port using a P1 splitter. So it would definitely require wiring external power to the utility pole.

Option 3 requires more custom electronics, but gets access to enough power and a simpler protocol. It is also what the amsleser.no POW-K+ does, so it is a proven working way to get a bus-powered interface.

# The internal port

The specification for the port can be found in the document
[5512-2584_EN_C1_OMNIPOWER HAN interface specification.pdf](https://github.com/rickardholmberg/kamstrup-esp32/files/10455081/5512-2584_EN_C1_OMNIPOWER.HAN.interface.specification.pdf). The main features are that it is a 2x3 pin port with 4.15V 75mA VCC and 3.3V signalling. The POW-K+ card uses a 1F supercap to cover for power usage spikes, and presumably goes into low-power mode to recharge. 

# ESP32
[ESP32­WROOM­32E Data sheet](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf)

