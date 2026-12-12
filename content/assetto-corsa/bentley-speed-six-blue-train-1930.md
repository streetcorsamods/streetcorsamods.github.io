---
title: "Bentley Speed Six \"Blue Train\" 1930"
mod: bentley_speed_six_blue_train_1930
weight: 3
description: "Woolf Barnato's Speed Six with the low Gurney Nutting coupé body: the Blue Train Bentley. 6.6 litre six, 180 bhp, a motor Klaxon and a long British bonnet to point at Calais."
version: "1.1"
folder: content/cars/bentley_speed_six_blue_train_1930
source: bentley-speed-six-blue-train-1930
skins: 6
licence: "CC BY-NC-SA 4.0 (the model's re-upload licence, and ours)"
credits:
  - "3D model: \"Vehicle 'Blue Train' Bentley\" by Anton Sereda (Sketchfab), https://sketchfab.com/3d-models/vehicle-blue-train-bentley-dccbd60ca5954cc09040f0554d9212cc - from the re-upload \"Blue Train Bentley | www.vecarz.com\" by vecarz, CC BY-NC-SA 4.0, https://sketchfab.com/3d-models/blue-train-bentley-wwwvecarzcom-30aa29c6a50d41b19306c4fbd89d8e08 - reworked by Street Corsa Mods"
  - "Port, rework, physics, engine sound (engine-sim), period gauges, mirrors, lights and skins: Street Corsa Mods"
  - "Klaxon horn recording: craigsmith (Freesound 438617), CC0"
  - "Driver \"Hercule\" (flat cap and tweed): Street Corsa Mods, built on the Kunos Simulazioni driver_70 body; driver pose, animations and collider box: Kunos Simulazioni"
  - "Engine sound banks built on Kunos Simulazioni's Assetto Corsa audio SDK"
shots:
  - { img: shot-hercule, caption: "Hercule at the wheel, behind the split screen" }
  - { img: shot-grid, caption: "Royal blue on the grid at Le Mans 1923" }
  - { img: shot-nose, caption: "Head on: the radiator, the pass lamps and the 30 BTB plate" }
  - { img: shot-side, caption: "The long bonnet, the spare and the low fastback" }
  - { img: shot-maroon, caption: "Maroon, and a dark green one behind" }
shots_note: "In Assetto Corsa, version 1.1. Six skins."
---

Bentley Speed Six, chassis HM2855, with the low fastback Sportsman Coupé body by Gurney Nutting and a sideways rear
seat. In March 1930 Woolf Barnato bet he could drive from Cannes to his London club before Le Train Bleu reached
Calais, and won; the coupé became the famous Blue Train Bentley, though its records show it was finished in May 1930
and the race itself was run in his Mulliner saloon. The 6.6 litre overhead-cam six with four valves a cylinder and
twin SUs makes 180 bhp at 3,500 rpm. C-type four-speed gearbox (3.364/1.823/1.357/1.00) with right-hand change on a
3.53 axle, beam axle and live axle on semi-elliptic leaves, 16 in drums with a Dewandre servo, 21 in Rudge-Whitworth
wire wheels, about 2,150 kg. Right-hand drive.

The dials were redrawn from photographs of the dash: black faces, red-tipped needles, seven of them with the clock,
water and petrol, lit at night. Its own engine sound, and a motor Klaxon for the horn. A period English mirror hangs
from the header on a swan neck, two more sit on the screen pillars, and the head, pass and tail lamps all light.

Like all our cars: rear-hinged doors that open, wipers, a beam axle and rear axle that move with the suspension, rim
blur on the wire wheels, Kunos-style damage and dirt (set Damage above 0 % in the assists), four LODs and a driver and
crew dressed for each skin. Requires Custom Shaders Patch.

The driver is Hercule, our own gentleman of 1930: flat cap, tweed jacket, moustache, sitting properly on the
seat with his feet on the pedals and his right hand going out to the gear lever by the door. He comes in the zip
as content/driver/driver_sc_hercule.kn5; keep it, or the car has no driver.

The wheelbase is the 3D model's 3.335 m, shorter than the real car's, and the physics follow it. Weight distribution
and the centre of gravity are estimates.

The model is Anton Sereda's, published by vecarz under CC BY-NC-SA 4.0, and our work on it is CC BY-NC-SA 4.0 too:
non-commercial, credit the authors, share alike.

## What's new in 1.1

Requires Custom Shaders Patch. Thank you for the reviews on 1.0: most of this answers them.

- The side mirrors work (in 1.0 they showed chrome). They ride on the doors' front posts.
- A new driver, Hercule: flat cap, tweed and moustache instead of a racing helmet through the roof, seated properly, feet on the pedals, right hand onto the outboard gear lever.
- Chrome reads as chrome and paint as paint on every skin; 6.00-21 tyres at their real width (1.0's were 28 % too wide); the 16 in four-spoke steering wheel; cabin colours from photographs of the car (grey-blue hide, navy seats, burr walnut); oval "B" pedal pads and the lamp switch; an English interior mirror.
- Cleaner part splits with no saw-tooth chrome edges, fewer draw calls, reworked door shut lines and screen-pillar corners, an even finish on the moulding sweeps at the cowl and smoother paint.
- Ambient occlusion baked into the body, details, cabin and underside textures, at a higher texture density.
- 16 in finned brake drums with backing plates and cam levers behind the wire wheels; channel-section frame rails, the separate gearbox, the brake cross-shaft, the Dewandre servo and the pull rods under the floor.
- Physics on CSP extended physics: a rigid front beam axle on its leaf springs, rear spring base and axle location from the model, frame twist, roll stiffness biased to the front for a calmer turn-in, softer tyre falloff, brakes 62 % front, period drag (about 150 km/h flat out), lighter force feedback.
- Sound: the gearbox whine and the high hiss are gone, the loop seams smoothed.
- CSP extras: odometer, live petrol, water, oil and amp dials and the clock, refracting headlamps, wiper traces, exhaust smoke.
