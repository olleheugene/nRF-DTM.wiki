# AoA Modulation time measurement
* The test result was tested with [MTP300A](http://en.tescom.co.kr/product/product1?code=0105)
* It verified AoA Tx only due to the firmwares in SDKs(nRF5 SDK v17.0.1 / NCS v1.6.0) is only supporting AoA Tx so far.
  So, It may not be worked correctly on the AoA / AoD receiver side.

### AoA Tx (1Mbps / 11110000 / 2B payload)
CTE time is between the yellow and purple color markers and it was configured to 16usec (8us * 2).
![DF](https://github.com/olleheugene/nRF-DTM/blob/master/pics/df_test_result.png)
### Non-DF Tx (1Mbps / 11110000 / 2B payload)
The non-DF used packet has no CTE time that is illustrated in AoA Tx.
![No DF](https://github.com/olleheugene/nRF-DTM/blob/master/pics/nodf_test_result.png)