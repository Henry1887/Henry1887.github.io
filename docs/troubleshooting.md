# Troubleshooting

::: details My Headset doesnt want to boot into the system anymore, what do i do?

This is most likely either a soft or hard brick if it happened after you did something while rooted.
If you can still boot into the bootloader, its not a hard brick and your headset can be recovered. Youll have to download a ota update package from [Cocaine Trade](https://cocaine.trade) and sideload it to your headset. If you need help with this, join the FreeXR Discord.
If the Bootloader isnt loading, then you most likely accidentally modified the Android Bootloader or Qualcomms xbl. This type of brick isnt recoverable without opening up your headset.

:::

::: details The exploit just says "cant get GPU r/w" all the time

Make sure you are on a vulnerable version. Additionaly, if you are on a firmware version below v71 you may need to update to use the current version of this exploit as its not optimized for lower versions. This doesnt mean older version arent vulnerable.
The Exploit has the best success chance directly after a cold boot.

Join our FreeXR Discord for assistance if you cant get it to work.

:::

::: details Magisk doesnt say "Zygisk: Enabled", what do i do?

First make sure Zygisk is enabled in the settings of the magisk manager app. If it was disabled, enable it, reboot it and rerun the exploit.

If it still doesnt show it, make sure you are on the latest version of the EventHorizon App.

:::