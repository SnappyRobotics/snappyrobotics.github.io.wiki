Software:
1. Snappy GUI:
It contains frontend files. The files were debugged and tested without errors

![gui 1](https://cloud.githubusercontent.com/assets/21156843/26442418/0c7f6826-4152-11e7-9675-32683f9ba46f.PNG)

The GUI has several dependencies and developer dependencies on other softwares. It is up to date with all the latest versions of the dependent softwares

Snappy GUI dependencies:

![gui dep](https://cloud.githubusercontent.com/assets/21156843/26442417/0c7b6992-4152-11e7-8545-464c90e53256.PNG)

Snappy GUI Developer Dependencies:

![gui dev dep](https://cloud.githubusercontent.com/assets/21156843/26442416/0c7a927e-4152-11e7-8f07-1d94b62815c1.PNG)

2. Snappy Logic nodes: It contains logical nodes to perform a set of operations as per the input given. For ex differential drive node. It was tested by connecting the input motors,Differential drive node was connected and the output of the working of motors was as expected. The code written was successfully debugged and tested.

![logic 1](https://cloud.githubusercontent.com/assets/21156843/26442786/8ca45646-4153-11e7-886d-62c924f040f6.PNG)

The logic nodes have some dependencies and all are up to date.

![logic nodes dep](https://cloud.githubusercontent.com/assets/21156843/26442414/0c0e1f90-4152-11e7-9b89-ed952cbd7dfd.PNG)

3. Snappy IO nodes:It contains input output nodes to perform a test. For ex Motor testing. The motor node was dragged and connected to the output node for checking the motor direction. The code written was successfully debugged and tested.

![io 1](https://cloud.githubusercontent.com/assets/21156843/26442925/2549a55e-4154-11e7-81fd-f6dc10c38280.PNG)

The IO nodes have some dependencies and all are up to date.

![io nodes dep](https://cloud.githubusercontent.com/assets/21156843/26442412/0ba04466-4152-11e7-9009-bed08f3935f9.PNG)

4. Snappy ROS :It helps the software to connect to the ROS. It has several dependencies and all are up to date

![ros dep](https://cloud.githubusercontent.com/assets/21156843/26442415/0c755296-4152-11e7-9fb6-ab93c49e8721.PNG)

Electrical Testing : 

1. Ultrasonic sensor : The connections were made as per the pinouts and it was able to detect an object till a range of 1m.

2. Motor Drivers : The motors were connected to the drivers and the drivers were attached to the board. The power was turned on. The drivers were checked for proper current rating.

3. Motors : The motors were powered to check the proper rotation of the shaft in both the directions.

4. Encoder : The sensor was connected to the board and the proper functioning of the sensor was analysed through the serial monitor.

Hardware Testing: 

1. Board Casing: The casing was tested by subjecting it to various environments and it was able to protect the carrier board and Toradex Apalis T30. 
      
2. Heat sink: When excess heat was coming from IC of Toradex the heat sink was able to dissipate heat out.

3. Bot: The bot was checked for working in various terrains. It was able to move and it was also able to carry a payload of around 120Kgs. The ribs were able to distribute the load applied across the bot surface equally preventing the bending of the loading surface.
