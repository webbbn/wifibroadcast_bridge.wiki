## For rtl8812au using aircrack_ng driver
The data rate is set by setting fields in the radiotap header.

### MCS Modes
MCS modes are set using the MCS flags in the radiotap header. These flags are enabled by setting bit 19 of the radio tap field bits. The mode is defined by the 3 bytes of MCS flags in the header.

The definition of the MCS flags can be found here: [Radiotap MCS Flags](https://www.radiotap.org/fields/MCS.html)

The MCS data rates can be found here: [MCS Data Rates](https://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)
