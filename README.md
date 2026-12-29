# DroneForge Legacy

A drone parts builder and planner in one web page.

## What it does

- Pick a frame (3-inch, 5-inch, or 7-inch), a motor set, a battery (3S–6S), and propellers.
- Live results: total price, total weight, estimated flight time, thrust-to-weight ratio, and hover power.
- A warnings panel checks your build: props too big for the frame, battery voltage too high for the motors, weak thrust, heavy build, or very short flight time.
- A parts list table adds up every part, including a fixed line for the flight controller, camera, receiver and wires.

## How to use it

Open `index.html` in any browser and change the four dropdowns. Try the 7-inch props on the 3-inch frame to see a warning. Flight time is an estimate for calm hovering using 80% of the battery. No install, works offline. This is a planning tool — nothing is for sale here.

## Tech

- Plain HTML, CSS and JavaScript in a single `index.html` file.
- Parts data in JavaScript objects; thrust, hover power and flight time computed from weight, battery watt-hours, motor thrust and prop efficiency.
- No external libraries, fonts, images, or network requests.

## Disclosure

AI built this initial version at Nemour's request. No Hackatime time is claimed for it. Nemour will edit, study and learn from the code in VS Code before shipping it as his own project.
