The physical hardware design of the Lamoka1:


The Lamoka1 is a charger (takes a wide range of input sources, specifically solar, but any source with the required voltage is good) and a inverter (takes the battery power and turns it into AC, that AC can be turned into 120 Vrms for use with North American products. Or many many waveforms and systems, configurable by programming the RP2354A to do things with the H bridge) 

The inversion part of the unit is relatively simple, the unit takes anywhere from 5-40v (max input current is 30a) then steps that up to 48v, that 48v gets put into a frequency generator which goes to a transformer and up to high voltage, this pulsed output then gets smoothed out to 180v DC, this DC then goes into an H bridge, articulated by a RP2354A. The output of the H bridge goes into the wave reform section which can ingadge the LC filter for making near perfect sine waves, (I didnt want the H bridge to be soley responsible for generating a pure sine wave as the switching frequency would be too high to make accurate sine waves).

There will have to be many sensors on this unit for, Temperature, Voltage feedback (waveforms, Vrms calculation) 

The inverter section will be locked into a constant current situation. No more than 30 amps shall pass through any component. The output power of the inverter will be directly controlled by the input voltage to the boost converter. A maximum of 30a will be allowed through any power section, If the input to the boost converter is say 7v, the inverter, if a high draw device is plugged in, will demand that power, in our example lets model a 7v input with a power demand on the inverter of 500w (we will assume this item to be a resistive load for simpliciy, the resistor is valued at 28.8ohms) the inverter will simply demand the boost converter for 500w (we arent thinking about inefficiency here, in a real situation there would be more than 500w) now the boost converter needs 500w, but the input for it is only 7v, that means you need to go from 7v to 48v (48v is the output of the boost converter) and you need to also supply 500w, well if we divide 500w by our input of 7v we get a current demand from our source supply of roughly 71.4a, that is a signifigant amount of power, that means that our inductors will have to handle 71.4a, if we divided the load into the two interleaved which is how this unit is setup, each inductor has to increase the voltage from 7v to 48v and do that at around 30a each, first off, the inductors picked are not made for that kind of power, but neither is anything else in the boost converter. Thus we need a constant current, this means that no more than 30a can ever enter the through the door of the boost converter, keeping all of the beautiful components safe. Instead of measuring current at the source (front of boost converter) we might as well just restrict the output of the inverter according to the input voltage as we know that the inverters output is what would be demanding the power anyway, and we need a crap ton of sensing and data around that inverter anyways for smart features, near perfect sine waves, power factor correcting, etc. 

How does the Lamoka1 protect an absolute disaster with constant cuurent? Well, it depends entirely weather or not you are using the dumb resistive mode, or normal operation mode, if you are in dumb mode, the unit will automatically adjust the Vrms output of the inverter down, as per ohms law, the lower voltage at a constant resistance, the amperage will drop, this saves our device as it keeps an output going while making sure everything else is running well. If you are in normal mode the unit will simply stop outputting anything from the inverter, this is acheived by just stopping the switching on the H bridge then no current will flow through and out. There will be some lighting features that signal things like this.

The LM5122 (the controller IC for the boost converter) has a MODE pin, to put it simply, we can choose wether or not the boost converter is working in Forced PWM mode (normal mode) or Didoe emulaiton mode (sleep mode). The normal mode makes the boost converter work hard to generate a 250khz signal for the two inductors, this means that in normal mode if no load is being drawn the boost converter is just charging and discharging all the MOSFETs gates, and other dumb things that dont need to happen if there isnt even a load. The sleep mode makes the boost converter only work when it needs to, we have a big capacitor bank on the end of the boost converter, the IC takes this to our advantage, in sleep mode the unit is only looking to keep around 48v, as soon as the FB and COMP pin of the LM5122 sense there is a voltage droop from 48v the unit gets turned back on, if it is figured that 48v is there then the MOSFETs just dont get any signal so the inductor is isolated.  Overall sleep mode is very helpful for very low outputs from the inverter, or just when the unit is idling (i want it setup so that when a certain amount of time goes by with little to no power draw the unit will enter sleep mode then just snap back on when needed, that a firmware thing though).

The boost converter is utilizing two absolute tanks of inductors, specifically the We switched to the Würth Elektronik 7443641000B, we are using this unit because it has a extremely low DCR. 

The Lamoka1 design is attempting to make the MVP product for a craft fair. Certain parts of the project are being dumbed just to fit price and time constraints, new models and designs will be made to fix these issues later. We are just trying to get as many people interested as soon as possible, so we need a cheap and low time consuming product.

The Lamoka1 will have a USB-C connection soley for data and the MCU, you will be able to program the MCU. This port  connection will also connect to a memory device that stores all of the source code for the whole device, this complies with the licensing used, so anyone can distribute the unit so long as they state that all of the source code can be accessed via the usb connection. 

For the restart pin (RES) on the LM5122 i selected a capacitor with a value of 0.47uF. I selected such a short restart time because the MCU will be doing all of the controlling for current anyways so we would prefer a smart prorgramable control rather than a dumb locked in value.

I moved everything to sheets instead of having clunky folders, this way it is much more neat. I removed all of the symbols, footprints, and 3D models, as i was concerned i was breaking the companies no distributing policies for components, since this project is on github.


I put in a system for nets in the boost converter instead of very messy lines going all over. The schem for the boost converter looks much cleaner and this will help us get better feedback. 

## Prototypes

The Lamoka1 uses a dedicated boost converter circuit, the Lamoka1 inverter uses this boost circuit as a intermediate voltage, this allows the unit to take in a wide voltage range and convert it to a nice safe stable voltage for the inverter to work with. For testing purposes we have designed a specific boost converter prototype board, which allows us to test things and establsih some grasp on how to navigate things with PCBs. You will be able to download the source code for just the independant boost converter or the boost converter will come in with the inverter of the Lamoka1.

## Modes for the unit 

The Lamoka1 will have many modes, there will be combo modes, which are for general controll of the unit, included in the combo modes are Normal mode (where everything operates at the cleanest smoothest most optimized situation) there is Toast mode, which just runs the whole unit with many inefficiencies to make normally unwanted heat, please note that the MCU will prevent fatal issues for the Lamoka1 in Toast mode. There is Cool mode, which simply just blows the cooling fan at max speed. Then, there is main section specific modes (main sections being Inverter and charger) please note that if a section specific mode on any Combo mode cannot be on. For inverter specific modes there is sleep mode (which puts the LM5122 into a diode emmulation mode, the inverter cannot output any power in sleep mode and only the MCU will be powered, and the lights.) There will be Dumb mode, which dumbs down the waveform to reduce switching losses, this mode is ONLY for purely resistive loads, such as heaters, or incandesent light bulbs. There is Normal mode which just runs everything norammly. Then there is Config mode, which is activated when the user codes in their own program and functioning. All of the mode mentioned are included in the stock unit. I havent gotten to the charger stuff yet there will be modes there as well. 



## future model plans
 
 The lamoka1 is just trying to make a cheap MVP product for a craft fair, the Lamoka project strives to make the best in class systems. For future models, we need the USB-C port to work for fast data transfer, and high power delivery (Im not sure at what voltage the USB-C will be yet). I plan to have that feature in the next Lamoka model. In much futher along models, i hope to put in a AI chip to the model so it can handle complex tasks to optimize everything, a self aware agent to control the system only, some cool LED interface. i prefer to refrain from wireless connecting just for security, it doesnt seem to clear to me why these systems would need wireless, they should just work well themselves, an AI chip would help this "work by itself ideal". On the next model there should be a bracket plate, you screw the plate into the surface, then you put the Lamoka unit on 45 degree tilit, turn the unit right side up, and its locked in, maybe we put some magnents in so its attracted to being upright and tight, but you can easily take it off by twisting it.

## What will the unit look like?

The Lamoka1 will have ten RGB LEDs (Neo-pixels) and one push button. The lights can display all sorts of data, including but certainly not limited to, power usage and power input (inverter out and charger in) battery capacity, temperature, anything that people want. The unit is open for whatever anyone wants it to do and behave.


## Charging section 

At the point of the charging section, we have already ordered the Lamoka1-DEV-Brain so we have learned a few more tricks. We are refering to the first iteration of the charging section of 7-24-2026. The Texas Instruments BQ25756 IC chip is used, and we connected its control up via I2C to the Lamoka1s MCU the RP2354A. 

The charging section needed to have the same freedoms and avalibility of the inverter section, so we figured a I2C interface represented this pretty well. 

## Boost section - PCB layout prep (2026-08-02)

Changes made to get the schematics ready for PCB layout:

**Gate resistors (Boost.kicad_sch)**
- R43-R46, 4.7R 0603 (RC0603FR-074R7L), inserted in series between the LM5122 gate-drive pins (LO/HO of U2/U3) and each MOSFET gate (Q1-Q4). The four gate labels were renamed LOM->GLOM1, HOM->GHOM1, LOS->GLOS1, HOS->GHOS1 so the resistors slot into the existing gate nets.

**RC snubbers (Boost.kicad_sch)**
- R47/R48, 10R 0805 (RC0805FR-0710RL) + C41/C42, 220p 100V C0G 0603 (GRM1885C2A221JA01D), placed switch-node to ground (SWM/SWS to GNDPWR). Chosen for ~63mW dissipation at 250kHz/48V; 1nF was rejected (~288mW).

**HF decoupling caps (Boost.kicad_sch)**
- C37-C40, 100n 0603 (CL10B104KB8NNNC), across the input rail (VIN/CSPM) to power ground (GNDPWR), placed near the switching FETs. VIN/PGNDM/PGNDS label names tie into the existing input-rail and power-ground nets.

**Symbol libraries**
- R7 was replaced with Q5 (BSS138 MOSFET) for MCU-controlled MODE pin switching. Added new lib `2026-07-06_18-33-39` (BSS138). Registered in sym-lib-table and embedded in Boost.kicad_sch.

**Footprints (ChargingSection.kicad_sch)**
- C15 = Components:PCAP_10x10-ELECT_NCA
- C20/C21 = Components:PCAP_8x10-ELECT_NCH
- J2 = Connector_JST:JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical

**BOM (Lamoka1.csv)**
- Appended rows for R43-R46, R47/R48, C37-C40, C41/C42.

**Grid convention**
- The schematics are drawn on a strict 1.27mm grid. All new components/wires/labels are on this grid (0 off-grid ERC warnings).

**R7 - MODE pin pull-up (confirmed 47k)**
- R7 (47k) is the pull-up from the LM5122 MODE pin (U2/U3 pin 13) to VCCM. Q5 (BSS138) pulls MODE low on MCU command, switching the converter between forced-PWM and diode-emulation (sleep) mode.
- Fixed the part number: the symbol/datasheet string previously said the 47R part (RC0603FR-0747RL); corrected to 47k (RC0603FR-0747KL) in the schematic symbol, symbol library, and BOM.

**ERC status**
- 214 violations vs 188 baseline. The only new items are expected consequences of the additions:
  - +4 pin_not_driven errors = the four FET gates now driven through the series gate resistors (known ERC limitation; the gates ARE driven through R43-R46).
  - +22 pin_to_pin warnings = same class as the 73 pre-existing warnings on the other passives.
- No new error types; netlist connectivity verified correct for all new parts.