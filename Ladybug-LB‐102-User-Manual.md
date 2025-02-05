# Welcome

<img width="50" alt="image" src="https://github.com/user-attachments/assets/6b2922ad-34b0-436e-b666-d08bb5959561">

Thank you for purchasing the Ladybug LB-102 Portable Mixer!  

The Ladybug LB-102 Mixer is an inexpensive compact audio mixer, focused on the needs of beginning and intermediate square dance callers.  It works with all powered speakers (those that have a built-in amplifier). Add a dynamic microphone, 2 XLR cables (one for microphone, one for balanced audio out), and an Alto TX308 powered speaker (350W), to provide high-quality sound for up to 4 squares.  Or, swap in an Alto TS408 (2000W peak), and handle up to 8-10 squares.  Many powered speakers can also be linked together with standard XLR cables, for even more high-quality sound output, at low cost.

One 9 volt battery powers the Ladybug LB-102 for months of dances, and the Ladybug’s small size makes it easy to carry.

The entire design is under an [Open Source License](https://github.com/mpogue2/ladybug-mixer/blob/main/LICENSE.txt), so that anybody can modify it to fit their specific needs:
- [Schematic](https://github.com/mpogue2/ladybug-mixer/blob/main/V4/SCH_mixer%20project%20v2.4_2024-08-26.pdf)
- [PCB Layout (Gerber)](https://github.com/mpogue2/ladybug-mixer/blob/main/V4/Gerber_PCB2.4_2024-08-26.zip)
- [PCB layout (image)](https://github.com/mpogue2/ladybug-mixer/blob/main/V4/Cuprum_Preview_V2.4.pdf)
- [Mechanical enclosure](https://github.com/mpogue2/ladybug-mixer/tree/main/V3/Enclosure)
- [MCU firmware, compiled with Platform.IO and MS Visual Code](https://github.com/mpogue2/ladybug-mixer/tree/main/V3/Enclosure)

# Specifications
- 2 Music Inputs (1/8” stereo inputs), with input selector switch
- 2 Combo Mic Inputs (Lo-Z XLR or Hi-Z Hilton™-compatible 1/4“ plug) 
- Remote Volume Control Input (20KΩ Hilton™-compatible 1/8” plug)
- Low-noise Balanced Mono Output (XLR male)
- Separate Music (L) and Voice (R) out (1/8” stereo jack)
  - Music-only for a monitor speaker, or use Voice-only for hearing assist
- Uses a single 9V battery
  - Amazon Basics Alkaline ($1.50): about 100 hours, OR
  - Tenergy Lithium ($7.00): about 200 hours
- Low noise: -80dBfs
- Wide 3dB Bandwidth: Music 20Hz-20KHz, Voice 50Hz-20KHz
- Small size: 6.9”W x 2.5”H x 3.75”D (175 x 65 x 95 mm) 
- Light weight (with battery): 12.5oz (355g)
- Open Source Hardware, Software, and Mechanical Design

# Controls and Connectors

<img width="600" alt="image" src="https://github.com/user-attachments/assets/bdb7b070-38ea-4d4c-950f-089d87dc2198">

<img width="600" alt="image" src="https://github.com/user-attachments/assets/bad9df76-24bc-431f-a170-8ac8411dbd20">

<img width="600" alt="image" src="https://github.com/user-attachments/assets/a2ac37c7-27d5-40fe-980e-d461a84a7ef7">

# Connection Example

<img width="499" alt="image" src="https://github.com/user-attachments/assets/7a9601d6-f208-47b2-9b54-472583ce87da">

# Precautions

To ensure safe and proper use of your Ladybug LB-102 battery-powered audio mixer, please read and follow these precautions:

## Battery Safety
- Use only a fresh 9V alkaline or lithium battery.
- Remove the battery, if the mixer will not be used for an extended period.
- Dispose of used batteries properly according to local regulations.
- Do not attempt to recharge non-rechargeable batteries.

## Operation
- Avoid using the mixer in extremely hot, cold, humid, or dusty environments.  NOTE: On a hot day, the temperature inside your car can get up to 132 - 170 degrees F, which can cause both mechanical and electrical parts in your Ladybug mixer to fail. 
- Keep liquids away from the mixer to prevent electrical shorts or damage.
- Do not drop or subject the mixer to strong physical shocks.

## Maintenance
- Clean the mixer only with a dry, soft cloth.
- Do not use liquid cleaners or aerosol sprays.
- Refer all servicing to qualified personnel. Do not attempt to open or modify the mixer.

## Audio Levels
- Start with all volume controls at their lowest setting and gradually increase to avoid sudden loud noises.
- The Balanced XLR output connection must go ONLY to a balanced LINE LEVEL input connection (say, on a powered speaker).  Do NOT connect an XLR cable from the Ladybug Line-Level XLR output to an XLR MICROPHONE-level input (Bose users, I'm talking to you!).  The mic level expected on the MIC-input is on the order of 2 MILLI-volts, while the Ladybug's XLR output is on the order of 1-2 volts (a factor of 500X - 1000X too high!).  Bose users should connect the 1/8" Music L/Voice R jack on the Ladybug (Line-level) to the Bose's Line-level input (either 1/8" or 1/4" stereo jack).

## Interference
- Keep the mixer away from devices that may cause electromagnetic interference, such as mobile phones or wireless transmitters.

## Transportation
- Use the original packaging or a padded case when transporting the mixer to protect it from damage.

By following these precautions, you can help ensure the longevity of your audio mixer and maintain safe operation. If you have any questions or concerns, please contact us.

# 90-Day Limited Warranty

## Coverage
The Ladybug LB-102 audio mixer is warranted against manufacturing defects in materials and workmanship for a period of 90 days from the date of original retail purchase.

## What is Covered
This warranty covers defects in materials and workmanship in this product.

## What is Not Covered
This warranty does not cover:
1. Damage caused by accident, misuse, abuse, negligence, or improper operation.
2. Damage caused by an act of God, such as flood, lightning, earthquake, or other natural calamity.
3. Products with a missing or altered serial number.
4. Normal wear and tear or cosmetic damage.
5. Damage caused by attempted repair by anyone other than authorized personnel.
6. Consumables such as batteries.

## What We Will Do
Mike Pogue will, at his option, repair or replace the product at no charge, using new or refurbished replacement parts.

## How to Obtain Warranty Service
1. Contact Mike Pogue at "mpogue at zenstarstudio dot com" for troubleshooting and to obtain a Return Merchandise Authorization (RMA) number.
2. Ship the product to the address provided by customer service, with the RMA number clearly marked on the outside of the package.

## Limitation of Implied Warranties
ANY IMPLIED WARRANTIES, INCLUDING THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE, SHALL BE LIMITED TO THE DURATION OF THIS LIMITED WARRANTY. OTHERWISE THE REPAIR OR REPLACEMENT AS PROVIDED UNDER THIS EXPRESS LIMITED WARRANTY IS THE EXCLUSIVE REMEDY OF THE CONSUMER, AND IS PROVIDED IN LIEU OF ALL OTHER WARRANTIES, EXPRESS OR IMPLIED.

## Limitation of Liability
MIKE POGUE SHALL NOT BE LIABLE FOR ANY INCIDENTAL OR CONSEQUENTIAL DAMAGES FOR BREACH OF ANY EXPRESS OR IMPLIED WARRANTY ON THIS PRODUCT.

## Duration of Warranties
This warranty to the original user shall terminate and be of no further effect 90 days after the date of original retail sale. The warranty is invalid if the product is (A) damaged or not maintained as reasonable or necessary, (B) modified, altered, or used as part of any conversion kits, subassemblies, or any configurations not sold by Mike Pogue, (C) improperly installed, (D) serviced or repaired by someone other than Mike Pogue for a defect or malfunction covered by this warranty, or (E) installed or programmed by anyone other than as detailed by the owner's manual for this product.

This warranty gives you specific legal rights. You may also have other rights which vary from state to state.

For warranty support and service, please contact:
Mike Pogue
mpogue at zenstarstudio.com

# Troubleshooting

## Power LED does not come on
- Did you install a 9 volt Alkaline or Lithium battery?
- Does the 9 volt battery have any charge left in it?

## Power LED is blinking
- The shorter the ON time of the blinking LED, the less charge remains in the battery.  When the battery is completely dead, the LED will go completely off.

## No Sound
- Did you turn on the Ladybug mixer?  The white LED should be ON.
- Did you properly connect the music source (MUSIC 1 or MUSIC 2 jacks), and a microphone (COMBO JACK 1 or 2)?
- Is the slide switch slid all the way to the left (MUSIC 1 is input) or to the right (MUSIC 2 is input)
- Did you connect to the powered speaker with an XLR cable?
- Did you turn on the powered speaker?
- Did you turn the Main Volume up from zero on the powered speaker?
- Can you hear the laptop playing music, when the 1/8" cable is NOT plugged into the laptop's audio OUT jack?
- If you have a Remote Volume Control connected, is it plugged in all the way?  Is the control on the mic handle turned all the way clockwise (max volume position)?
- Did you turn the MUSIC VOLUME control up from zero on the mixer?

## Sound is faint, distorted, or noisy
- Is the volume setting on your laptop set appropriately?
- Is the volume too loud?  Try reducing the volume on your powered speaker.

## The microphone sound isn't clear enough
- Typical setting of the MIC TONE controls is between the 1 and 3 o'clock positions, which boosts treble frequencies and cuts bass frequencies.  NOTE: The 12 o'clock setting is flat (no change to treble or bass).

## The music sound isn't clear enough
- Adjust MUSIC BASS control downward, and TREBLE control upward.  Typical BASS and TREBLE positions might be around 10 o'clock and around 2 o'clock respectively.  You can also adjust the EQ controls on your laptop.

## I get Music but not Voice, or vise versa, when connecting via the 1/8" jack in the back
- The 1/8" rear jack puts music on the LEFT channel, and voice on the RIGHT channel.  This allows you to connect a hearing assist transmitter that transmits either Music or Voice or Both.  When connecting to a powered speaker like the Kustom PA-50, the Kustom's 1/8" input jack will mix the music and voice channels for you.

## Audio hum
- The Ladybug LB-102 Mixer itself produces essentially no noise or hum. If you have audible hum in your setup, it is usually caused by connecting two pieces of equipment thru the LB-102, where each piece of equipment is grounded to a different outlet.  A 3-pin to 2-pin "Ground Lift" adapter can sometimes help in these situations.  It often will eliminate hum if you plug all of your 120VAC-powered devices into the same outlet, so that they all use the same internal ground.

## The Music Volume is too high, compared to the Mic Volume
- Turn down the volume on your laptop, to provide a better balance between Music and Vocals going into the Ladybug Mixer.  You might then need to increase the volume on your powered speaker.  A little experimentation will give you the best settings for all the volume controls working together (Laptop Audio Output Volume, Ladybug Mixer Music Volume, Ladybug Mixer Mic Volume, Powered Speaker Volume).

## My Windows laptop going into MUSIC 1 is much louder than my Mac laptop going into MUSIC 2
- Windows laptops do tend to have a much higher audio output compared to Mac laptops.  In this case, switching between MUSIC 1 and MUSIC 2 might result in an undesirable change of volume level.  The Ladybug LB-102 mixer doesn't have individual AUX IN Volume Control for each MUSIC IN jack like a Hilton(TM) MA-220 does.  With the LB-102, this kind of volume matching needs to be done using the individual laptop audio controls.  The Windows laptop generally needs to reduce overall audio output volume to level 3 or 4, and the Mac laptop needs to increase the audio output volume to about level 9.

## I'm a Cuer, and I want to change the balance between the Left (Recorded Cues) and Right (Recorded Music) channels
- The Ladybug LB-102 mixer doesn't have a "balance" control like a Hilton(TM) MA-220 does.  With the LB-102, this kind of balance needs to be done using the laptop's audio controls.

## I don't get any voice output when I use a condenser microphone
- Condenser mics require "phantom power", which the LB-102 does not provide.

## I'm left-handed, and the Remote Volume Control feels "backward" to me
- Inside the LB-102 mixer, move jumper J1 from "OFF" (just hangs on 1 post) to "ON" (bridges the two posts).  This will reverse the direction of the Remote Volume Control for left-handed users.  NOTE: Jumper J2 doesn't do anything yet -- it's for future expansion.