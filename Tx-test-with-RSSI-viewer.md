![1543299852168](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1543299852168.png)

### Preparation
- 2 x Development Kit (nRF52-DK, nRF51-DK, nRF52840-DK, nRF52840-Dongle )
- nRF Connect for Desktop
- nRF DTM

### Recommend environment
- Windows 7 ~
- nRF52840 for Full Radio Test (2Mbps/Coded PHY/8dBm)
- The RSSI Viewer supports nRF52-DK,nRF52840-DK,nRF52840-Dongle only test Environment

### Test Procedure
1. Flash the DTM firmware to one(A) development Kit
2. Flash the RSSI Viewer to the other one(B) through nRF Connect for Desktop's RSSI Viewer
3. Start RSSI viewer
4. Connect A Devkti to nRF DTM
   - Set the nRF DTM as Transmitter and configures Channel, Payload Model, PHY etc..….
   - Recommend that Payload is Constant carrier and Run time is 0
5. Start nRF DTM
6. If you start nRF DTM successfully the RSSI viewer will show as below picture.
   It can be used simple measurement of Tx power level or frequency shift(if it has big gap)
   
   ![](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1543300108933.png)