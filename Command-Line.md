### Direct Terminal command
![1552546940038](https://github.com/olleheugene/nRF-DTM/blob/master/pics/1552546940038.png)

For direct command execution on the Windows terminal

1. Start Power shell or DOS terminal
2. Type `nRF_DTM_CLI.exe start` on the prompt. 
   If you don't type any options, the tool will use the default configuration that read from nrfdtm_config.ini for the Transmission test.
   For serial ports, the tool will automatically search for available DTM ports and use the first item in the list it finds, unless you specify one yourself.
3. To test infinite transmission, you can use "--time=0" or change the value of "continuoustx" to "1" in nrfdtm_config.ini.
   To stop the infinite transmission, press the key "CTRL+X"

### Tx Test
![rx_pass](https://github.com/olleheugene/nRF-DTM/blob/master/pics/tx_test.png)

### Rx Test
![rx_pass](https://github.com/olleheugene/nRF-DTM/blob/master/pics/rx_pass.png)
![rx_fail](https://github.com/olleheugene/nRF-DTM/blob/master/pics/rx_fail.png)


### Listing DTM available serial ports
`nRF_DTM_CLI.exe portlist`

![searchport](https://github.com/olleheugene/nRF-DTM/blob/master/pics/searchport.png)

### Listing supported features
`nRF_DTM_CLI.exe showfeature`

![showfeature](https://github.com/olleheugene/nRF-DTM/blob/master/pics/showfeature.png)

### Show configuration
`nRF_DTM_CLI.exe showconfig`

![showconfig](https://github.com/olleheugene/nRF-DTM/blob/master/pics/showconfig.png)
