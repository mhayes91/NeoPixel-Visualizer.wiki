# Welcome to My NeoPixel-Visualizer wiki! 
## Required Parts:
* 1 Arduino Esplora (You may use the uno also but it doesn't have a mic so you will have to buy the mic attachment in order to light up the ring based off sound)
* 1 Neopixel Ring (the number of pixels doesn't matter for this project I used  )
* 1 3-cell battery holder(For this project I couldn't find a 3-cell battery so I used a 4-cell on instead. I mention how to hook this up later on)
* 3 AA batteries
* 4-5 jumper wires (depending on battery cell count)
* Optional(These parts will be used to make a base to sit the Neopixel ring on. You can either use a 3-d printer to print it out or cardboard to design it. I used a combination of both but the possibilities are unlimited on how you may design it.)
* 3d Printer
* Cardboard
* Tape / Glue
 
## Connecting The Neopixel Ring: 
* One of the jumper wires should go to one of the two Ground holes on the Neopixel ring (it doesn't matter which one).  * The other end of the same wire should be plugged into the ground (GND) pin header on the Esplora.
* Attach another jumper wire from the battery holder to the other Ground hole on the Neopixel ring.
* the red wire from the battery holder should go to the "Power 5V DC" hole on the Neopixel ring.
* Another wire should go to the "Data Input" hole on the Neopixel ring, and should be plugged into the D7 pin header on the Esplora 
Side notes:
* if you have a 4-cell AA battery holder, solder a piece of wire across the terminals where one battery would go. This effectively makes it a 3-cell battery holder.  DO NOT power the Neopixel ring with all four AA batteries!  This will damage it!*(This is where the fifth jumper wire will come into use) 
*  It is connected to the "Data Out" hole and can be used for chaining Neopixel devices, if you like.
* You may use the following link to see diagram of the header pins for the eslpora / [Esplora Header Pin Diagram](http://21stdigitalhome.blogspot.com/2012/12/esplora-expansion-header-pinouts.html)

## Creating The Base To Hold Neopixel Ring:
* Once you've created connected the Neopixel ring you will need something to hold the ring in so it doesn't sit out completely exposed
* This part is completely optional and is not required but it allows you use a little creativity to create something that houses the Neopixel ring and makes it look a little more presentable. It also helps hides some of the wires.
* If you have 3-d printer you may use it to create a box that acts as a base to hold the battery and sit the Neopixel ring on top of 
* I used card board for this part and just simply folded it into a rectangle shape and made it big enough to hold Neopixel Ring (Once again the choice is yours how you design it)
* To hold the the Neopixel ring I used a 3-d printed box that had one open side to show the NeoPixel ring and had small opening on the other side to allow the wires to escape for wiring (If you don't have a 3-d printer card board or some anything else will work as well)
* Once both of those were created I taped the box on top the base and inserted the ring into the open side of the box and stuffed the wires on the other side through the small openings(Your welcome to glue this part I used tape because I wasn't sure how often or when I would modify the design)
* Side Notes:
* If you design the box you may want to use longer wire on the Neopixel ring to help the reach their sources (I used wire extensions for this instead of longer wire)
* Be sure to wire the ring before you insert it into the box this will make it much easier to hookup later on 

