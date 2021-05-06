### Testing with DKs
1. Download the pre-built firmware to right DK
2. Executes nRF_DTM application suitable for OS. For example, nRF_DTM.exe for Windows

### Process
1. Apply the changes after checking ble_dtm.c and ble_dtm.h that are appropriate for the SDK version in use.
![Merge](https://raw.githubusercontent.com/olleheugene/nRF-DTM/master/pics/merge.png)
<br>(* In case of SDK v17.0.2, there are additional changes to fix the DTM issue)</br>
<br>[[Bug in ble_dtm for packet lengths > 0x3F (SDK 17.0.2)]](https://devzone.nordicsemi.com/f/nordic-q-a/69663/bug-in-ble_dtm-for-packet-lengths-0x3f-sdk-17-0-2)</br>
2. Adds the pre-processor definition "READING_AVG_RSSI" in the project file
![Definition](https://raw.githubusercontent.com/olleheugene/nRF-DTM/master/pics/RSSI_READpng.png)


