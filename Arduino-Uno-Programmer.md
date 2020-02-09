# Use the Arduino Uno as an ATtiny programmer
If you have an Arduino lying around, you can use it as a programmer for the ATtiny. 

Arjun Ganesan has written an excellent article about it that I will adapt here for use with Sloeber.

I have copied a lot of Arjun's text [from this web page](https://create.arduino.cc/projecthub/arjun/programming-attiny85-with-arduino-uno-afb829) which is allowed because Arjun has licensed his text (and by adoption, we also license this text) under the [(c) GPL3+ license](http://opensource.org/licenses/GPL-3.0)

## Adding ATtiny support
First, we need to add ATtiny support to Sloeber. In Sloeber, open the Arduino menu and select preferences. Inside the window that appears, select the _**Third party index url's**_ node.

You will see a big text box. Add the following line to the end of the list.

> https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json


[[/images/programmer/third_party.png]]

Press _Apply and Close_.

## Activating ATtiny Support
In Sloeber, open the Arduino menu and select preferences again. Inside the window that appears, select the _**Platforms and Boards**_ node.

Look for the ATtiny board and select it.

[[/images/programmer/select_tiny.png]]

## Programming the UNO to be a programmer
Import the _cc_arduino_isp_ project from the Sloeber/ATtiny repository and select properties from the context menu. In the preferences that appear, update the correct com port and press _Apply and Close_.

[[/images/programmer/unocomport.png]]

Select the project and upload it.

[[/images/programmer/uploadpgmr.png]]

Take a look at the console and expect success. If not, fix any issues that appear by going over the steps again.

## Hookup the ATtiny
Now you need to connect the ATtiny as described in [Arjun's article](https://create.arduino.cc/projecthub/arjun/programming-attiny85-with-arduino-uno-afb829#toc-connecting-attiny85-with-arduino-uno-2). So head over there and come back once the ATtiny is hooked up correctly.

![ATtiny hookup](https://hackster.imgix.net/uploads/image/file/50921/Programming%20ATtiny85%20with%20Arduino%20Uno_bb.png?auto=compress%2Cformat&w=680&h=510&fit=max)

## Uploading an ATtiny sketch
Let's test the blink project. You can create it from scratch or import it as a test project from the Sloeber/ATtiny repository.

The following steps create a new sketch project.

[[/images/programmer/new_sketch_1.png]]


Fill in the project name

[[/images/programmer/new_sketch_2.png]]


Fill in the blanks to program the ATtiny:

1. Select the ATtiny platform folder
2. Select the ATtiny board
3. Select the "Arduino as ISP" programmer
4. Select the port of the Uno
5. Select the default 1MHZ clock.
6. Select your processor.

[[/images/programmer/new_sketch_3.png]]


1. Select a sample
2. Choose Blink

[[/images/programmer/new_sketch_4.png]]

Open Blink.ino and change the port. In this case, it is port 0 which is pin number 5 [See the ATtiny pinouts here](https://arduino.pinout.guide/attiny_generic_pinout_and_ISP_pins.png)

[[/images/programmer/new_sketch_5.png]]


## Test
Hookup the ATtiny to the Uno and upload the sketch. After success, hook it up and test the blink. The hookup is similar to the [[Blink]] sketch but this example uses a different port.
 

 






