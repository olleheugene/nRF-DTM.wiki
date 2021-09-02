### Basic environment

![1552528713853](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1552528713853.png)

- Connects PC and Target board through USB to UART converter(level shifter)
- Nomally 4 lines needed for UART
  - UART Tx / Rx
  - VCC
  - GND
- <font color=red>Recommended is that **connects USB-to-UART after connected VCC** on target board </font>

### Transmitter Test
![1543299852168](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1543299852168.png)
1. Selects connected COM port 
   - If it doesn't appear on the COM port list, push the "REFRESH" button
2. Configures Channel, Tx power, PHY, Payload Model
   - If you want the non-modulation test, select "Payload Model" to "Constant Carrier"
3. Set the "Run Time" for the amount of time you want to send packets
   - <Font color=Blue>For infinite transmit test, set the "Run Time" to 0(Zero) </font>
4. Start the Tx test by clicking the "Start" button

### Receiver Test
![1552528713853](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1552545829421.png)
1. Selects connected COM port  
2. Configures Channel, PHY, Payload Model 
   - If you want non-modulation testing, select "Payload Model" to "Constant Carrier"
3. Set the "Run Time" for the amount of time you want to receive packets
   - <Font color=Blue>You can't set the "Run Time" to 0(Zero) due to PER calculation</font>
4. Start transmitting packets from the peer device
5. Start Rx test by clicking the "Start" Button

***
### **\* The channel list follows the Bluetooth official BLE channel table from DTM v2.0.4</font>**
![BLE Channel](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-12/4722.Frequency.PNG)
