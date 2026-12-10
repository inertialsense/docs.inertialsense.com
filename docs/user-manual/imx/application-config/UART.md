# UART Interface

The IMX has several UART TTL serial ports. They can be converted from TTL to RS232 or RS422 with a level converter, such as those on the Rugged-3, EVB-1, and EVB-2 carrier boards.

## Actual UART Baud Rates

The serial ports use different peripherals, so their actual baud rates differ.

Because of UART limitations, the **actual baud rate** the hardware generates differs from the target baud rate. The difference is larger at higher baud rates (>921600 bps). The following table lists these differences.

| Target Baud Rate (bps) | IMX-5 <br/>Actual Baud Rate (bps) | IMX-3 <br/>Actual Baud Rate (bps) |
| ---------------------- | --------------------------------- | ---------------------------------- |
| 19,200                 | 19,198                            | 19,191                             |
| 38,400                 | 38,406                            | 38,422                             |
| 57,600                 | 57,595                            | 57,515                             |
| 115,200                | 115,273                           | 115,030                            |
| 230,400                | 230,547                           | 231,481                            |
| 460,800                | 459,770                           | 457,317                            |
| 921,600                | 919,540                           | 937,500                            |
|                        | 3,200,000                         | 3,125,000                          |
|                        | 4,000,000                         | 3,750,000                          |
|                        | 5,000,000                         | 4,687,500                          |
|                        | 8,000,000                         | 6,250,000                          |
|                        | 10,000,000                        | 9,375,000                          |

### IMX-5 UART Baud Rate Equation

The actual baud rate the IMX-5 hardware generates is given by the following equations.

Baud rates <= 5 Mbps:

```
Divisor = floor( (80e6 + ((Target Baud Rate)/2)) / (Target Baud Rate) )
Actual Baud Rate = floor( 80e6 / Divisor )
```

Baud rates > 5 Mbps:

```
Divisor = floor( (160e6 + ((Target Baud Rate)/2)) / (Target Baud Rate) )
Actual Baud Rate = floor( 160e6 / Divisor )
```

### IMX-3 UART Baud Rate Equation

The actual baud rate the IMX-3 hardware generates is given by the following equation.

```
Divisor = floor( (18750000 + ((Target Baud Rate)/2)) / (Target Baud Rate) )
Actual Baud Rate = floor( 18750000 / Divisor )
```
