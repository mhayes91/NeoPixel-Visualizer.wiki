# Welcome to My NeoPixel-Visualizer wiki! 
## Required Parts:
* 1 Neopixel Ring (the number of pixels doesn't matter for this project I used  )
* 1 3-cell battery holder(For this project I couldn't find a 3-cell battery so I used a 4-cell on instead. I mention how to hook this up later on)
* 3 AA batteries
* 4 jumper wire
* Optional(This parts will be used to make a base to sit the Neopixel ring on. You can either use a 3-d printer to print it out or cardboard to design it. I used a combination of both so it but the possibilities are unlimited how you may design it.)
* 3d Printer
* Cardboard
* Tape

 
## Connecting The Neopixel Ring: 
* One of the jumper wires should go to one of the two Ground holes on the Neopixel ring (it doesn't matter which one).  * The other end of the same wire should be plugged into the ground (GND) pin header on the Esplora.
* Attach another jumper wire from the battery holder to the other Ground hole on the Neopixel ring.
* the red wire from the battery holder should go to the "Power 5V DC" hole on the Neopixel ring.
* Another wire should go to the "Data Input" hole on the Neopixel ring, and should be plugged into the D7 pin header on            the Esplora
Side notes:
* if, like me, you have a 4-cell AA battery holder, solder a piece of wire across the terminals where one battery would go. This effectively makes it a 3-cell battery holder.  DO NOT power the Neopixel ring with all four AA batteries!  This will damage it!* 
*  It is connected to the "Data Out" hole and can be used for daisy-chaining Neopixel devices, if you like.