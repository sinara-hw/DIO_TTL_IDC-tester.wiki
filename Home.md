Welcome to the DIO_TTL_IDC-tester wiki!
It is a simple module that can work in two modes:
- EEM controller, the user can connect, for example, Urukul to Arduino or FPGA and use it outside of the Sinara ecosystem (3.3MP jumper must be installed). Power is delivered via the front panel DC jack.
- general purpose fast LVTTL DIO module where IDC can be used to connect, for example Arduino peripheral modules like sensors, drivers, etc.
3V3 power and I2C lines are available on the IDC connector.

LVTTL IOs are TVS-protected; each of 8 lines' direction is controlled via DIP switches

![](https://user-images.githubusercontent.com/4325054/227007648-78c569b4-bb31-4985-84bd-cb6da20d06cb.jpg)