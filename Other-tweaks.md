# Other tweaks to Ender 5 Pro

## Decoupling layer fan an electronics fan

For some reason (likely to cut corners), the layer fan and the electronics fan in the Creality 1.1.5 mainboard are wired together, sharing a mosfet.

This was not desirable to me, so instead I hardwired the stock electronics fan to a +12V source. Since this fan is 24V rated, supplying it with 13V produces a nice airflow while still being relatively quiet.

## Noctua fan for extruder

The extruder fan is way too loud for my taste. Replacing it with a [40x40 Noctua](https://noctua.at/en/nf-a4x10-pwm) worked wonders. As this is a 12V fan, I have it attached to the same step-down regulator I mentioned earlier.