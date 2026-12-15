# Tin Interlock System

# Overview

The purpose of setting up this interlock system is to protect all the important appliances and devices on the tin experiment. 

## Things to protect

1. MOT coils. They cannot get too hot — that can cause dramatic increase of the resistance of the copper and brass on the coil.

2. Slowing Coils. These also cannot get too hot for risk of going over 

3. A lot more other things. 

![Box CAD](Images/BoxDiagram.png)
    

## Interlock general principles

This interlock box is our last defense against any unexpected accident. We simply directly measure temperature. If the temperature is high, the box simply shuts down the power supplies in a hardware way. 

On top of that, we also detect whether the water cooling is on. If the water cooling is off, we also don’t let all the power supplies on. 

Therefore, we do a multiplication of the signal. This multiplication is done in a hard-ware way by the AND gate. If both the temperature and the water cooling are fine, that’s a TRUE signal for the box to keep everything on. All other cases will result in a FALSE.

![Box Logic](Images/ANDdiagram.png)

To make things safe, it’s in an actively-ON configuration. The box contains an Arduino running a checking loop. At the beginning of a loop, it assumes it should keep things off.  And then it checks whether there’s error signal coming from the computer or the hardware. It only decides to keep things on if it concludes everything is fine at the end of the loop.

This manner can avoid accidents caused by fake messages from the computer. It only needs the computer to tell it to keep things on, and it does not need the computer to tell it to shut things off. Let’s say if the computer dies because of anything, like a power blip or program error, it couldn’t receive messages, and it’ll decide to shut things off. 

Also, if the Arduino dies, there’s no active TRUE signal. This also shuts things off.

So we have to use this interlock box to controlpower supplies and the TDK-Lambda. We connect BK-precision power supplies’ power to the Crydom relays. These relays are controlled by a digital signal input, which is that result signal after multiplication of the temperature and water cooling signals. High means keeping the supplies on, and vice versa. 

The temperature is taken by USB-TC, for which we have built separate temperature box. They are available from Amazon, and are pretty handy for taking temperatures from thermalcouple wires. The temperature will be sent to the computer. The worker thread will check whether the temperature measurement results make sense. It’ll report to the background interlock checker of the main GUI. 

That bg_interlock_checker of the GUI is constantly talking with the Arduino. It sends “Y” if no error is reported to it by other devices’ workers. Otherwise, it sends “N”. 

On the Arduino side, let’s see what happens in every loop. At the beginning of each loop, it assumes that it should turn off everything. It has an output voltage. It will suck up all the info sent from the computer that’s stored in the serial buffer, and check this train of messages. If there’s any one “N” in that, it will output a negative voltage. Things will be off then.

## Heatsink considerations

On Crydom’s YouTube site, they mentioned the concern of heatsinking. Per amp of current into the relay there will be  $\rm 1\,W$ of heat generated.

The BK Precision power supplies draw up to 9.5A from the wall, which means, according to this video, a heating power of ~10W on the relays. Now we have four relays controlling four Zeeman slower supplies. 

So the total heating power is no more than 60W, not to mention that the supplies won’t always run at full currents.

As a comparison, the AOM box we made has three amplifiers, each with a heating power of 20W. That box worked fine without fan cooling. But this interlock box still has two fans.

So our current conclusion is that we don’t need water cooling for the relays.

# Descriptions of functions of the hardware


## Temperature Box 


You can buy USB-TCs, convenient stations for measuring temperatures from thermal couples, very easily from Amazon.

[https://www.amazon.com/gp/product/B001END72K/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B001END72K/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

More detailed instructions are in the temperature box document in the Electronics repository for tin, but the gist is to connect the thermal couple wires to the USB-TC, and download their software (instacal and libraries it carries along) and test the readings. Then read via python codes.

![Temperature Box](Images/TempBox.jpg)

One lesson we learnt is that the USB-TC boards should not be read simultaneously. Say you have two USB-TC boards. You cannot have python initiate two threads, and parallelly use the mcculw library to read from the two boards separately. This will cause conflict and knock both boards off connection. 

Currently our GUI reads the two boards one by one. This never caused a problem again.

## Crydom relays

[CWD2425-10 Sensata-Crydom | Relays | DigiKey](https://www.digikey.com/en/products/detail/sensata-crydom/CWD2425-10/750308)  

These relays need a minimum voltage of 3V for its control high voltage. Their control driving current is usually $10\sim 15\,\rm mA$.

<aside>
💡 One disturbing thing to me is that during testing, I was using a 5V AC-DC converter to power the IC breadboard, and a RIGOL to send a high signal to the flow switch signal port, and then I saw that when everything in the box turned on, the RIGOL channel was outputting 0.14 A.

This is confusing because the flow switch signal only plays a role of supplying a control voltage in the IC. It shouldn’t use a big current.

</aside>

## TDK-Lambda

Because we cannot use a simple crydom relay to control the power of the TDK-Lambdas, we take advantage of the “SHUT OFF” signal port of the TDK-Lambdas.

The J1 connector on the back and the function of the J1-15 SO signal:

![TDK Lambda](Images/TDKLambda.png)

![TDK Lambda](Images/TDKLambda2.png)

![TDK Lambda](Images/TDKLambda3.png)

Currently we are using the “Up” logic. When the J1-2 and J1-15 pins are short, the power supply’s output is ON, and when their connection is open, the power supply’s output is “SO”. 

<aside>
💡 Note: SO (shut off) state is not equivalent to the output OFF state. Note two things:
1. When the power supply’s output is OFF, even if the two pins are open, the power supply won’t get into SO state. 
2. When the power supply’s output is ON, and a SO signal is triggered, the power supply will get into SO state. However, if now that SO signal is flipped, the power supply still won’t get out of SO state. You have to manually operate on the front panel to make the output state get into ON.

</aside>

We are currently realizing this logic using a [solid-state relay](https://www.amazon.com/LM-YN-2-Channel-Optocoupler-Isolation/dp/B072Z3SWDR/ref=sr_1_3?crid=31AKPL57P0ONP&dib=eyJ2IjoiMSJ9.F1uBoX3gKxZ087En5B55t6i-KTDs7apAlXD6yR7B3dPyRBRccqDBJBXbYSciLsv7hP-hLd236lbT6XPhnbIrc3y18D-l_IiMd-17d_KzyjsAcnmMtrqjCz_F4If216E8dV5OpTBDlQRxMuyxEs58SQ0vTUGkVDpyIn2OkPZkKqAZkeMtBbKpDWgA3PXBBIfLwlSOGF7kx2kbMUvKsLsFOD-7tV5RuDtpTNyCgeBuL7s.2wfP7tWTVYFdOkfBjRj4tZnQqpMGEh1vvk0-1jG4Bh8&dib_tag=se&keywords=solid+state+relay&qid=1784670560&sprefix=solid+state+relay%2Caps%2C158&sr=8-3). The output of the solid state relay is arranged in series such that the output circuit will only be on if both inputs are on - and so one input is from the arduino and another from the flow switch.

When both the Arduino and flow switch decide there is no issue and everything should be on, it outputs a HIGH signal to the trigger of this relay, making the two pins J1-2 & J1-15 short. This leaves the TDK-Lambdas on.

Now imagine there’s a certain case where the Arduino’s or flow switches power is cut, then the relay loses a HIGH trigger and will open the two pins J1-2 & J1-15, so that the TDK-Lambdas are shut off. Therefore, this system is safe in the circumstance of a bad power failure in the lab.

<aside>
💡 This relay is powered by the Arduino’s 5V channel.

</aside>

## IC AND Gate

The logic model of this gate is simple, $A\cdot B=Y$

This gate has four channels:

![Diagram](Images/ANDgate.png)

A fatal lesson that we learnt from reality tests is that we need to make sure all the pins here must be at a deterministic voltage. This is quoted from their [manual](https://www.ti.com/lit/ds/symlink/cd74ac08.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1740593137289&ref_url=https%253A%252F%252Fwww.ti.com%252Fgeneral%252Fdocs%252Fsuppproductinfo.tsp%253FdistId%253D10%2526gotoUrl%253Dhttps%253A%252F%252Fwww.ti.com%252Flit%252Fgpn%252Fcd74ac08): “All unused inputs of the device must be held at VCC or GND to ensure proper device operation”. 

<aside>
💡

The reason for this can be seen in this picture that shows a simple model of the gate. As is seen, the input voltage is passed to two gates that are in series connected, one of which is p-doped and the other n-doped. If the input voltage is low, then $\rm Q_p$ is enabled, and the output voltage will be $V_{\rm CC}$. The other way will, in the same logic, yield an output of $\rm GND$.

However, if the voltage is left at an indeterministic value, then maybe both $\rm Q_p, Q_n$ are enabled, and there will be surge currents from $V_{\rm CC}$ to $\rm GND$. This will burn the components.

![Voltage](Images/Voltage.png)

</aside>

The solution to this is just a pull-down resistor, pulling down to $\rm GND$.

From the manual of the IC board, we are referred to a specific technical report [**Implications of Slow or Floating CMOS Inputs (Rev. E)**](https://www.ti.com/lit/an/scba004e/scba004e.pdf?ts=1740556855053)

There, a way to estimate the proper pull-down resistance can be found. Basically, to ensure that surge currents don’t happen, but also the board still reacts fast, typical values of the resistance is $\rm 1\,k\Omega\sim 10\,k\Omega$. It seems that I didn’t take down the resistance I used at the time, but from the color code of the resistor in the picture I took, it’s possibly $1\rm \,k\Omega$.

## Flow switch

We use this all-metal flow-switch [4960K25](https://www.mcmaster.com/4960K25)

We have to use two of these fittings: [51235K117](https://www.mcmaster.com/51235K117)


Do not use a giant clamping vice to tighten this crazily. If you do it too crazily, it cracks like above.

When there’s no flow, red and black are short. When there’s a flow, orange and black are short.

So I use the black wire as the signal wire. I connect the orange wire to a DC 5V, and the red wire to GND. This way, the flow switch outputs (in the black wire) a high voltage when there’s a flow.

Be aware that the flow switch has a designated direction of flow. We destroyed a flow switch (it’s $300!) by messing up the direction. Now we put a [check valve](https://www.mcmaster.com/3208K31/) there. 


# Instructions

![Box View](Images/BoxAerial.jpg)

## First Setup

In the original version of this document there was very little guidance on how to actually build the box, and this section will attempt to rectify that. 

First, assemble the chassis. Attach the crydom relays onto a waterjeted aluminum plate and place in box - make sure to use thermal paste on the bottom of the crydom relays for preventing overheating. Make sure to align the crydom relays in the same direction.

Attach male and female AC terminals to box. Solder the ground and negative ends from AC Female terminal to AC male terminal. For grounding purposes create a junction with a grounded wire (AWG14 green) to connect to a common ground later on (See the wagyu connecter in the middle of th photo). Using the ring terminals, route the postive wire through a crydom relay on the output side (8 times). In our box these are the AWG14 white and red wires.

## AND Gate

![PCB photo](Images/ANDphoto.jpg)

Each AND gate gets one signal from the arduino and one from the flow switch. For the arduino, what that looks like in practice is the arduino will have 8 output wires and each individual system gets one each. In our box these are the blue and purple wires.

 However the flow switch is only one signal (here the yellow wire from BNC, though it does not have to be), and so you need to connect the flow switch inputs in parallel.

Solder at least 2 IC AND gates onto a pcb board (8 total). For each individual AND gate, one input should be from the arduino and another from the flow switch. 

Solder another wire to each output port of the AND gate. Attach these using the ring terminals to the input side of the crydom relays. In our box these are the orange wires.

Note about the pull-down resistors - ground each input row in the pcb with a resistor. This does ont harm the system in any way and prevents phantom voltages as discussed earlier in the document. Make sure to not ground any output rows.

## Arduino

Short discussion of Arduino. For our setup we use pins 2-10 as output signals of arduino. The first two pins of the Arduino are generally used for communicating with Arduino, so avoid using them as you will not get the signal you want.

Important note - to avoid crosstalk from Arduino to flow switch make sure to test the pcb board with a multimeter before finishing work. Thus, also be careful while soldering. Would also highly recommend using insulating tape on the bottom.

## Powering & Grounding

Use the barrel jack plug to power the pcb board AND gates. The Arduino will be powered by a computer via usb.

Power the solid state relay from the Arduino 5V port. Make sure to ground.

For the grounding of the box's electronics, we connect them all to a common pin on the chassis. Make sure to ground every crydom relay, the AND gates, the arduino, and the solid state relay. Always make sure the GND is secured everywhere. In this box, we have AWG14 green wires wherever necessary to guarantee GND is shared properly.

As a final step install the fans. 


![Box Side View](Images/BoxSide.jpg)

</aside>

# Bill of Materials

1. The box. Bud industries HC-14099
[HC-14099 Bud Industries | Boxes, Enclosures, Racks | DigiKey](https://www.digikey.com/en/products/detail/bud-industries/HC-14099/428987?s=N4IgTCBcDaIMwHYEFoCMY4A5kDkAiIAugL5A) 
By the way, you can find the CAD file for this thing very conveniently from [ValuLine Chassis Enclosure HC-14099 - Bud Industries](https://www.budind.com/product/general-use-boxes/valuline-series-chassis-enclosure/hc-14099/#group=series-products&external_dimensions_group=0&internal_dimensions=0&general_use_handles_group=0) or:
[HC-14099.STEP - Google Drive](https://drive.google.com/file/d/1RqN9gd51y3HohHnkWQGmM_htOA3SXGAn/view)
2. AC terminals
[6100.3300 SCHURTER Inc. | Connectors, Interconnects | DigiKey](https://www.digikey.com/en/products/detail/schurter-inc/6100-3300/569903) 
It uses #6 screws in the holes.
3. AC female terminals with wires soldered
[https://www.amazon.com/dp/B09V27W6H6?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_21&th=1](https://www.amazon.com/dp/B09V27W6H6?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_21&th=1)
4. Crydom relay
[CWD2425-10 Sensata-Crydom | Relays | DigiKey](https://www.digikey.com/en/products/detail/sensata-crydom/CWD2425-10/750308) 
5. Ring terminals
The screws used for AC output is #8-32. This guides me to choose (no red available):
Yellow: [0190580041 Molex | Connectors, Interconnects | DigiKey](https://www.digikey.com/en/products/detail/molex/0190580041/3186548)
White (shallow blue0: [0190730073 Molex | Connectors, Interconnects | DigiKey](https://www.digikey.com/en/products/detail/molex/0190730073/3185961)
The screws used for DC input have a diameter roughly  $0.131''$. This means it’s roughly fitting in stud 6 ring terminals. But note that we shouldn’t use too thick wires for control. So 
for red: [0190700040 Molex | Connectors, Interconnects | DigiKey](https://www.digikey.com/en/products/detail/molex/0190700040/279074?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Supplier_Focus%20Supplier&utm_term=&utm_content=&utm_id=go_cmp-20243063242_adg-_ad-__dev-c_ext-_prd-279074_sig-Cj0KCQiAr8eqBhD3ARIsAIe-buMNunh57pl5xTr4gUqmLmoRvITzW3eiO9P7GDsi4fvp3HJ8nk1YgAkaAsWOEALw_wcB&gad_source=1&gclid=Cj0KCQiAr8eqBhD3ARIsAIe-buMNunh57pl5xTr4gUqmLmoRvITzW3eiO9P7GDsi4fvp3HJ8nk1YgAkaAsWOEALw_wcB)
for purple (no black available): [0190730012 Molex | Connectors, Interconnects | DigiKey](https://www.digikey.com/en/products/detail/molex/0190730012/3044282)
6. AC wires
Because the BK-Precision power supplies are rated up to $9.5\rm\,A$, we can choose AWG 14 wires.
Ground wire: [541419 GR005 Alpha Wire | Cables, Wires | DigiKey](https://www.digikey.com/en/products/detail/alpha-wire/541419-GR005/3712743)
****Red wire: [541419 RD005 Alpha Wire | Cables, Wires | DigiKey](https://www.digikey.com/en/products/detail/alpha-wire/541419%2520RD005/3712753?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Category_Cables%20and%20Wires&utm_term=&utm_content=&utm_id=go_cmp-20053924771_adg-_ad-__dev-c_ext-_prd-3712753_sig-CjwKCAiA0syqBhBxEiwAeNx9Ny9yYvIJ6ZlkssNlpqp5WqWXwsVyz2akXWCoQWTMRUVzK5qUVL7tOxoCHzgQAvD_BwE&gclid=CjwKCAiA0syqBhBxEiwAeNx9Ny9yYvIJ6ZlkssNlpqp5WqWXwsVyz2akXWCoQWTMRUVzK5qUVL7tOxoCHzgQAvD_BwE)
****Black wire [541419 BK005 Alpha Wire | Cables, Wires | DigiKey](https://www.digikey.com/en/products/detail/alpha-wire/541419-BK005/3712731)
    
    The way to find these wires are easy. Once you’ve found one, you can go to their manufacturer website and find all the other colors.
    

<aside>
💡 The AWG table: [AWG - American Wire Gauge Current Ratings (engineeringtoolbox.com)](https://www.engineeringtoolbox.com/wire-gauges-d_419.html)
Let’s say the red wire is AWG 14. However, if we look at the resistance from its datasheet, it’s $2.6\rm\,\Omega/1000 \,m$. Therefore, in this sense, this wire is even better than the AWG 10 wire from the AWG table. And the wire has 19 strands, so according to the table, it can at least carry $21\rm\,A$ of currents.

</aside>

1. Arduino UNO REV3
[Amazon.com: Arduino Uno REV3 [A000066] : Electronics](https://www.amazon.com/gp/product/B008GRTSV6/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1)
    
2.  BNC (insulating) connectors
3. USB-B panel mount
[907 Adafruit Industries LLC | Cable Assemblies | DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/907/5844684?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_High%20ROAS%20Categories&utm_term=&utm_content=&gad_source=1&gclid=Cj0KCQiAr8eqBhD3ARIsAIe-buNB4XG73MIGIFPe4aej4fGEJjVbbARDebao8yih78KRkZYYt3FKYO0aAhvKEALw_wcB)
4. $6''\times 12''$  Al sheet
[Multipurpose 6061 Aluminum, 1/4" Thick x 6" Wide | McMaster-Carr](https://www.mcmaster.com/8975K437/)
5. Small fans to fit into the box. I chose these AC fans: 
[https://www.amazon.com/gp/product/B0BG73WYCZ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B0BG73WYCZ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
6. AND gate： CD74AC08E
7. Solid-state relays 
[https://www.amazon.com/dp/B072Z3SWDR?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_32](https://www.amazon.com/dp/B072Z3SWDR?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_32)
and
[https://www.amazon.com/dp/B072Z628LP?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_33](https://www.amazon.com/dp/B072Z628LP?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_33)
8. Pull-down resistors for the AND gate. I’m using 1k resistors.
[https://www.amazon.com/dp/B0B4G8HQD1?psc=1&ref=ppx_yo2ov_dt_b_product_details](https://www.amazon.com/dp/B0B4G8HQD1?psc=1&ref=ppx_yo2ov_dt_b_product_details)
9. DC power to wire terminal adapters, like 
[https://www.digikey.com/en/products/detail/sparkfun-electronics/PRT-10288/6163697?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=Pmax_Shopping_Kemet_0399_Co-op&utm_term=&utm_content=&utm_id=go_cmp-21006314577_adg-_ad-__dev-c_ext-_prd-6163697_sig-EAIaIQobChMIspXVvvT-hQMVODIIBR1XHgWNEAQYASABEgJOGPD_BwE&gad_source=1&gclid=EAIaIQobChMIspXVvvT-hQMVODIIBR1XHgWNEAQYASABEgJOGPD_BwE](https://www.digikey.com/en/products/detail/sparkfun-electronics/PRT-10288/6163697?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=Pmax_Shopping_Kemet_0399_Co-op&utm_term=&utm_content=&utm_id=go_cmp-21006314577_adg-_ad-__dev-c_ext-_prd-6163697_sig-EAIaIQobChMIspXVvvT-hQMVODIIBR1XHgWNEAQYASABEgJOGPD_BwE&gad_source=1&gclid=EAIaIQobChMIspXVvvT-hQMVODIIBR1XHgWNEAQYASABEgJOGPD_BwE)
10. All-metal flow switch [4960K25](https://www.mcmaster.com/4960K25)
11. Tube fitting 1/2’’ OD [https://www.mcmaster.com/51235K117/](https://www.mcmaster.com/51235K117/) 
12. Check valve [https://www.mcmaster.com/3208K31/](https://www.mcmaster.com/3208K31/)
