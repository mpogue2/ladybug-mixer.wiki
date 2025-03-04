## Order of operations:

1. **Balanced Output Jack**: pins 1/2/3 = Brown(GND)/Red(HOT)/Orange(COLD), 40mm flat cable, tin the PCB side.

V2.2 board: insert wires RED/BROWN/ORANGE into PCB pins 1/2/3 respectively. 

V2.4 board: insert wires BROWN/ORANGE/RED into PCB pins 1/2/3 respectively.
 
In the V2.4 schematic on JST connector, GND is pin 1, COLD is pin 2, HOT is pin 3.  
On XLR connector, Brown/pin 1 is GND, Red/pin 2 is HOT, Orange/pin 3 is COLD.  

So, on the V2.4 board, JST pin 1 = GND --> BROWN on XLR, pin 2 = COLD --> ORANGE on XLR, pin 3 = HOT --> RED on XLR.  This is different from the earlier V2.2 board. Correct order for the V2.4 board is BROWN/ORANGE/RED for pins 1/2/3 respectively.  

NOTE: On early 2.4 boards, the wiring was accidentally wired for V2.2.  It should be JST pin 1 (Red) --> XLR pin 1 (GND), JST pin 2 (Brown) --> XLR pin 3 (COLD), JST pin 3 (orange) --> XLR pin 2 (HOT).  So, from left to right viewed from the back, on the board it's JST pins 1/2/3 = red/brown/orange, and since we're moving just the XLR side of the wires, XLR 1/3/2 = red/brown/orange (all 3 wires move). This only affected a couple of devices.  The correct wiring is L-to-R on JST connects to L-to-R on rear of XLR.

**To check this, ensure (with an ohmmeter) that pin 1 (ground) of the XLR Balanced Output connector is connected to pin 1 (ground) on the XLR MIC IN connector.**

2. **Music/Voice Out**: pins 1/2/3 = Brown(GND/Sleeve)/Red(Tip)/Orange(Ring), 70mm flat cable, tin both ends, and insert ORANGE/RED/BROWN into PCB pins 1/2/3 respectively
3. **Remote Volume Jack**: pins 1/2 = Black(GND)/White, 55mm flat cable, tin both ends, and insert BLACK/WHITE into PCB (BLACK on the LEFT)
4. **XLR board**: 2 flat cables needed (one BROWN/RED/ORANGE, other YELLOW/GREEN/BLUE) each 50mm, time both ends, and insert one end into the CONNECTOR SIDE of the XLR board, other end into PCB Top Side.  It's a straight across mapping, no twists in the cables.
5. **Battery assembly**: Wooden spacer behind toggle switch, 1 of toggle switch goes on TOP, battery box cut off connector, leave long leads, then cut Black to 30mm, Red to max length.  On 3-pin connector, cut Red 100mm, Black 40mm, Yellow 50mm.  Strip RED and BLACK only.  Take one YELLOW heat shrink tubing, and cut in half.  First half binds YELLOW wire to RED wire on 3-pin connector.  Second half covers the join between battery BLACK and 3-pin connector BLACK.  The two loose red wires go to the rocker switch (power), but don't solder these to the rocker switch until the last possible moment.  Leave battery box loose (otherwise it will block installation of the Main PCB).
6. **Music 1/2 jacks and Switch**:  Make a 5cm flat cable with BROWN/RED/ORANGE, and tin on both ends.  Using the YELLOW and RED battery wire snipped off in step 5, make 2 short (XX mm?) Red and 2 short (XX mm?) Yellow wires.  Mount all 3 components in a top piece used as a fixture. Solder Red/Yellow wires to far sides of the switch.  
   - Use BLACK battery wire to connect the two jacks (pin 1, GND).  
   - Connect Left Red to Music 2 pin 2, Right Red to Music 1 pin 2.  Connect Left Yellow to Music 2 pin 3, Right Yellow to Music 1 pin 3.  
   - Now connect 5cm flat cable: BROWN to pins 1 (GND), RED to center of slide switch (pins 2), ORANGE to center of slide switch (pins 3).  Connect other end of flat cable to PCB MUSIC 1 (or 2, it doesn't matter) from the top, BROWN (PCB connector pin 1, GND), RED (PCB connector pin 2), ORANGE (PCB connector pin 3).
   - remove the assembly from the fixture, and install in top housing.  Use M2 screws (no nuts) for the slide switch.
7. **Install board into housing**
   - If you haven't done so already, flash the board with the latest firmware.
   - install connectors, use special triangle-thread screws for the XLR jacks (don't screw/unscrew them too much, they have a limited lifetime)
   - tighten all nuts
   - install battery box (M2.5 x 8 screws and nuts), and solder red wires to the power switch terminals.  Plug the connector into the board.
   - Make sure that jumpers J1 and J2 are present.  For "normal" Remote Volume Control direction, J1 must be OFF (just hang it on ONE of the two posts).  Use J1 on BOTH of the J1 posts for "reversed" RVC operation.  J2 is currently unused by the firmware -- it's there for future expansion.
8. **Install black base**
   - Uses M2.5 screws
9. **Test**

## New Instructions for JST-PH2 strategy

Because of long assembly times, I'm moving to tiny board with JST-PH 2.0 connectors on them.  Eventually, everything will be built in China, and assembled in the USA by just plugging cable together (very little soldering).

In the short term, I'm experimenting with small PCB's (about 35 cents each) to act as easy-to-solder-to boards.  These have JST-PH 2.0mm connectors on them (2-pin and 3-pin) to allow them to mate with JST-PH 2.0 connectors on the main board (which is already designed for these).  Removing them was a cost savings measure, but it came at the price of a LOT of hand-soldering, which I'm now going to eliminate by putting the connectors back in, and doing the hand-soldering in China.  Overall, the cost will be lower, because the time-to-assemble will be more like 15 minutes than the current 3 hours.

Temporary instructions for soldering these in the US (later on, only the switch will be soldered on in the US):
1. **Music 1/2 jacks and DPDT Switch**: 
    - cut off 2x5 header block using flush cutters.  Be careful to first cut a 2x6 block, and then carefully remove the extra 2 pins and black plastic.
    - hand solder to the PCB, but ONLY pins 1,3,5
    - remove pins 2,4 (leave the black plastic there)
    - solder on the JST-PH 2.0 3-pin socket (be careful of which side!)
    - solder on the 2 * 3.5mm jacks (other side!)
    - cut DPDT switch pins down to the right length and bend tips slightly in
    - insert DPDT onto pins 1,3,5
    - mount into fixture with 2 3.5mm jack nuts, and 2 M2 screws
    - solder 6 pins on the DPDT switch
    - remove nuts and pins
    - DONE.

## HINTS:
1. Use a cutting tool (flush cutter or xacto knife) to separate the ribbon cable into 3-wire (Brown/Red/Orange, Yellow/Green/Blue) and 2-wire (Black/White) sections.
2. Cut the ribbon cable sections to length as per the above instructions.  Per device, you'll need: B/R/O (1 * 4cm, 2 * 5cm, 1 * 7cm), B/W (1 * 5.5cm), and Y/G/B (1 * 5cm).
3. An xacto knife or razor blade can be used to score each end of each short cable (both sides).  However, a small nail clipper works well, too, and it scores both sides at the same time, without cutting the stranded wire inside.  Then, use a pliers (with horizontal grooves on the jaws to get a good grip, not the smooth-jawed kind) to pull the insulation straight off the end.  In my experience, this gives a very clean insulation break on each end of each of the wires.
4. Tin, if desired.  (NOTE: I've stopped doing any tinning at all, because it doesn't seem to be much faster.)
5. Further part the individual wires using the xacto knife or flush cutter, to make them easier to wire to the jacks.

## TOOLS NEEDED FOR ASSEMBLY:
    - XLR connector special Neutrik screws (6): medium philips
    - DPDT switch M2 screws (2): 1.3mm hex (very small)
    - 3.5mm jacks (4): 10mm deep socket
    - Battery box M2.5 screws: TBD