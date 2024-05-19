First the group tried LSTM for the ML model, but it failed with live data. After some further research, we switched to CNN.

To get high quality data, we need to sample the data frequently. The BLE connection is a bottleneck, since only a small amount of information can be transmitted in each BLE advertisement. Thus, we had to re-configure the BLE advertisement setting in Zephyr to advertisement rapidly. After doing so, we achieved a sampling rate of 40Hz.

Due the large amount of data coming in through UART, the UART buffer overflows. Thus, we fixed this by regularly clearing the buffer. We also use multi-threading in the GUI to optimise its data processing time of the UART buffer