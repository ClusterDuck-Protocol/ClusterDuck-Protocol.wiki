**In this document, we will be testing for a small network using the ClusterDuck Protocol (CDP). We use this in our community as a standard to test any new changes to the protocol. We highly recommend to start testing using this basic test and then expand on testing on other features. A small CDP network is defined by 1 PapaDuck, 1 MamaDuck, and 1 DuckLink (3 Ducks in total). We need to test for messages being received and the hopping mechanism.**

## FIRMWARE
Make sure code compiles for all Ducks, uploads successfully and each one is working properly in the serial monitor.
1. [PapaDuck Code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/1.Ducks/PapaDuck) 
   * The credentials to publish the data is not important at the moment, as long as you received the data in the serial monitor
2. [MamaDuck code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/1.Ducks/MamaDuck) 
3. [DuckLink code](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/tree/master/examples/1.Ducks/DuckLink) 

## DEPLOYMENT
To test for hopping, we need to deploy at least three Ducks: 2 MamaDucks and 1 PapaDuck. The Ducks need to be deployed far enough from each other so that the farthest MamaDuck needs to hop to get the messages to the PapaDuck. It would be best to have the PapaDuck connected to a computer.

## TESTING 
1. Messages are sent by the MamaDuck and the DuckLink
2. Messages are received by the PapaDuck (from the MamaDuck and DuckLink)
3. The hopping mechanism is working

## EVALUATION
1. Are the messages being received from both MamaDucks?
2. Are the received data packets from the network what is expected?
   * Sometimes we successfully receive the packet but the data inside is not the same as the data that was sent. Make sure it is the data that you are expecting

![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)