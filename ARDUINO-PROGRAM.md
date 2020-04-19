#include <FastLED.h>

#define NUM_LEDS 25
 
#define LEDS_PIN 2
 
#define COLOR_ORDER GRB

CRGB leds[NUM_LEDS];

void setup() {

 int brightness;

FastLED.addLeds<WS2812,LEDS_PIN, COLOR_ORDER>(leds, NUM_LEDS);

  FastLED.setBrightness(brightness);

  //Set the 25 proximity sensors pins as inputs, from digital pin 3 to pin 28

  for(int pinNo = 0 + 3; pinNo<= 25 + 3;pinNo++) {

    pinMode(pinNo, INPUT);

  }

}


void loop() {

  for (int pinNo = 0; pinNo <= 25; pinNo++){

    leds[pinNo] = CRGB( 0, 255, 0);   //Set all 25 LEDs to green color
    
//If an object is detected on top of particular sensor, turn on the light 

    if (digitalRead(pinNo + 3) == LOW ) {

      leds[pinNo] = CRGB( 0, 0, 255); //Set the reactive LED to bluee

     }

   }

   FastLED.show(); // Update the LEDs

   delay(20);

}