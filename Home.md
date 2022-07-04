- Welcome to the Blackview A80 wiki!
### Unlocking the bootloader:
> - Hold Volume Up + Power
> - Select Fastboot Mode in the phone's internal menu.
> - Type: ``fastboot flashing unlock`` to unlock to bootloader or ``fastboot flashing lock`` to re-lock the bootloader.
### Doing fun stuff with LEDs:
> - Type ``adb shell`` then type ``su`` and allow superuser perms in the device.
> - Now turn on the LEDs by:
> - ``echo 6 > /sys/class/leds/blue/brightness``
> - ``echo 6 > /sys/class/leds/green/brightness``
> - ``echo 6 > /sys/class/leds/red/brightness``
