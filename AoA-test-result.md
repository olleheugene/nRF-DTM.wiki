# AoA Modulation time measurement
* The test results are the results of testing with the [MTP300A](http://en.tescom.co.kr/product/product1?code=0105)
* It verified AoA Tx only due to the firmware in SDKs(nRF5 SDK v17.0.1 / NCS v1.6.0) is only supporting AoA Tx so far.
  So, It may not be worked correctly on the AoA / AoD receiver side.

### AoA Tx (1Mbps / 11110000 / 2B payload)
CTE time is between the yellow and purple color markers and it was configured to 16usec (8us * 2).
![DF](https://github.com/olleheugene/nRF-DTM/blob/master/pics/df_test_result.png)
### Non-DF Tx (1Mbps / 11110000 / 2B payload)
There is no CTE time in the non-DF packet compared to the DF packet illustrated above.
![No DF](https://github.com/olleheugene/nRF-DTM/blob/master/pics/nodf_test_result.png)