# README

## Temperature Box

## Key Features

The purpose of this box is to measure temperature in various locations around the lab and report them to a computer. This information is then used for an interlock system.

The setup takes advantage of thermoelectric effect - the conversion of temperature differences into electric voltage. For more information and a simple explanation visit [here](https://www.tf.uni-kiel.de/matwis/amat/elmat_en/kap_2/advanced/t2_3_2.html). 

The basic idea is a temperature gradient across a conductor drives an open-circuit voltage:

$$
\nabla V = -S\nabla T
$$

Where S is the Seebeck coefficient, typically μV/K. In a circuit made of two dissimilar conductors A and B (a thermocouple), the measured voltage depends only on the difference in Seebeck coefficients and the temperature difference between junctions. 

This is why you need a junction pair — a single homogeneous wire produces no net EMF you can extract externally. This is also why cold-junction compensation matters in real thermocouples, as you're always measuring a relative Seebeck voltage against some reference temperature.

The USB-TC hardware automatically corrects and zeroes your temperature measurement with respect to 0C, called cold junction compensation. Thus you do not have to worry about calibrating the USB-TC. The manual for the USB-TC is in the folder as well.

## Assembly Instructions

1. Waterjet front panel of enclosure. CAD files provided below. Then assemble enclosure according to manual. Leave the top off until all electrical components are in
2. Insert and secure the thermocouple panel mounts onto front panel. Do not insert flat-pin connectors yet. Place USB-TC’s inside box.
3. Cut a segment of thermocouple wire. Remove outside insulation (brown for type K) for short segment at each end. There should be two wires, a red wire and wire of another color (yellow for type K), at each end.
4. Unscrew the two screws on the back of female flat-pin connector and remove the cover. Loosen the two screws inside. Insert red wire end under negative screw and yellow wire under positive screw. Tighten screws. Put cover back on and secure with the screws removed previously.
5. Insert female flat-pin connector into panel mount. Attach other end to C#H and C#L ports. Make sure to attach negative wire to C#L and the positive to C#H.
6. Repeat steps 3-5 as needed - up to 8 times per USB-TC.
7. Attach USB cables USB-TC and secure to front panel. The inside of the box is now complete.
8. Important - MAKE SURE TO BE CONSISTENT with the ports you are connecting each wire to and orient all flat pin connectors the same way in the panel mount.
9. To measure the temperature at a certain point repeat steps 3 and 4, this time with the male flat pin connector. At the other end of the thermocouple wire, epoxy the red and yellow wires together. 
10. Connect the USB-TC’s to a computer, plug the male flat pin connector into the panel and you can begin measuring temperature.
11. Taping the USTC to the box after full testing with any tape (eg. kapton tape)

## Front Panel

The front panel contains:

- 4 panel mount inserts (4 ports each, total 16)
- 2 openings for USB port

## CAD Files

Located in OneDrive - Johns Hopkins/Jianwei Wang’s Files - Tin/CAD/Electronics/TemperatureBox

## Waterjet Files:
Front Panel: "D:\OneDrive - Johns Hopkins\Tin\CAD\Electronics\TemperatureBox\Temp_Front_panel.DXF"
