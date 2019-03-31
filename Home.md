Welcome to the UPS-MAF wiki!

[Missionary Aviation Fellowship](https://www.maf.org/) runs a program where they partner with Colleges and Universities to give the students experience working on real-world engineering problems, which also provides MAF with useful technology.

Azusa Pacific University's 2018-2019 Systems Engineering Seniors are working on two of the projects, and this repository is for work to build a $50 device which will monitor voltage (9-30V) and current (+10 to -10 A) and send it to Victron Energy's VRM Portal (and that makes it available on Victron Energy's Android and iOS Apps, too!)

[[Walkthrough of Victron Venus Package onto a Raspberry Pi Zero|walkthrough_venus_pi_zero]].  (Victron generally recommends their Venus OS vs the Venus Package, but the Victron OS seems to not boot on a Pi Zero.  The Pi Zero is desired due to its lower cost and smaller size compared to a Raspberry Pi 3.  It is believed that the Venus OS is compiled for the ARMv7 of a Pi 2/3, not the ARMv6 of a Pi (1) or Pi Zero.

[[Walkthrough of Victron Venus Package onto a Raspberry Pi B+|walkthrough_venus_pi_one]](AKA a Pi 1.)

After you get Venus working, you may want to talk to the [[Texas Instruments INA260 on the I2C bus|ina260_on_i2c]].

Future work to enable State of Charge (arguably _the_ reason to even have a Battery Monitor, such as the [[Victron Energy BMV-712|https://www.victronenergy.com/blog/2018/03/09/bmv-712-smart-new-instructional-videos/]]) may swap the very easy to use TI INA260 chip for the TI BQ34Z100PWR-G1.  It is more work to design into a system, but when properly configured might offload the work of calculating the SoC.