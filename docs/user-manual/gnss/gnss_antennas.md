# GNSS Antennas

## Selecting a GNSS Antenna

- A passive GNSS antenna can be used but is not recommended. It requires high RHCP antenna gain, a good view of the sky, and a short, matched 50 Ω input line. This option may be appropriate to minimize BOM cost.
- Best performance is achieved with an active antenna with an integrated LNA. The LNA gain must be >17 dB for standard GPS-INS use.
- For RTK and dual antenna (GPS compassing) use, the following characteristics are recommended: gain >26 dB, multipath signal rejection, high signal-to-noise ratio, and good carrier phase linearity.
- An antenna with an integrated SAW filter may be necessary to reject interference from nearby frequencies or harmonics, such as wireless and LTE signals.
- For RTK and dual antenna applications, dual-feed (dual-element) GNSS antennas are recommended.

## GNSS Antenna Integration Considerations

### GNSS Antenna Ground Plane

A GNSS antenna ground plane blocks multipath signals. It is made of any material that attenuates, blocks, or reflects RF signals, and it creates a shielded region in the shape of a cone above the ground plane. Signals from the satellites that reflect upward from the ground cannot reach the antenna; only signals arriving from above can. The height of the antenna above the ground plane changes the shape of the shielded region.

The gain of some antennas improves as the ground plane size increases, up to a point. Beyond that size, the antenna gain changes little.

A ground plane width of 8 to 12 cm is typically large enough for most applications.

### Helpful Links

[u-blox: RF design considerations for GNSS receivers Application Note](https://content.u-blox.com/sites/default/files/products/documents/GNSS-Antennas_AppNote_%28UBX-15030289%29.pdf) 

[Taoglas: GPS Patch Integration Application Note](https://cdn.taoglas.com/wp-content/uploads/pdf/TAOGLAS-GPS-Patch-Antenna-Integration-Application-NoteAPN-12-8-002.B.pdf) 

[electronics.stackexchange.com: How big a ground plane does a GPS antenna need?](https://electronics.stackexchange.com/questions/150849/how-big-a-ground-plane-does-a-gps-antenna-need/247725) 


<!-- All of these are L1 only -->

<!-- ## Recommended GNSS Components

The following components are optional components that may be used with the IMX.  

Frequencies: GPS (L1), GLONASS (G1), Beidou (B1), and Galileo (E1).

**Recommended for RTK** indicates the GNSS antenna will have better performance for applications using RTK and dual GNSS antenna (GNSS compassing).

For multi-frequency GNSS antennas, see [Multi-Band GNSS Components](../imx/gnss-aiding/imx_gnss_ublox.md#multi-band-gnss-components). 

### Enclosed GNSS Antennas

The following GNSS antennas have an environmental case rated at IP67 or better.

|                                            | Manufacturer<br/>Part Number      | Description                                                  |
| ------------------------------------------ | --------------------------------- | ------------------------------------------------------------ |
| ![tw4722](images/tw4722.png)               | Tallysman<br/>TW4722              | Magnet Mount, L1/G1/B1/E1 freq., Dual-feed, 26dB LNA, SAW filter, SMA 3m cable, **Recommended for RTK** |
| ![tw2712](images/tw2712.png)               | Tallysman<br/>TW2712              | Through-Hole Mount, L1/G1/B1/E1 freq., Dual-feed, 26dB LNA, SAW filter, SMA 3m cable, **Recommended for RTK** |
| ![tw3712](images/tw3712.png)               | Tallysman<br/>TW3712              | Through-Hole Mount, L1/G1/E1/B1 freq., Dual-feed, 26dB LNA, SAW filter, SMA 3m cable, **Recommended for RTK** |
| ![AA.162.301111](images/AA.162.301111.png) | Taoglas Limited<br/>AA.162.301111 | Magnet Mount, L1/G1 freq., 29dB LNA, SAW Filter, SMA 3m cable. |
| ![AA.171.301111](images/AA.171.301111.png) | Taoglas Limited<br/>AA.171.301111 | Magnet Mount, L1/G1/E1/B1 freq., 29dB LNA, SAW Filter, SMA 3m cable. |
| ![APAMPG-130](images/APAMPG-130.jpg)       | Abracon LLC<br/>APAMPG-130        | Magnet Mount, L1/G1 freq., 30dB LNA, SAW Filter, SMA 3m cable. |

### OEM GNSS Antennas

These non-enclosed embedded antennas have exposed PCA with no environmental protection.  OEM antennas are easily detuned by the local environment (caused by mounting inside enclosures).  We recommend contacting the manufacturer for custom tuning services for optimized integration into OEM end-user modules.

|                                                      | Manufacturer<br/>Part Number           | Description                                                  |
| ---------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------ |
| ![TW2708](images/tw2708.jpg)                         | Tallysman<br/>TW2708                   | Dual-feed, L1/G1/B1/E1 freq., 1-3 dB axial ratio, 28dB LNA and SAW Filter, 56mm dia. x 7.6mm, RG174 cable,  **Recommended for RTK** |
| ![TW1712](images/tw1712.png)                         | Tallysman<br/>TW1722                   | Dual-feed, L1/G1/B1/E1 freq., 28dB LNA and SAW Filter, 35mm dia. x 6mm, RG174 cable, **Recommended for RTK** |
| ![AGGBP.25A.07.0060A](images/AGGBP.25A.07.0060A.jpg) | Taoglas Limited<br/>AGGBP.25A.07.0060A | L1/G1/B1/E1 freq.. 28dB LNA and SAW Filter, 25x25mm, U.FL 6cm cable |

### Related GNSS Parts

|                     | Manufacturer<br/>Part Number       | Description                                                  |
| ------------------- | ---------------------------------- | ------------------------------------------------------------ |
| GNSS Backup Battery | Seiko Instruments<br/>MS621T-FL11E | Coin, 6.8mm 3V Lithium Battery Rechargeable (Secondary) 3mAh |
| GNSS Backup Battery | Panasonic<br/>ML-614S/FN           | Coin, 6.8mm 3V Lithium Battery Rechargeable (Secondary) 3.4mAh |



 -->
