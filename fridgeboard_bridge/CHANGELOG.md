# Changelog

## 0.6.1

- Links back up to FridgeBoard by itself after FridgeBoard has been down or the connection has gone quiet. Before, some outages left it waiting until it was restarted.
- The same for its link to Home Assistant.
- New icon, to match FridgeBoard's.

## 0.6.0

- Washer, dryer and dishwasher on a smart plug: this app watches the plug's power and tells FridgeBoard when the machine starts and when it's done. The power readings stay in your home.

## 0.5.0

- People and trackers (`person`, `device_tracker`) can be ticked for the shared screen. Their tile shows Home, Away or the zone they're in. Only the zone goes to FridgeBoard, never a map position, and only when it changes.

## 0.4.0

- Fans with speeds can have their speed set from the shared screen: swipe across a fan's tile, like dimming a light. It moves between the fan's own speeds.
- A fan's speed goes to FridgeBoard so its tile shows it.
- Every tile can have its own colour now, scenes and sensors too (their icon's corner).

## 0.3.0

- Lights can be dimmed from the shared screen (swipe across a light's tile), and turned on or off rather than just toggled.
- A light's brightness, and its colour when it's showing one, go to FridgeBoard so its tile shows them.

## 0.2.0

- Lights, switches, fans, scenes, scripts and sensors can be ticked, for the shared screen's new Smart home card. A tap on the card turns a light on or off, or runs a scene.
- A sensor's reading is sent to FridgeBoard at most once a minute.
- Your automations can now give a medicine, tick a job or a routine step, add to any list and put a message on the shared screens (see the Documentation tab).

## 0.1.0

- First version: sensors and buttons start walks, feed pets and tick chores; `fridgeboard_event` for your automations.
