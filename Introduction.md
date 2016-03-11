For my project for my ECE 387 Class I created my own Arduino Weather Station that provides data to a web server made on the Arduino Uno itself. The first thing I did to create this was to build a web server so I can view the data anywhere I am via LAN. To attach my arduino to my router- so I could access data wirelessly via LAN, I used an Ethernet shield for my arduino. The ethernet shield is then connected to the back of the router, the router sends the data via LAN.

The next challenge was adding the sensors to make a weather station. Adding the sensors were relatively simple due to using the DHT22 sensor and an ordinary photoresistor. Adding the DHT22 sensor was easy, The sensor has four pins but it only uses three of them. The pins are VCC, Data, and GND. To use the photoresistor one has to use a voltage divider to receive an analog input for the arduino to use.

The hardest part of this project was coding the Arduino to act as a web server and to use the ethernet shield. Luckily Arduino had an example code for me that I used for the backbone of my code. My added value to my project was add a user interface to my HTML code so a user could easily understand what the data actually meant. I also had to add the analog and digital inputs into my code as well as intertwining the data into the HTML part of my code. My user interface webpage was complicated due to having my webpage change depending on what the data is coming from the sensor.




[here](https://youtu.be/1Zhe7r0UE70) 


Here is my code that I created to create my Weather Station Web Server.  I based my code off Arduino's web server example in the Arduino IDE.
I added the DHT library to use my DHT22 sensor which reads both humidity and temperature while only occupying one digital I/O pin. The next added value I did was creating a webpage using HTML so I could use have a usable interface on the internet using LAN. 

Two Sensors used in this code were the following:
* Photoresistor
* DHT22

I have attached my presentation to this to tell you more about why I wanted to create this project.

Thank you,
Ben Jackson