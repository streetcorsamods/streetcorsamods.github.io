---
title: "Mercedes-Benz SS Erdmann & Rossi 1930"
mod: mercedes_benz_ss_er_1930
weight: 4
description: "A one-off: the supercharged Mercedes-Benz SS that left the works as a racer in 1930 and wears a one-off Erdmann & Rossi sport roadster body. 7.1 litre six, 225 PS with the blower in, and you hear it."
version: "1.1"
folder: content/cars/mercedes_benz_ss_er_1930
source: mercedes-benz-ss-erdman-rossi-1930
skins: 4
licence: "CC BY-NC-SA 4.0 (the model's licence, and ours)"
credits:
  - "3D model: \"Mercedes Benz SS Roadster | www.vecarz.com\" by vecarz (Sketchfab), CC BY-NC-SA 4.0, https://sketchfab.com/3d-models/mercedes-benz-ss-roadster-wwwvecarzcom-9ab3f68bd7db462b918faa8ecd5c0d15 - reworked by Street Corsa Mods"
  - "Port, rework, physics, engine sound and blower whine (engine-sim), period gauges and skins: Street Corsa Mods"
  - "Driver (1930s works driver: leather helmet, goggles, white overalls): Street Corsa Mods, built on the Kunos Simulazioni driver_70 body; driver pose and animations: Kunos Simulazioni's Alfa Romeo GTA, re-posed for this car"
  - "Engine sound banks built on Kunos Simulazioni's Assetto Corsa audio SDK"
shots:
  - { img: shot-lemans, caption: "Racing white, head on at Le Mans 1923" }
  - { img: shot-driver, caption: "The works driver: leather helmet, goggles, white overalls" }
  - { img: shot-stands, caption: "Past the stands" }
  - { img: shot-silver, caption: "Pale silver: two headlamps, two spot lamps, two horns and the star" }
  - { img: shot-tail, caption: "The tail and the spare, the outside exhaust pipes along the bonnet" }
  - { img: shot-night, caption: "Lamps lit in the showroom" }
  - { img: shot-black, caption: "Black over white leather, chassis 36348 today" }
  - { img: black-red, caption: "Black, red leather" }
  - { img: black-white, caption: "Black, white leather (chassis 36348 today)" }
  - { img: white-red, caption: "Racing white, red leather" }
  - { img: as-modelled, caption: "Pale silver, cream leather (the 3D model's scheme)" }
shots_note: "In Assetto Corsa, version 1.1. Four skins."
---

Mercedes-Benz SS (W 06), chassis 36348: built in June 1930 as a two-seat works racer, rebodied in 1934 by Erdmann &
Rossi of Berlin-Halensee as a sport roadster for Werner Lüps, and Best of Show at Pebble Beach in 2001. One car, one
body. The M 06 7,065 cc overhead-cam six makes 170 PS; floor the throttle and the Roots blower, turning at three
times engine speed, takes it to 225 PS at 3,300 rpm. Four-speed gearbox (2.75/1.55/1.12/1.00) on a 2.48 axle (2.55
and 2.76 in the setup), beam axle and live axle on semi-elliptic leaves, mechanical rod brakes on finned drums, 6.50-20 tyres on
wire wheels, 3,400 mm wheelbase, about 1,850 kg, 120 litre tank, 190 km/h. Right-hand drive.

The model told us which car it was: the Erdmann & Rossi coachbuilder's plate and a 1930 plate are painted into its
texture atlas. We built the physics from Mercedes-Benz's own figures for the SS 170/225 and gave it period faces on
the dials: the big rev counter in the middle of the engine-turned dash, the speedometer beside it, both working and
lit at night. Its own engine sound, with the blower's whine rising as the boost comes in.

Like all our cars: rear-hinged doors that open, wipers, a full underside with an axle, leaf springs and a propeller
shaft that move with the suspension, rim blur on the wire wheels, Kunos-style damage and dirt (set Damage above 0 %
in the assists), lamps that light the road, four LODs and a driver and crew dressed for each skin. Requires Custom Shaders Patch.

The driver is our own 1930s works driver: leather helmet, goggles pushed up, white overalls, sitting on the seat
with his feet on the pedals; when he changes gear his left hand goes to the tall lever in the middle. He comes in the
zip as content/driver/driver_sc_works.kn5; keep it, or the car has no driver.

Weight, weight distribution, the centre of gravity and the reverse gear are estimates. The track is the model's
1.67 m, wider than the factory's 1.425 m: the body is drawn around it.

The model is vecarz's, CC BY-NC-SA 4.0, and so is our work on it: non-commercial, credit the authors, share alike.

## What's new in 1.1

Requires Custom Shaders Patch 0.3.1 or newer.

- Physics on CSP extended physics: a rigid front beam axle on its leaf springs, frame twist, period tyre grip, lighter force feedback.
- Brakes that stop: much more braking force, enough to lock the wheels, balanced so both axles lock together.
- Finned brake drums that turn with the wheels, backing plates and cam levers, and under the floor the cross-shaft and the four pull rods along the frame.
- A new driver of the car's own time, seated further from the wheel on a reshaped seat; his left hand goes to the gear lever when he shifts; a new default eye position.
- The body split into its real panels, ambient occlusion baked into the paint and leather, cleaner LODs.
- Clear headlamp lenses, dial figures that glow at night, a smoother and quieter blower whine.
