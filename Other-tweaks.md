# Other tweaks to Ender 5 Pro

## Decoupling layer fan an electronics fan

For some reason (likely to cut corners), the layer fan and the electronics fan in the [Creality 1.1.5 mainboard](https://github.com/Creality3DPrinting/CR10-Melzi-1.1.2/raw/master/Circuit%20diagram/Motherboard/CR-10%20Motherboard.PCB) are wired together, sharing a mosfet.

![DeepinScreenshot_select-area_20200625190445](https://user-images.githubusercontent.com/969721/85765855-cb86e400-b716-11ea-88a2-51ebd68e3406.png)

This is, in my opinion, quite ugly so instead I hardwired the stock electronics fan to a +12V source from a step-down converter. Since this fan is 24V rated, supplying it with 13-14V produces a nice airflow while still being relatively quiet.

![e8ab359c_DSC_0697](https://user-images.githubusercontent.com/969721/85865897-e022b500-b7c6-11ea-8d9b-572cef480408.JPG)

## Noctua fan for extruder

The extruder fan is way too loud for my taste. Replacing it with a [40x40 Noctua](https://noctua.at/en/nf-a4x10-pwm) worked wonders. As this is a 12V fan, I have it attached to the same step-down regulator I mentioned earlier.