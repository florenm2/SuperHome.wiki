For my contribution for my group project I designed the circuit as well as controlling the lights. 

In the following picture one can see my design of the circuit. The GRB LED is connected to ground in pin 3 and the red, blue, and green pins are connected to pins, 1, 2, and 3 of the LED. Since it is an LED we have to add a resistor to each pin due to the nature of LEDs being controlled by the current. The next part of the circuit was adding the motor. Since the motor uses too much current for the Arduino I had to use a TIP 120 BJT as a switch to drive the motor with an outside power source. The Gate Pin is connected to the Arduino, the middle pin is connected to the ground of the voltage source, and finally the third which is the source pin and that is connected to the motor. 


![Circuit](https://cloud.githubusercontent.com/assets/17479385/15101377/98f28ba8-155c-11e6-8d0a-116503fb6cd4.PNG)

In the following block these are the Pins that I have set for my PWM Pins and LEDs.

    #define REDPIN 6
    #define GREENPIN 5
    #define BLUEPIN 3
     
    int RedVal = 0; 
    int GreenVal = 0;
    int BlueVal = 0;
     
    void setup()
    {
     pinMode(REDPIN, OUTPUT);
     pinMode(GREENPIN, OUTPUT);
     pinMode(BLUEPIN, OUTPUT);
     pinMode(9, OUTPUT);
     pinMode(7, OUTPUT);


In the block below, this code runs when the user requests "Lights ON".


        analogWrite(REDPIN, 255);
        analogWrite(GREENPIN, 255);
        analogWrite(BLUEPIN, 255);


This Block shows what happens when the user requests "Lights OFF".


        analogWrite(BLUEPIN, 0);
        analogWrite(GREENPIN, 0);
        analogWrite(REDPIN, 0);


case G1_RED_ON:


        analogWrite(REDPIN, 255);
        analogWrite(GREENPIN, 0);
        analogWrite(BLUEPIN,0);
        break;
      case G1_BLUE_ON:
        analogWrite(REDPIN, 0);
        analogWrite(GREENPIN,0);
        analogWrite(BLUEPIN, 250);
        break;
      case G1_GREEN_ON:
        analogWrite(REDPIN, 0);
        analogWrite(GREENPIN, 250);
        analogWrite(BLUEPIN,0);
        break;


The Block above is shown when the user selects different types of colors.


        for(int i = 0; i <150; i++)
        {
        analogWrite(REDPIN, i);
        analogWrite(GREENPIN,0 );
        analogWrite(BLUEPIN,0 );
        delay(50);
        }


The block above is my personal favorite block. This block happens when the user selects "Set the Mood". The the user selects this request the Arduino plays a part of a song from Marvin Gaye "Lets Get It On" and then runs through this "for" loop and gradually brightens a red light to "set the mood". This was a fun code because we had extra space and thought it was funny. 
