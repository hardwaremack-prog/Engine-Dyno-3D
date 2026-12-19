# Engine Dyno 3D

**Made by Adam David Phillips.**

An engine dynamometer test cell in your web browser. A see-through 3D engine you can start, rev, shift and load against a 2,500 lb inertia drum, with real dyno gauges, glowing exhaust, tailpipe flames, and a cold-to-hot test cell. Push it too hard and it blows up.

## ▶️ Play it

**[Play Engine Dyno 3D](https://hardwaremack-prog.github.io/Engine-Dyno-3D/)**

Works on desktop and phone. No install needed. Turn your sound on. Tap **Full screen** (or press **F**) for the big view. Full screen keeps every control, gauge, engine choice, readout and the key guide in a side panel (bottom panel on phones), and **H** hides it.

## Screenshots

**Three-rotor Wankel: true housing shape, orbiting rotors and all four phases**

![Wankel rotary](screenshots/23-wankel.png)

**Chevy 454 big block: big cam, pushrods and rockers**

![Chevy 454 big block](screenshots/22-chevy-454.png)

**Dyno chart: three pulls on the V8 (stock, supercharged, 2-barrel carb)**

![Dyno chart](screenshots/21-dyno-chart.png)

| Whole engine on the dyno | Turbo close-up |
|---|---|
| ![Whole engine](screenshots/01-whole-engine.png) | ![Turbo](screenshots/02-turbo-closeup.png) |

| Tailpipe flames (raw fuel dump) | 2,500 lb inertia drum |
|---|---|
| ![Flames](screenshots/03-tailpipe-flames.png) | ![Inertia drum](screenshots/04-inertia-wheel.png) |

| Crank and piston oilers | CVT transmission |
|---|---|
| ![Oilers](screenshots/06-oilers.png) | ![CVT](screenshots/07-cvt.png) |

| V16 diesel in a −60°F cell | Full screen on a phone |
|---|---|
| ![V16 diesel](screenshots/08-v16-diesel.png) | ![Full screen on a phone](screenshots/11-full-screen-phone.png) |

| F1 V6 turbo hybrid with ERS | 10-speed automatic |
|---|---|
| ![F1 V6 hybrid](screenshots/12-f1-v6-hybrid.png) | ![10-speed automatic](screenshots/13-10-speed-automatic.png) |

| Hydraulic pump dyno load | Ford flathead V8 |
|---|---|
| ![Hydraulic pump](screenshots/14-hydraulic-pump.png) | ![Ford flathead](screenshots/15-ford-flathead.png) |

| Flathead side valves (looking down through the heads) | GM 6.2 L diesel |
|---|---|
| ![Flathead side valves](screenshots/16-flathead-side-valves.png) | ![GM 6.2 diesel](screenshots/17-gm-6-2-diesel.png) |

| Briggs & Stratton 25 hp V-twin |
|---|
| ![Briggs V-twin](screenshots/20-briggs-v-twin.png) |

| Roots supercharger | 4-barrel carb |
|---|---|
| ![Supercharger](screenshots/18-supercharger.png) | ![4-barrel carb](screenshots/19-four-barrel-carb.png) |

**Full screen with every control and key**

![Full screen with controls](screenshots/10-full-screen-controls.png)

**Test cell instruments**

![Gauges](screenshots/05-gauges.png)

## Engines

| Engine | Size | Power | Redline |
|---|---|---|---|
| Inline-6 twin turbo | 3.0 L | 640 hp | 7,200 rpm |
| Flat-plane V8 | 5.5 L | 670 hp | 8,600 rpm |
| Three-rotor Wankel (turbo) | 2.0 L | 420 hp | 9,000 rpm |
| Turbo boxer-four | 2.5 L | 330 hp | 6,700 rpm |
| V12 | 6.5 L | 725 hp | 9,000 rpm |
| V16 twin-turbo diesel (glow plugs) | 65 L | 3,000 hp | 2,100 rpm |
| F1 V6 turbo hybrid (ERS) | 1.6 L | 840 hp + 160 hp electric | 15,000 rpm |
| Ford flathead V8 (1949, side valves) | 239 cu in (3.9 L) | 100 hp | 3,800 rpm |
| GM 6.2 L diesel V8 (1984, glow plugs) | 6.2 L | 130 hp, 240 lb-ft | 3,600 rpm |
| Chevy 454 big block (big cam, 4-barrel) | 454 cu in (7.4 L) | 525 hp | 6,600 rpm |
| Briggs & Stratton V-twin (air-cooled) | 724 cc | 25 hp, 43 lb-ft | governed 3,600 rpm |

## What it does

- **Dyno chart:** press **Dyno pull** on the 3D view or in the chart section (or **X**); **Chart ↓** jumps down to it with the engine running in gear against the drum. It goes to full throttle, sweeps to redline, and draws **power** and **torque** against rpm live, then saves the run with its peak numbers. Saved runs stay on the chart, each in its own color, so you can compare setups like stock vs. supercharged vs. carbs, or a hot cell vs. a cold one. Touch or hover the chart to read every run at any rpm. Tap a run to hide or show it, × to delete, and there's a table view. Runs are remembered in your browser. For the governed Briggs, close the pump load valve during the pull to sweep the speed down.

- **Ignition key:** turn the key to ON (the OIL and BATT lights come on, and on the diesel the glow plugs heat with a WAIT light), then hold it on START to crank. It springs back to ON when you let go. Tap OFF to shut down. **Auto start** (E) is still there.
- **Throttle lever:** a dyno-cell throttle lever that stays where you set it, from IDLE to FULL. Drag it in any direction (up or right for more, down or left for less), tap to jump to a spot, or use ↑/↓. **Idle** (L) snaps it back.
- **Full 3D cutaway:** pistons, rods, crank, cams, valves, spark or glow plugs, flywheel, starter and gearbox
- **Realistic turbos:** snail-shell turbine and compressor housings, spinning compressor and turbine wheels, center housing with oil lines, wastegate actuator and pod filter. The turbine housing glows red-hot under load.
- **Glowing exhaust:** headers, downpipes and tailpipes heat up from dull red to orange, with hot exhaust gas flowing through them
- **Tailpipe flames:** pops and flames on the rev limiter, on lift-off at high rpm, on misfires, and when there's raw fuel in the intake. Black smoke when it runs rich.
- **F1 V6 turbo hybrid:** 1.6 L, 15,000 rpm, 4,000 rpm idle and about 1,000 hp combined. The green MGU-K motor adds about 160 hp of electric boost above 85% throttle and recharges the ERS battery when you lift off. The battery on the floor shows its charge, and there's an ERS battery gauge.
- **Ford flathead V8:** the classic 1949 239 cu in side-valve V8. Its valves sit in the block beside each cylinder and open *upward*, pushed by lifters on a single camshaft in the middle of the V. It has flat heads with the spark plugs on top, a 2-barrel carb with an oil-bath air cleaner, a distributor and a generator, and the exhaust exits out the side of the block. It idles at 450 rpm with the classic burble, makes 100 hp, and runs hot like the real ones (watch the coolant gauge on a long pull).
- **Each engine's real kind of valvetrain, moving in time with the pistons and spark:** double overhead cams with 4 valves per cylinder on the inline-6, flat-plane V8, boxer and V12 (finger followers or buckets, chain or belt drive), gear-driven cams with compressed-air valve springs on the F1 V6, pushrods and rockers on the V16 (with valve bridges), GM diesel, Briggs and 454, side valves on the flathead, and no valves at all on the Wankel.
- **Real gear ratios:** every engine drives through a gearbox and axle that fit it, so road speed in each gear is realistic. The gears you see are sized to the true ratios.

  | Engine | Gearbox | Ratios | Axle |
  |---|---|---|---|
  | Inline-6 | 6-speed manual (BMW M3) | 4.11, 2.32, 1.54, 1.18, 1.00, 0.85 | 3.46 |
  | Flat-plane V8 | 8-speed dual-clutch (Corvette Z06) | 2.91, 1.76, 1.22, 0.88, 0.65, 0.51, 0.40, 0.33 | 5.56 |
  | Wankel | 5-speed manual (Mazda RX-7) | 3.48, 2.02, 1.39, 1.00, 0.72 | 4.10 |
  | Boxer | 6-speed manual (Subaru WRX STI) | 3.64, 2.24, 1.59, 1.14, 0.97, 0.76 | 3.90 |
  | V12 | 7-speed automated manual (Lamborghini Aventador) | 3.91, 2.44, 1.81, 1.46, 1.19, 0.97, 0.84 | 3.55 (2.87 rear axle x 1.237 drop gear) |
  | Flathead | 3-speed manual (1949 Ford) | 2.82, 1.60, 1.00 | 3.73 |
  | GM diesel | 4-speed SM465 | 6.55, 3.58, 1.70, 1.00 | 3.73 |
  | Chevy 454 | 4-speed Muncie M22 | 2.20, 1.64, 1.28, 1.00 | 4.10 |

  The F1, V16 (haul truck) and Briggs (garden tractor) boxes are typical values, not one exact machine.
- **True Wankel:** the figure-8 housing, orbiting rotors, eccentric shaft, 34- and 51-tooth gears, apex seals, twin plugs and ports are drawn to Mazda's proportions. Each face is colored as it goes through intake (blue), compression (purple), combustion (yellow to orange) and exhaust (brown). A rotor turns once for every three turns of the shaft. At idle it goes *brap-brap*. **Valve close-up** shows it end-on; try 1/100 speed.
- **Chevy 454 big block:** a hot-rodded 7.4 L V8 with a big cam. One camshaft in the block works lifters, pushrods and rocker arms you can watch move, under orange valve covers. It fires in the real 1-8-4-3-6-5-7-2 order and has a 4-barrel carb whose rear barrels open above 60% throttle. The cam makes it chop and shake at idle, then smooth out as it revs.
- **GM 6.2 L diesel V8:** the naturally aspirated 1980s Chevy/GMC pickup and Humvee diesel. It has glow plugs (hold the key at ON until WAIT goes out when it's cold), a mechanical injection pump at the front of the V with steel lines running to each injector, and hard diesel knock on every firing that rings through the iron block and gets louder when cold. It blows black smoke at full throttle and white smoke when cold. It makes 130 hp and 240 lb-ft, with a governor at 3,600 rpm.
- **Induction choices** (any gas engine): **Stock**, **1-barrel carb** (smooth but chokes the engine at high rpm, about half the top-end power), **2-barrel carb** (good all-round), **4-barrel carb** (the rear secondaries open above 60% throttle for a little extra top end), or a belt-driven **Roots supercharger** (up to 9 psi with that classic whine; on the V8 it goes from about 670 to about 1,000 hp). The carbs have butterflies that move with the throttle under a see-through chrome air cleaner, and the blower shows its spinning rotors and drive belt. Diesels can run Stock or the supercharger. Press **C** to cycle.
- **Briggs & Stratton 25 hp V-twin:** an air-cooled 724 cc V-twin like the ones on riding mowers. It has finned cylinders, a flywheel cooling fan under a yellow shroud, a canister air filter, and the uneven *potato-potato* V-twin firing (270°/450°). The throttle lever works like the real speed control: it sets the governed speed, from 1,750 rpm idle to 3,600 rpm, and the governor opens the throttle to hold that speed as you add load. Being air-cooled, it shows **cylinder head temperature** (red line 420°F) instead of coolant temperature.
- **Optional nitrous kit:** engines come without nitrous. Pick **Nitrous kit** (or press **I**) to fit the bottle, then hold the NOS button (or **N**) above 60% throttle for a nitrous shot. There's a blue bottle with a feed line and a fogging nozzle on the intake. Bottle pressure follows the cell temperature (weak when cold, strong when hot). It adds big power but doubles engine strain, so hold it too long and it melts a piston. Refill with **R**.
- **Raw fuel dump:** hold the button (or **G**) to spray raw fuel into the intake. A little makes it flare, a lot floods it and fouls the plugs. On the diesel it can cause a **runaway** that over-revs and destroys the engine.
- **2,500 lb inertia drum:** connected through the transmission. The clutch slips and then locks up. Drum speed (mph) and drum power are measured like a real inertia dyno.
- **Dyno load:** choose the **2,500 lb inertia drum** or a **hydraulic pump absorber**. The pump has a load valve with a handwheel, a pressure hose, an oil cooler with a spinning fan and a reservoir, with flow you can see moving through the hoses. Close the valve to raise pressure and load the engine. Gauges show hydraulic pressure, flow (gpm), oil temperature and absorbed power.
- **Transmissions:** 10-speed automatic (torque converter, four planetary gearsets with clutch packs that light up per gear, and lock-up in 3rd and up; it upshifts and kicks down on its own), each engine's own manual gearbox (shifter or paddles, or **S** / **Shift+S**) or a **CVT** with moving pulleys and belt. It goes straight into Drive, slips at launch like a torque converter so the engine jumps to peak-power rpm, then sweeps the ratio from 3.2:1 down to 0.45:1 as the drum speeds up
- **Test cell temperature from −60°F to 130°F:** cold means thick oil, slow cranking, high oil pressure and denser air (more power). Hot means less power and overheating at full load.
- **V16 diesel with glow plugs:** in a cold cell it won't fire until you heat the glow plugs (**P**). It blows white smoke while cold and black smoke when the turbos lag.
- **Lubrication you can see:** oil pump and pickup, main oil gallery, main bearing feeds, and piston-cooling oil jets spraying under each piston. They follow the live oil pressure.
- **Dyno instruments:** engine speed, torque, power, boost, air-fuel ratio, exhaust temperature, oil pressure, oil temperature, coolant temperature, intake air temperature, fuel flow, drum speed, drum power, ERS battery, NOS bottle pressure and test-cell temperature, plus the SAE J1349 correction factor
- **Ways to break it:** too long at full throttle, running out of oil, overheating, over-revving or a diesel runaway. There's a rebuild button.
- **Realistic engine sound, made live:** every cylinder fires its own exhaust pulse at its real crank angle, through its own header and a muffler that smears it instead of ringing like a tube. You also hear the engine itself: combustion thumping through the block, each valve closing, chain or gear whine and intake roar. On top are the V12 howl, boxer rumble, rotary brap, 454 chop and diesel knock, plus starter, turbo, blow-off, supercharger, limiter, pops and nitrous. Put the **microphone** at the tailpipe, by the engine, or between (**A**), and set the volume.
- Slow motion (1/10 and 1/100 speed) and camera presets

## Controls

Drag to orbit, pinch or scroll to zoom. Everything also has an on-screen button.

| Key | What it does |
|---|---|
| K | Hold the ignition key to START (crank) |
| E | Auto start / stop engine (rebuild after a blow-up) |
| ↑ / ↓ | Throttle lever up / down |
| L | Throttle lever to idle |
| Space | Hold to rev |
| S / Shift+S | Shift up / down (CVT or automatic: Drive / Neutral) |
| 1–8, 0 | Pick a gear, or neutral |
| T | Switch manual / CVT / 10-speed automatic |
| D | Drive (CVT or automatic) |
| B | Switch the dyno load: inertia drum or hydraulic pump |
| C | Cycle induction: stock / 1-, 2-, 4-barrel carb / supercharger |
| X | Start / stop a dyno pull |
| − / = | Hydraulic pump load valve −/+ 10% |
| A | Microphone: both / engine / tailpipe |
| I | Fit / remove the nitrous kit |
| N | Hold for NOS (needs the kit) |
| R | Refill the NOS bottle |
| G | Hold to dump raw fuel into the intake |
| P | Glow plugs (diesel) |
| [ / ] | Test cell temperature −/+ 10°F |
| O | Oil: fill / drain |
| V | Next camera view |
| M | Slow motion (real time, 1/10, 1/100) |
| F | Full screen |
| H | Hide / show the controls panel in full screen |
| Esc | Exit full screen |

## Run it yourself

It's one file: open `index.html` in any modern browser. It loads three.js from a CDN, so it needs internet the first time.

## Credits

Created by **Adam David Phillips**.
