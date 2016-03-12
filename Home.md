#Report - Weather Station 

For my project for my ECE 387 class I created my own Arduino Weather Station that provides data to a web server made on the Arduino Uno itself. The first thing I did to create this was to build a web server so I can view the data anywhere in my house. To attach my arduino to my router- so I could access data wirelessly- I used an Ethernet shield for my arduino. The ethernet shield is then connected to the back of the router, which sends the data via LAN.

The next challenge was adding the sensors to make a weather station. Adding the sensors were relatively simple due to using the DHT22 sensor and an ordinary photoresistor. Adding the DHT22 sensor was easy, the sensor has four pins but it only uses three of them. The pins are VCC, Data, and GND. To use the photoresistor one has to use a voltage divider to receive an analog input for the arduino to use.

### Added Value
The hardest part of this project was coding the Arduino to act as a web server and to use the ethernet shield. Luckily [Arduino's website](https://www.arduino.cc/en/Tutorial/WebServer) had an example code for me that I used for the backbone of my code. My added value to the project was adding a user interface to my HTML code so a user could easily interpret what the data actually means. I found a good [website](http://www.w3schools.com/html/) which has a tutorial for beginners in HTML. I also had to add the analog and digital inputs into my code as well as intertwining the data into the HTML part of my code. My user interface webpage was complicated due to having my webpage change depending on what the current temperature and humidity is. Using the data, this feature would tell the user what to wear based on certain parameters. Unfortunately, this also seems to be a dynamic memory hog which I added under the Issues tab. 

#### Long Term Goals
My long term goal for this project is to make the web page more user-friendly and add more sensors. Eventually, I will connect it to the world wide web so the user can access it away from home. My end goal is to implement the weather station into smart home applications.

#### Diagrams and Pictures
[Here is the presentation](https://docs.google.com/a/miamioh.edu/presentation/d/18M_MLT9cbMkXnQXHhK4l4UJH7FAVBD-NMQLS2mIZUns/edit?usp=sharing) for my project. This is good information with pictures of the sensors I used as well as my circuit so anyone can duplicate this project. Here is a [video  link](https://youtu.be/1Zhe7r0UE70) showing my early stages when I got my sensors running. This video is not the finished project.



Thank you, Ben Jackson