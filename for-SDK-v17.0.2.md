### Testing with DKs
1. Download the pre-built firmware to right DK
2. Executes nRF_DTM application suitable for OS. For example, nRF_DTM.exe for Windows

* Supporting DKs: nRF52-DK, nRF25833-DK, nRF52840-DK

### Process
1. Merges multiple differences in the ble_dtm.c, ble_dtm.h of [SDK v17.0.2](https://github.com/olleheugene/nRF-DTM/tree/master/DTM_Firmware_RSSI/nRF5_SDK_17.0.2_d674dde) that located in nRF5_SDK_17.0.2_d674dde\components\ble\ble_dtm
![Merge](https://raw.githubusercontent.com/olleheugene/nRF-DTM/master/pics/merge.png)
2. Adds the pre-processor definition "READING_AVG_RSSI" in the project file
![Definition](https://raw.githubusercontent.com/olleheugene/nRF-DTM/master/pics/Preprocessor.png)

※ **_There is a bug in SDK 17.0.2 DTM example, so you should apply that patch for a larger packet size test._**

* [[Bug in ble_dtm for packet lengths > 0x3F (SDK 17.0.2)]](https://devzone.nordicsemi.com/f/nordic-q-a/69663/bug-in-ble_dtm-for-packet-lengths-0x3f-sdk-17-0-2)

