# How to Update IceCore firmware
To update the firmware on the STM32 µC we need to place it into DFU mode. To do this simply hold the Mode button down when you power it up or plug it into USB.

You can now update the STM32 using a DFU tool such as [DFU-Util](https://github.com/mystorm-org/dfu-util)

You can see the board in DFU mode by issuing `lsusb`
you will see something like the following listed:

`Bus 001 Device 123: ID 0483:df11 STMicroelectronics STM Device in DFU Mode`

To upload the firmware (IceBoot.raw)

`dfu-util -s 0x08000000:leave -a 0 -D IceBoot.raw -t 1024`

For Windows ST have a [DfusSE USB](https://www.st.com/en/development-tools/stsw-stm32080.html) programming tool