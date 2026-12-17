# Reflow Soldering

"No clean" solder paste is recommended because it does not require cleaning after soldering. The following paste meets these criteria.

<center>

| Solder                | Details                                                               |
| ----------------------| ---------------------------------------------                         |
|Soldering Paste        | OM338 SAC405 / Nr.143714 (Cookson Electronics)                        |
|Alloy specification    | Sn 95.5/ Ag 4/ Cu 0.5 (95.5% Tin/ 4% Silver/ 0.5% Copper)             |
|Melting temperature    | 217 °C                                                                |

</center>

## Recommended Reflow Profile

<center>

![Reflow profile](../images/Reflow.png)

| Phase     | Name                  | Recommended   | Details                                               |
| ------    |-----------------------|---------------|-------------------------------------------------------|
| **Preheat** |                       |               |                                                       |
|           |dT/dt                  | 3 °C/sec      | Preheat temperature rise rate                         |
|           |T<sub>s</sub>MIN       | 150 °C         | Preheat minimum temperature                           |  
|           |T<sub>s</sub>MAX       | 200 °C         | Preheat maximum temperature                           |
|           |t<sub>s</sub>Preheat   | 60 - 120 sec  | Time between preheat minimum and maximum temperatures   | 
| **Reflow** |                       |               |                                                       |
|           |T<sub>L</sub>          | 217 °C        | Liquidus temperature                          |
|           |T<sub>P</sub>          | 245 °C        | Peak temperature                              |
|           |t<sub>L</sub>          | 40-60 sec     | Time above liquidus temperature         |
| **Cooling** |                       |               |                                                       |
|           |dT/dt                  | 4 °C/sec      | Maximum cooling rate                                  |

</center>

!!! important
    A convection soldering oven is strongly recommended over an infrared radiation oven because it allows precise temperature control and heats all parts evenly.

!!! warning
    Place the IMX on the top side of the PCB during reflow so that it cannot fall off.

    Take care not to disturb the components on the IMX during reflow, because the solder on the IMX also reflows.

    The part must not be soldered with a damp heat process.
