---
title: "Plymouth Satellite Sebring 1971"
mod: plymouth_satellite_sebring_1971
weight: 60
description: "The two-door hardtop with the 383 four-barrel, 300 hp, TorqueFlite and the woodgrain Rallye cluster. Sixteen 1971 colours."
version: "1.6"
folder: content/cars/plymouth_satellite_sebring_1971
source: plymouth-satellite-sebring-1971
credits:
  - "3D model: \"Plymouth GTX\" by Car2022, CC BY 4.0: https://sketchfab.com/3d-models/plymouth-gtx-b21c108f9ab6491db01fb909a9860a3a"
  - "Port, physics, engine sound (engine-sim, 383 B big block), gauges, interior and skins: Street Corsa Mods"
  - "Engine sound banks built on Kunos Simulazioni's Assetto Corsa audio SDK; driver pose and animations from Kunos Simulazioni's Alfa Romeo GTA"
shots:
  - { img: shot-lemans, caption: "Head on at Le Mans 1923" }
  - { img: shot-pair, caption: "Two Satellites at Le Mans 1923" }
  - { img: shot-red, caption: "Low sun through the trees" }
  - { img: shot-low, caption: "The loop bumper and the quad lamps" }
  - { img: shot-front, caption: "The power-bulge hood and the split grille" }
  - { img: shot-door, caption: "Door open: buckets and the woodgrain Rallye cluster" }
  - { img: true-blue-metallic, caption: "True Blue Metallic" }
  - { img: formal-black, caption: "Formal Black" }
  - { img: sno-white, caption: "Sno-White" }
  - { img: slate-gray-metallic, caption: "Slate Gray Metallic" }
  - { img: glacial-blue-metallic, caption: "Glacial Blue Metallic" }
  - { img: evening-blue-metallic, caption: "Evening Blue Metallic" }
  - { img: in-violet-metallic, caption: "In-Violet Metallic" }
  - { img: rallye-red, caption: "Rallye Red" }
  - { img: sherwood-green-metallic, caption: "Sherwood Green Metallic" }
  - { img: sassy-grass-green, caption: "Sassy Grass Green" }
  - { img: bahama-yellow, caption: "Bahama Yellow" }
  - { img: moulin-rouge, caption: "Moulin Rouge" }
  - { img: coral-turquoise-metallic, caption: "Coral Turquoise Metallic" }
  - { img: tahitian-walnut-metallic, caption: "Tahitian Walnut Metallic" }
  - { img: tor-red, caption: "Tor-Red" }
  - { img: lemon-twist, caption: "Lemon Twist" }
---

The 1971 Plymouth Satellite Sebring two-door hardtop, RH23, with the optional 383 cu in V8 four-barrel, the Satellite's
top engine: 300 hp at 4800 rpm and 410 lb-ft at 3400 (SAE gross). The 440 was kept for the GTX and Road Runner.
Three-speed TorqueFlite A727 (2.45/1.45/1.00, without a torque converter), 2.76 axle with 3.23 and 3.55 in the setup,
open differential, torsion bars in front and leaf springs at the rear, 11 in drums, power steering, 14 in wheels, 115
in wheelbase, about 3560 lb. The physics are written from 1971 Satellite figures.

The model was published as a GTX, but it shows a Satellite Sebring, its own scripts and plate included, so that's the
car it is here. Black vinyl roof and buckets, the woodgrain Rallye cluster with working speedometer, fuel and
temperature needles. Sixteen skins: the 1971 Plymouth colours, named as Plymouth named them.

## What's new in 1.6

- Suspension rewritten to the real car: the rear leaf springs locate the axle (the made-up track bar is gone), the
  rear takes its share of the roll, and the springs flex with the axle over kerbs.
- Brakes strong enough to lock the wheels, and the aerodynamics fixed (the body made downforce; it now has the light
  lift of the real car). The car info says 210 km/h, the top speed measured in game.
- Underneath: brake drums and backing plates behind the wheels, and front spindles that steer with them.
- Ambient occlusion baked into the paint: it darkens in the door jambs and under the bumpers and trim.
- Engine sound cleaned up: no hiss under the engine note, no metallic ring from outside, a quieter transmission whine.
- Working odometer, oil and alternator gauges, a dash light, exhaust smoke and a wiper trace in the rain on Custom
  Shaders Patch, which it now requires (0.3.1 or newer).
- The model is split and named by part, and the cabin seen from outside no longer shows broken gauge tunnels.

## What's new in 1.5

- Quad headlamps that work like the real ones on Custom Shaders Patch: low beam on the outer pair, all four on high
  beam, and flashing the high beams lights all four, with the lights off or on low beam. Turn signals (amber parking
  lamps, red tail lamps), a lamp on the rear plate, and the gauges stay lit when you watch the car from outside at
  night. Thanks to voraciousmyth for the report on the headlights.
- The doors open and the wipers work (the real car hides them under the hood's edge, so they park at the base of the
  windscreen).
- The rear axle and differential move with the wheels.
- Kunos-style damage and dirt: scratches and dust on the paint, cracked windows and lamps in hard hits (set Damage
  above 0 % in the assists), six onboard cameras, driver and pit crew matched to each skin.
- Cleaner distant models: no blue patches in the vinyl roof, round tyres and lenses, a solid grille far away, and
  the lamps stay lit on distant cars at night.

## What's new in 1.4

- Windscreens no longer mirror the cabin on Custom Shaders Patch 0.3; firmer dampers (the body no longer wallows or rocks after a bump); H-pattern shifters work (it was set to paddles only).

## What's new in 1.3

- Steering fixed (the front wheels didn't turn on some servers and CSP versions); CSP headlight beams, wheels and tyres split, Plymouth star badge, lighter distant models, CSP tyre type set.

## What's new in 1.2

- Shadows fixed: the car's shadow textures were drawn inverted, so Assetto Corsa put a hard dark slab under the
  car. It now stands on a soft shadow, as Kunos cars do.
