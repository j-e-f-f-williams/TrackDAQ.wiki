# Why this project exists
The primary motivation is trackday riding of my motorcycle.  In 2016 after about 14 years away I returned to the track with a 2000 ZX-6R motorcycle and I wanted to track lap times.  I found Race Chrono app and installed it on my old Galaxy Nexus Android phone.  I quickly realized I needed a better GPS than what the phone includes and started to look at BlueTooth GPS units.  I work for a software company and was noodling around with Arduinos etc at the time and looking into the BT GPS I started to wonder if I could make something rather than buy something and that was the start of what became my data logger...

# My Data Logger history
Each winter I update my logger ideas with the idea to implement them in the coming track season.  Below I document each version I have created to date and the good or bad parts of each.

## 2016 Version 0.5 - GPS Only
* Board:          Arduino Uno
* BT Board:       HC-05
* GPS:            Some Adafruit 10Hz GPS board

The main purpose of this version was just to take in the GPS serial input and put it back out the BT connection.  Has to use a software serial on the Uno for the BT.  It kinda worked but wasn't great.  GPS accuracy was hampered by the GPS being under fairings etc.

## 2016 Version 1.0 - GPS + RC3
* Board:          Arduino MEGA 2560
* BT Board:       HC-05
* GPS:            Venus 838 based GPS board from Tindie ([No Longer Available](https://www.tindie.com/products/smokingresistor/venus838flpx-gps-breakout-board/))
* IMU:            MPU6050 breakout board from Adafruit?

This version was the first time I noticed the $RC sentences you can send to Race Chrono to log additional data.

## 2017 Version 2.0 - GPS + RC3
* Board:          Teensy 3.2
* BT Board:       RN42 XBee breakout
* GPS:            Venus 838 based GPS board from Tindie
* IMU:            BNO-055 breakout board
* ADC:            External ADS1115 breakout board

## 2018 Version 3.0 - GPS + RC3
* Board:          ESP32
* BT Board:       Built-in with ESP32
* GPS:            Venus 838 based GPS board from Tindie
* IMU:            BNO-055 breakout board
* ADC:            External ADS1115 breakout board

## 2019 Experiment - Raspberry Pi
* Board:          RPI Model 3B+
* BT Board:       Built in of RPI
* GPS:            USB GPS from AliExpress (forget the model)
* IMU:            [Ultimate Sensor Fusion Solution - MPU9250](https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution-mpu9250/)

## 2018 Version 3.5 - GPS + RC3 + SD-Card
* Board:          ESP32
* BT Board:       Built-in with ESP32
* GPS:            Venus 838 based GPS board from Tindie
* IMU:            [Ultimate Sensor Fusion Solution - MPU9250](https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution-mpu9250/)
* ADC:            External ADS1115 breakout board

## 2019 Version 4.0 - GPS + RC3, SD-Card, RAW logging output (DL1), VBO (RaceLogic) output
* Board:          Teensy 3.6
* BT Board:       RN42 XBee breakout
* GPS:            Venus 838 based GPS board from Tindie
* IMU:            [Ultimate Sensor Fusion Solution - MPU9250](https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution-mpu9250/)
* ADC:            Built-in ADC of Teensy 3.6

Details on dedicated page for this:  [Current Logger Details](https://github.com/j-e-f-f-williams/TrackDAQ/wiki/Current-Data-Logger-Details)




