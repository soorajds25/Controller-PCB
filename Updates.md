## Update
1. fixed
2. power mux added, since the ic tps2121 is difficult to source, another jumper system is implemented to use instead of the power mux.
3. INA226 not connected yet.
4 still not used
5. pull down resistor was for xshut pins
6. esp32 s3 n16r2 is being used
7. fixed
f1 polyfused footprint matched with the product being used.
CAN bus jumper added,
R16 can be shorted, in the real PCB
encoder issue not yet fixed(planning to use SN74LVC2G17 ic for level shifting)
TXD0/RXD0 header added

## Update 2
1. Not fixed, i am bit confused on how to modify the footprint
2. I added 3 pin header in several places for ensuring maximum safety, J21 used to select whether 12v is feed to the Buck converter U4 or +5V which is selected from J22. J22 is a three pin header which can select 5v from usb or buck converter output.
3. fixed this issue by the proposed solution in 2
4. Added two jumpers for servo so it can be removed when testing the board and not accidentally draw too much current.
5. I am confused here as well several buttons are available online and each has different footprint, most of them i need to custom design, hence needed to fix one button.
6. i2c mux not used yet, just kept there.
7. done
8. done
9. done
10. done
11. resistor values can always be calculated and figured out later, anyway as of now this power mux is very likely not going to be used, since the TPS2121 is difficult to get in INDIA.
12. it is fine
13. noted
14. still pending to fix
15. fixed

## Update 3
no notes

## Update 4
final schematic

## Update 5
Added status LEDs

## Update 6
Added Test Points and marked some components as Do Not Place(DNP)

## Update 7
Footprint added for testpoints
PCB layout started

## Update 8
Layout completed
Board dimension - 100x62mm

## Update 9
Only some issues are fixed, rest will fix on the way. CAN connector is fine in its current place, Silkscreen will be fixed once routing completed, TPS2121 is for experimentation hence not removing it, But the resistors which are needed for it is also marked as DNP now.

## Update 10
Routed almost every connection, now only the ground plane and testpoints are remaining

## Update 11
Routing complete, only need to edit silkscreens, removed TPS2121 i am not keeping it for experimental purposes anymore :)

## Update 12
- PCB finished, silkscreen all cleaned
- Some footprints i modified only the graphics to accomodate for the silkscreen text
- Do check and verify the correctness of the silkscreen texts
