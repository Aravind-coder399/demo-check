# Guardian Mesh - Vehicle-to-Vehicle Safety System
## Complete Project Documentation

---

# 1. Executive Summary

**Guardian Mesh** is a low-cost, self-contained safety device that allows vehicles (cars, bikes, trucks) to "see" each other through obstacles like buildings, blind corners, and heavy traffic.

### The Problem
- **90% of accidents** happen because drivers don't see the other vehicle in time
- Human reaction time is **250ms** - too slow when vehicles are close
- Existing solutions (cameras, radar) only detect **visible** obstacles

### The Solution
Every vehicle equipped with Guardian Mesh **broadcasts its position** 10 times per second using radio waves. Other vehicles receive this data and calculate if a collision is likely. If danger is detected, the driver is alerted **before they can even see the threat**.

### Key Features
| Feature | Description |
|---------|-------------|
| **No Internet Required** | Works in tunnels, remote areas, anywhere |
| **No Pairing Needed** | Automatically detects all nearby vehicles |
| **Direct ECU Connection** | Reads real brake/speed data from vehicle |
| **Ultra-Low Latency** | Less than 10 milliseconds response time |
| **Affordable** | ₹1,425 per unit (~$17 USD) |

---

# 2. How It Works

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         GUARDIAN MESH SYSTEM                            │
└─────────────────────────────────────────────────────────────────────────┘

              VEHICLE A (Bike)                    VEHICLE B (Car)
           ┌─────────────────┐                 ┌─────────────────┐
           │  Guardian Mesh  │                 │  Guardian Mesh  │
           │     Sensor      │                 │     Sensor      │
           └────────┬────────┘                 └────────┬────────┘
                    │                                   │
         ┌──────────┴──────────┐             ┌──────────┴──────────┐
         │                     │             │                     │
    ┌────▼────┐          ┌─────▼─────┐  ┌────▼────┐          ┌─────▼─────┐
    │   GPS   │          │  CAN Bus  │  │   GPS   │          │  CAN Bus  │
    │ Position│          │ECU Data   │  │ Position│          │ECU Data   │
    └────┬────┘          └─────┬─────┘  └────┬────┘          └─────┬─────┘
         │                     │             │                     │
         └──────────┬──────────┘             └──────────┬──────────┘
                    │                                   │
                    ▼                                   ▼
         ┌─────────────────┐                 ┌─────────────────┐
         │ Create BSM      │                 │ Create BSM      │
         │ Packet          │                 │ Packet          │
         └────────┬────────┘                 └────────┬────────┘
                  │                                   │
                  │    ┌─────────────────────┐       │
                  │    │                     │       │
                  └───►│   RADIO BROADCAST   │◄──────┘
                       │   (ESP-NOW 2.4GHz)  │
                       │   Range: 300 meters │
                       │   Latency: <5ms     │
                       └─────────────────────┘
                                 │
               ┌─────────────────┴─────────────────┐
               │                                   │
               ▼                                   ▼
    ┌─────────────────┐                 ┌─────────────────┐
    │ Vehicle A       │                 │ Vehicle B       │
    │ RECEIVES B's    │                 │ RECEIVES A's    │
    │ position        │                 │ position        │
    └────────┬────────┘                 └────────┬────────┘
             │                                   │
             ▼                                   ▼
    ┌─────────────────┐                 ┌─────────────────┐
    │ CALCULATE:      │                 │ CALCULATE:      │
    │ • Distance      │                 │ • Distance      │
    │ • Time to       │                 │ • Time to       │
    │   Collision     │                 │   Collision     │
    │ • Danger Level  │                 │ • Danger Level  │
    └────────┬────────┘                 └────────┬────────┘
             │                                   │
             ▼                                   ▼
    ┌─────────────────┐                 ┌─────────────────┐
    │ ALERT DRIVER:   │                 │ ALERT DRIVER:   │
    │ 🟢 Safe         │                 │ 🟢 Safe         │
    │ 🟡 Caution      │                 │ 🟡 Caution      │
    │ 🔴 Danger       │                 │ 🔴 Danger       │
    │ 🚨 Critical     │                 │ 🚨 Critical     │
    └─────────────────┘                 └─────────────────┘
```

## Data Exchange Process

**Every 100 milliseconds (10 times per second), each vehicle:**

1. **READS** its current GPS position (latitude, longitude)
2. **READS** ECU data via CAN Bus (speed, brake, throttle)
3. **CREATES** a 26-byte "Basic Safety Message" (BSM)
4. **BROADCASTS** the BSM to all vehicles within 300 meters
5. **RECEIVES** BSM packets from other vehicles
6. **CALCULATES** collision risk with each detected vehicle
7. **ALERTS** the driver if danger is detected

---

# 3. Real-World Scenarios

## Scenario 1: The Blind Corner 🔀

**Situation**: A bike is heading North toward an intersection. A car is heading West toward the same intersection. Neither driver can see the other due to a building.

```
                    BUILDING
                 ╔═══════════╗
                 ║           ║
                 ║           ║
    ◄────────────╫───────────╫────────── CAR (50 km/h, heading West)
                 ║           ║
                 ║           ║
                 ╚═══════════╝
                       │
                       │
                       │
                       ▲
                      BIKE
                  (40 km/h, heading North)
```

**Without Guardian Mesh:**
- Neither driver sees the other
- Collision occurs at intersection

**With Guardian Mesh:**
1. Bike broadcasts: `Position: 12.9715°N, Speed: 40km/h, Heading: North`
2. Car broadcasts: `Position: 77.5946°E, Speed: 50km/h, Heading: West`
3. Both sensors calculate: `TTC = 2.1 seconds, DANGER!`
4. Both drivers receive: 🔴 **RED LED + BUZZER ALERT**
5. Both drivers slow down before reaching intersection ✅

---

## Scenario 2: Sudden Braking 🛑

**Situation**: A bike is following a car at 60 km/h. The car suddenly brakes due to obstacle ahead. The bike rider cannot react fast enough.

```
    BEFORE:
    ┌─────────┐                      ┌─────────┐
    │  🏍️ BIKE │ ──────── 30m ──────► │  🚗 CAR  │
    │  60km/h │                      │  60km/h │
    └─────────┘                      └─────────┘


    AFTER (1 second later):
    ┌─────────┐         ┌─────────┐
    │  🏍️ BIKE │ ──15m──► │  🚗 CAR  │  ⚠️ BRAKING HARD!
    │  60km/h │         │  10km/h │  (Brake: 90%)
    └─────────┘         └─────────┘
```

**Without Guardian Mesh:**
- Bike rider sees brake lights
- Reaction time: 250ms (travels 4 meters)
- Braking distance at 60km/h: 25+ meters
- Result: **REAR-END COLLISION**

**With Guardian Mesh:**
1. Car broadcasts: `Brake Pressure: 90%, Speed: 10km/h`
2. Bike receives BSM **immediately** (within 5ms)
3. Bike sensor detects: `Vehicle ahead braking hard!`
4. Alert: 🚨 **ALARM + VIBRATION on handlebars**
5. Bike rider brakes **250ms earlier** than seeing brake lights ✅

---

## Scenario 3: Blind Spot 👁️

**Situation**: A car wants to change lanes to the right. A bike is in the car's blind spot, approaching from behind.

```
                    LANE 1                    LANE 2
              ┌───────────────┐         ┌───────────────┐
              │               │         │               │
              │   🚗 CAR      │         │               │
              │   ────►       │ ───────►│               │
              │   turn signal │         │               │
              │   ON (right)  │         │   🏍️ BIKE     │
              │               │         │   ────►       │
              │               │         │   60 km/h     │
              └───────────────┘         └───────────────┘
```

**Without Guardian Mesh:**
- Driver checks mirror, doesn't see bike in blind spot
- Changes lane
- Result: **SIDE COLLISION**

**With Guardian Mesh:**
1. Bike broadcasts: `Position: in car's blind spot zone, Speed: 60km/h`
2. Car sensor calculates: `Bike at -45° angle, 5 meters away`
3. Car sensor detects: `Turn signal ON + Bike in blind spot`
4. Alert: 🟠 **ORANGE LED on side mirror + VIBRATION**
5. Driver waits for bike to pass, then changes lane safely ✅

---

## Scenario 4: Head-On Collision 💥

**Situation**: On a narrow road, two vehicles are approaching each other head-on.

```
                    NARROW ROAD
              ═══════════════════════════
              
              🏍️ BIKE ──────►    ◄────── CAR 🚗
              50 km/h                    60 km/h
              
              ═══════════════════════════
              
              ◄───────── 50 meters ─────────►
```

**Collision Calculation:**
- Combined closing speed: 50 + 60 = **110 km/h** (30.5 m/s)
- Distance: 50 meters
- Time to Collision: 50 ÷ 30.5 = **1.6 seconds**

**With Guardian Mesh:**
1. Both vehicles calculate TTC < 2.5 seconds
2. Both receive: 🚨 **CRITICAL ALERT - FLASHING RED + CONTINUOUS ALARM**
3. Both drivers take evasive action (brake/steer)
4. Collision avoided ✅

---

## Scenario 5: Safe Parallel Travel ✅

**Situation**: Two vehicles traveling in the same direction, same speed - no danger.

```
              LANE 1                    LANE 2
         ┌───────────────┐         ┌───────────────┐
         │   🚗 CAR      │         │   🏍️ BIKE     │
         │   ────►       │         │   ────►       │
         │   40 km/h     │         │   40 km/h     │
         └───────────────┘         └───────────────┘
```

**Guardian Mesh Response:**
1. Both detect each other
2. Calculate: `Same direction, same speed, stable distance`
3. TTC = ∞ (not approaching)
4. Status: 🟢 **GREEN LED - SAFE**

---

# 4. Technical Specifications

## BSM Packet Structure

```
┌────────────────────────────────────────────────────────────────────┐
│                    BASIC SAFETY MESSAGE (26 bytes)                 │
├─────────┬─────────┬────────────────────────────────────────────────┤
│  Bytes  │  Type   │  Field                                         │
├─────────┼─────────┼────────────────────────────────────────────────┤
│  0      │ uint8   │  Header (always 0xAA)                          │
│  1-4    │ uint32  │  Vehicle ID (unique identifier)                │
│  5      │ uint8   │  Vehicle Type (0=Bike, 1=Car, 2=Truck)        │
│  6-9    │ int32   │  Latitude × 1,000,000 (e.g., 12971600)        │
│  10-13  │ int32   │  Longitude × 1,000,000                         │
│  14-15  │ int16   │  Heading × 10 (0-3599 for 0.0°-359.9°)        │
│  16-17  │ uint16  │  Speed in cm/s (60km/h = 1667)                │
│  18     │ uint8   │  Brake Pressure (0-100%)                       │
│  19     │ uint8   │  Throttle Position (0-100%)                    │
│  20     │ int8    │  Turn Signal (-1=Left, 0=None, 1=Right)       │
│  21-24  │ uint32  │  Timestamp (milliseconds since boot)           │
│  25     │ uint8   │  Checksum (XOR of bytes 0-24)                  │
└─────────┴─────────┴────────────────────────────────────────────────┘

Data Rate: 26 bytes × 10 Hz = 260 bytes/second per vehicle
```

## Collision Detection Algorithm

```
1. RECEIVE BSM from other vehicle

2. CALCULATE distance using Haversine formula:
   distance = 2 × R × arcsin(√(sin²(Δlat/2) + cos(lat1)×cos(lat2)×sin²(Δlon/2)))
   where R = 6,371,000 meters (Earth radius)

3. CALCULATE relative velocity:
   - Convert headings to velocity vectors
   - Find closing speed along line connecting vehicles
   - Positive = approaching, Negative = departing

4. CALCULATE Time-to-Collision (TTC):
   TTC = distance ÷ closing_speed

5. ASSESS danger level:
   ┌─────────────┬─────────────┬────────────────────┐
   │  TTC        │ Danger      │ Alert              │
   ├─────────────┼─────────────┼────────────────────┤
   │  > 5 sec    │ 🟢 SAFE     │ Green LED          │
   │  2.5-5 sec  │ 🟡 CAUTION  │ Yellow LED         │
   │  1-2.5 sec  │ 🔴 DANGER   │ Red LED + Beep     │
   │  < 1 sec    │ 🚨 CRITICAL │ Flash + Alarm      │
   └─────────────┴─────────────┴────────────────────┘
```

---

# 5. Hardware Components

## Bill of Materials (₹1,425 per unit)

| Component | Model | Purpose | Price (₹) |
|-----------|-------|---------|-----------|
| Microcontroller | ESP32-C3 | Brain + Radio | ₹350 |
| GPS Module | NEO-6M | Position tracking | ₹450 |
| CAN Transceiver | MCP2515 | Read ECU data | ₹180 |
| Power Regulator | LM2596 | 12V to 5V | ₹80 |
| OBD-II Connector | 16-pin male | Vehicle connection | ₹120 |
| RGB LED | WS2812B | Visual alerts | ₹30 |
| Buzzer | 5V passive | Audio alerts | ₹15 |
| Vibration Motor | Coin type | Haptic feedback | ₹40 |
| Enclosure | Plastic box | Protection | ₹100 |
| Wires/PCB | Various | Assembly | ₹60 |
| **TOTAL** | | | **₹1,425** |

---

# 6. Key Advantages

| Feature | Guardian Mesh | Camera/Radar | Explanation |
|---------|---------------|--------------|-------------|
| See through walls | ✅ Yes | ❌ No | Radio waves pass through obstacles |
| Works without internet | ✅ Yes | ❌ Maybe | Fully standalone |
| Works in fog/rain | ✅ Yes | ❌ Poor | Radio unaffected by weather |
| Detects hidden vehicles | ✅ Yes | ❌ No | Receives their broadcast |
| Cost | ₹1,425 | ₹50,000+ | 35x cheaper |
| Installation | Plug & Play | Professional | Just plug into OBD-II |
| Latency | <10 ms | ~100 ms | 10x faster |

---

# 7. Limitations & Future Improvements

## Current Limitations
- Only works if **both vehicles** have Guardian Mesh
- GPS accuracy: ±2 meters (sufficient for collision detection)
- Range: 300 meters (blocked by large metal structures)

## Future Improvements
| Version | Feature | Description |
|---------|---------|-------------|
| v2.0 | Multi-channel | Handle 100+ vehicles simultaneously |
| v2.0 | RTK GPS | ±2 cm accuracy for lane-level precision |
| v3.0 | Infrastructure | Traffic lights broadcast their status |
| v3.0 | Pedestrian | Smartphone app for pedestrians |

---

# 8. Summary

**Guardian Mesh transforms every vehicle into a radar beacon.**

- No internet, no pairing, no subscription
- Works through walls, around corners, in bad weather
- Alerts drivers 250ms before they would see danger
- Costs less than a tank of petrol (₹1,425)

**One sensor. Zero blind spots.**
