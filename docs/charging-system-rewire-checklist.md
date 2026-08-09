# Charging System Configuration and Legacy Rewire Checklist

## Overview

This document was originally written to diagnose a no-charge condition in the former Ford external-voltage-regulator system. Between 2026-05-31 and 2026-08-07, that arrangement was replaced with a one-wire alternator system.

## Current configuration

- Tuff Stuff `7068` 100-amp, 12-volt one-wire Ford alternator installed with a single V-belt pulley ([product reference](https://www.amazon.com/dp/B008NF7QLA))
- 3-foot 6 AWG pure-copper alternator cables with 5/16-inch lugs installed; exact routing still needs to be recorded ([product reference](https://www.amazon.com/dp/B0D4497KSC))
- 8 AWG copper-clad-aluminum wire used for the splice feeding the internal fuse box; installed length, termination method, and circuit protection still need to be recorded ([product reference](https://www.amazon.com/dp/B0FHCYL1M6))
- 125-amp circuit breaker installed in the alternator output circuit
- unused original external-regulator wiring dead-ended and removed from charging control
- charging output confirmed at more than 14 volts at idle
- original in-dash charging gauge no longer provides a useful reading with the current wiring arrangement
- compatible voltage gauge planned

Before further electrical changes:

- verify that the 100-amp alternator output, installed 6 AWG cable ampacity, routing, termination temperature ratings, and 125-amp breaker rating are compatible
- verify that the 8 AWG CCA internal fuse-box feed is protected for the wire's actual ampacity and installed conditions
- record engine-off and running battery voltage with the same meter
- identify whether the original dash charging instrument is an ammeter or voltmeter circuit
- document and inspect every unused original wire to ensure it is individually insulated, secured, and protected from shorts

## Previous externally regulated configuration

The parts identified in the former charging system were:

- **Alternator:** Prestolite `SRP-2182 NEG-GR`
- **Starter solenoid / relay:** `C7AF-11450-A1`
- **Voltage regulator:** Motorcraft `D4TF-10316-AA NEG`

The historical symptom was:

- Car starts and runs normally
- Battery does **not** charge while running
- Car can be jump-started and continues to run

That symptom commonly points to one or more of the following:

- incorrect alternator/regulator wiring
- bad regulator ground
- open main charging lead
- field and stator wires swapped or disconnected

---

## Legacy externally regulated wiring reference

The remainder of this document describes the removed or bypassed external-regulator arrangement. It is retained for historical context and should not be used as the wiring plan for the current one-wire alternator.

---

## What Each Part Is

### Alternator
The alternator is most likely a **Ford-style externally regulated alternator** with these connections:

- **BAT** — main output stud
- **FLD** — field terminal
- **STA** — stator terminal
- **Case ground** — through housing to engine, sometimes with a dedicated ground wire

### Starter Solenoid / Relay
The `C7AF-11450-A1` unit is the typical **Ford fender-mounted starter relay**. It does two jobs:

- switches battery power to the starter during cranking
- serves as a major battery-positive junction point

### Voltage Regulator
The `D4TF-10316-AA NEG` regulator is a **negative-ground external voltage regulator** using these four terminals:

- **A** — battery sense / battery feed
- **I** — ignition / indicator lamp circuit
- **S** — stator input
- **F** — field output

---

## Correct Charging System Wiring

### Alternator connections

#### 1. BAT terminal
The heavy output wire on the alternator BAT stud should go to:

- the **battery-side large post** of the starter solenoid

That same large solenoid post should also connect to:

- battery positive cable
- main vehicle power feed
- regulator **A** sense wire

#### 2. FLD terminal
The alternator **FLD** terminal should go to:

- regulator **F** terminal

#### 3. STA terminal
The alternator **STA** terminal should go to:

- regulator **S** terminal

#### 4. Ground
The alternator housing must be well grounded to the engine. Also make sure:

- battery negative is grounded to engine/block
- engine has a good ground strap to body
- regulator case is grounded to body metal through its mounting

---

## Regulator terminal map

- **A** → battery voltage at all times
- **I** → switched ignition / ALT warning lamp circuit
- **S** → alternator STA terminal
- **F** → alternator FLD terminal

---

## Simple Wiring Diagram

```text
BATTERY (+)
   |
   | heavy cable
   v
[Starter Solenoid - battery side large post] <---- heavy charge wire ---- [Alternator BAT]
                |
                +---- feed to vehicle electrical system
                |
                +---- regulator "A" sense wire

[Regulator F] -------------------------------------- [Alternator FLD]
[Regulator S] -------------------------------------- [Alternator STA]
[Regulator I] ---- ignition / ALT light circuit
[Regulator case] ---- solid ground to body

[Alternator case] ---- ground to engine
[Engine] ---- ground strap to body
[Battery (-)] ---- ground to engine/block
```

---

## Terminal-by-Terminal Rewire Checklist

Use this checklist instead of trusting the existing splices.

### Step 1: Disconnect battery
- Remove battery negative cable before changing wiring.

### Step 2: Identify alternator terminals
Identify each alternator connection physically:

- **BAT** = large insulated output stud
- **FLD** = small terminal for regulator field control
- **STA** = small terminal for stator signal
- **Ground** = alternator case and/or dedicated ground wire

If terminals are not marked clearly, trace them before reconnecting.

### Step 3: Wire alternator BAT correctly
Run or verify a **heavy-gauge wire** from:

- alternator **BAT** stud
- to the **battery-side large terminal** on the starter solenoid

This wire must be in good condition with clean ring terminals.

### Step 4: Wire field circuit
Connect:

- alternator **FLD**
- to regulator **F**

### Step 5: Wire stator circuit
Connect:

- alternator **STA**
- to regulator **S**

### Step 6: Wire regulator A terminal
Connect regulator **A** to a point with **battery voltage at all times**, typically:

- the same battery-side large post on the starter solenoid
- or the main charging output circuit tied to that post

### Step 7: Wire regulator I terminal
Connect regulator **I** to the switched ignition / charge indicator circuit.

This terminal should:

- have voltage with **key ON**
- lose voltage with **key OFF**

### Step 8: Verify grounds
Confirm all grounding points are clean and tight:

- battery negative to engine/block
- engine to chassis/body ground strap
- alternator case to engine
- regulator mounting screws to bare metal body surface

A poor regulator ground can prevent charging even if every wire is otherwise correct.

---

## How to Identify Mystery Wires With a Multimeter

### Find the main charge wire
With battery disconnected, check continuity between:

- alternator **BAT** stud wire
- battery-side large starter solenoid post

This should read near **0 ohms**.

### Find the field wire
Check continuity between:

- alternator **FLD** wire
- regulator **F**

### Find the stator wire
Check continuity between:

- alternator **STA** wire
- regulator **S**

### Find regulator A
With battery connected and key off, regulator **A** should show:

- full battery voltage

### Find regulator I
With key on and engine off, regulator **I** should show:

- switched voltage

---

## Common Wiring Mistakes to Watch For

These are common causes of a no-charge condition:

- regulator **S** and **F** wires swapped
- regulator **A** not connected to battery voltage
- regulator mounted on paint or rust with poor ground
- alternator BAT wire broken, undersized, or disconnected
- random accessory wires spliced into charging wires
- stator wire incorrectly connected to starter-solenoid **S** terminal
- field wire tied directly to battery power

---

## Expected Voltage Checks

### Engine off
Battery voltage should usually be around:

- **12.4 to 12.7 volts**

### Engine running around 1500 RPM
Battery voltage should rise to approximately:

- **13.8 to 14.6 volts**

If voltage stays around battery voltage only, the system is still not charging.

---

## Recommended Repair Approach

Because the wiring has been altered and spliced, the cleanest path forward is usually:

1. identify each terminal by function, not by wire color
2. remove or isolate suspicious splices
3. rebuild the charging sub-harness if necessary
4. verify regulator grounding first
5. test battery voltage before and after startup

---

## Practical Next Step at the Car

Start with these three checks first:

1. confirm alternator **BAT** goes to battery-side solenoid post
2. confirm alternator **FLD** goes to regulator **F**
3. confirm alternator **STA** goes to regulator **S**

If those are correct, then verify:

4. regulator **A** has battery voltage all the time
5. regulator **I** has switched voltage with key on
6. regulator case is properly grounded

If desired, this document can be followed up with a second markdown file containing a **wire-by-wire diagnostic worksheet** for recording measured voltages and continuity checks at each terminal.
