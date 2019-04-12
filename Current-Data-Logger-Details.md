![Data Logger Board](https://github.com/j-e-f-f-williams/TrackDAQ/blob/master/Wiki/WorkingBoard.jpg)

# Initial Requirements
I started with this initial list of wants...

* Inputs
  * GPS at 20-25hz
  * IMU sensor
    * Accelerometer, Gyro, Magnetometer
    * Pitch, Roll, Yaw
    * Temperature
  * Throttle Position Sensor
  * Front brake pressure
  * Gear number
  * Suspension movement (front and rear)
  * (future) O2 sensor
  * (future) Tire temp (front and rear)
* Outputs
  * GPS at 20-25hz
  * RC3 to Race Chrono app at 50hz
  * logging to SD Card of all data at 100+hz

# Implementation Details

## Gathering Data from the Bike
I looked at using the KDS protocol to get data right from the ECU for logging.  On review it seems this works at about 10hz or less.  I'd like to see if I could log data faster than that as I would like to see the relationships of throttle, suspension, rpm, gear all together if possible.  And at 150 kph that's about 42 m/s which means at 10hz I would be getting data points only every 4m.  Four meters is still a fair distance at the start of a corner.  If I can move data collection up to like 100hz then we are getting somewhere.  
So to get to 100hz range I came to the conclusion I have to read the sensors myself.  Therefore I need to use the 5V RPM square wave signal from the ECU and determine the RPM from within the code.  I need to read the voltage of the gear selector sensor and determine the gear based on voltage ranges.

Some more details designs below.

### IMU
This will be connected using I2C and be co-located on the board with the Teensy 3.6.  There are several EM7180 libraries available and will read the results of the sensor as fast as the loop of the code (assuming values are ready to be read)

### RPM
As stated above the RPM will be read from the ECU 5V square wave signal.  Because the Teensy expects 3.3V signals the 5V signal will go through a level converter.  I have tested the Sparkfun level converter to 20,000 RPM from a 12V signal in the past so this should be fine for the 5V tach signal I am using.  In the code we will use the Teensy FreqMeasureMulti library to determine the RPM based on the signal.

### Wheel Speed
Using hall effect sensors on the fork leg and rear swing arm I should be able to sense a magnet on the rim itself.  The code will use the FreqMeasureMulti library to then convert the signal to an RPM.

### Gear Number
The motorcycle includes a sensor that seems to be part of a voltage divder circuit in the ECU.  That is the sensor is resistance based and will show a different voltage depending which gear you are in.  Neutral looks to be 0V.  This voltage will be 5V max so before reading it with the Teensy ADC I will use a voltage divider circuit to get it to 3.3V

### Brake Pressure
This one is problematic.  What I would like to use is a sensor to monitor the pressure of the brake fluid itself.  But these sensors seem to be expensive and also not easily integrated into my braking system.  Additionally I don't want to put anything in the braking system that could cause issues on the track.   Therefore I am going to read the pressure the brake lever pushes on the brake master cylinder.  I am going to place a [FLEXIFORCE PRESSURE SENSOR](https://www.creatroninc.com/product/flexiforce-pressure-sensor-100lbs/?search_query=pressure&results=24) between the plunger of the master and the lever and ready the sensor using the Teensy ADC.  I will use 5V for this sensor so that all the ADC circuits are the same with an identicle voltage divider for each.

### Suspension movement
The real suspension measurement sensors for race bikes are again rather expensive.  So I went to AliExpress to see if there was something similar.  For the front I found a [150mm miniature linear displacement sensor](https://www.aliexpress.com/item/MIRAN-KPM-150-Miran-KPM-150mm-miniature-linear-displacement-sensor-hinged-hinged-circular-sensor-electronic-scale/32302978668.html?spm=2114.search0604.3.3.332f52ffsM7Uqq&ws_ab_test=searchweb0_0,searchweb201602_6_10065_10068_10130_10547_319_10059_10884_317_10548_10887_10696_321_322_10084_453_10083_454_10103_10618_10307_537_536,searchweb201603_6,ppcSwitch_0&algo_expid=f97ebeb9-8d8e-4983-9821-22db5b60e30f-0&algo_pvid=f97ebeb9-8d8e-4983-9821-22db5b60e30f&transAbTest=ae803_5) that was on sale for %40 off some time ago.  So I am going to see if I can mount this on the forks.  I am not sure how to do the rear yet.  These sensors like the others will connect to the ADC via a voltage divider circuit.

### O2 Sensor
My exhaust has an O2 sensor bung and I have some O2 sensors from an EFI project I had so I in the future I might log my O2 readings so that I can better turn the bike for the track.  Currently the bike has been dyno tuned so I expect it to be rather good already but since I have the sensors I thought why not.  This will definitely be a future item as I need to also wire the sensor controller into 12V for heated sensor etc.  The wide-band controller output is once again 5V so same as above, ADC via voltage divider.

### Tire Temp
In a past version I attempted this.  Using an array of 4 IR temp sensors connected via I2C I could read the surface of the tire temp.  I got the idea from the [MANTIS TIRE TEMPERATURE MONITOR KIT](https://www.drivenracing.com/catalog/mantis/product/a00003) review from Dave Moss.  The tricky parts here is reading the I2C fast enough and the mounting of the sensors.  If I get to this I am thinking of using 4 sensors and a separate Arduino Micro to do the local I2C comms with the temp sensors and feed the data back to the main data logger.  This will definitely be something once I get basic logging working

## Logger outputs
I use several apps to understand what I have done at the track
* Race Chrono for lap timing and simple checks to see if I am faster slower in sections and over all
* Circuit Tools if I want to compare more detailed information and compare different laps from different sessions/days
* DashWare to add gauges from the data to my videos
* Looked at using Race Technologies analysis software rather than Circuit Tools

So if I want to log data to the SD Card there are several formats I want to consider to easily use my analysis tools.

* Need to output over BT the GPS + RC3 format for Race Chrono
** In the future there may be a binary format of data which may allow more data to be sent over BT
* on the SD Card store files in native format of analysis apps
** DL1 for Race Tech
** VBO for Circuit Tools
** CSV for Dashware

The Teeny can also be seen as an MTP USB device so when I want the files off the device I can just connect using USB and download the files like you would get pictures off a digital camera.

# My Data Logger PCB
The V4 data logger is the first that I have created a specific PCB for.  Previous versions I have used prototyping solder boards and a nest of wires to create a board to mount somewhere on the bike.  For V4 I used KiCAD and created a PCB and got it created using one of the China based PCB providers.

![Schematic](https://github.com/j-e-f-f-williams/TrackDAQ/blob/master/Wiki/BoardSchematic.jpg)

![PCB Design](https://github.com/j-e-f-f-williams/TrackDAQ/blob/master/Wiki/BoardDesign.jpg)

![Assembled PCB](https://github.com/j-e-f-f-williams/TrackDAQ/blob/master/Wiki/Board.jpg)




