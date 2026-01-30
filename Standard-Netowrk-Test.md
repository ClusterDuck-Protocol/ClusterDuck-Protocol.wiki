**In this document, we will be testing for a small network using the ClusterDuck Protocol (CDP). We use this in our community as a standard to test any new changes to the protocol. We highly recommend to start testing using this basic test and then expand on testing on other features. A small CDP network is defined by 1 PapaDuck, 1 MamaDuck, and 1 DuckLink (3 Ducks in total). We need to test for messages being received and the hopping mechanism.**

## FIRMWARE
Make sure code compiles for all Ducks, uploads successfully and each one is working properly in the serial monitor.
1. [PapaDuck Code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/Basic-Ducks/PapaDuck) 
   * The credentials to publish the data is not important at the moment, as long as you received the data in the serial monitor
2. [MamaDuck code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/Basic-Ducks/MamaDuck) 
3. [DuckLink code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/Basic-Ducks/DuckLink) 

## DEPLOYMENT
To test for hopping, we need to deploy at least three Ducks: 1 DuckLink, 1 MamaDuck, and 1 PapaDuck. The Ducks need to be deployed far enough from each other so that the farthest MamaDuck needs to hop to get the messages to the PapaDuck. You can lower the transmission power setting (`CDPCFG_RF_LORA_TXPOW`) in `src/include/cdpcfg.h` to help create a hop over a shorter distance. It would be best to have the PapaDuck connected to a computer.

## TESTING 
- [ ] Messages are sent by the MamaDuck and the DuckLink
- [ ] Messages from the DuckLink are relayed by the MamaDuck
- [ ] Messages are NOT relayed by the DuckLink
- [ ] Messages are received by the PapaDuck from the both the MamaDuck and DuckLink, even when the DuckLink is moved out of PapaDuck's direct range.
- [ ] Received data in packets contain the expected data
- [ ] The PapaDuck successfully publishes messages over MQTT 