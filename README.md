## Serial‑Driven Stepper Motor (28BYJ‑48, 2048 steps/rev)

Control a 28BYJ‑48 stepper (or any motor with 2048 steps per full turn) from the Arduino Serial Monitor by typing an angle. Positive values rotate clockwise; negative values rotate counter‑clockwise.

## Highlights  
- **Type an angle over serial** to command motion.  
- **Signed input**: positive = CW, negative = CCW.  
- **Precise step math** with floating‑point conversion and rounding.  
- Uses Arduino’s built‑in **Stepper.h** library.  

## What You Need  
- Arduino (Uno, Nano, etc.)  
- Stepper: **28BYJ‑48 (2048 steps per revolution)**  
- ULN2003 driver module (or compatible)  
- Jumper wires  

## Pin Mapping  
Wire the driver inputs to the Arduino as shown:  

| Stepper Pin | Arduino Pin |  
|-------------|-------------|  
| IN1         | 8           |  
| IN2         | 10          |  
| IN3         | 9           |  
| IN4         | 11          |  

⚠️ Power the motor with an appropriate 5V supply (typical for the 28BYJ‑48).  

## Using the Sketch  
1. Upload the sketch to your Arduino.  
2. Open the **Serial Monitor** and set baud to **9600**.  
3. Enter an angle like `90` (CW) or `-45` (CCW).  
4. The motor will move by the requested angle.  

### Sample Commands  
- `90` → rotates about 90° clockwise  
- `-180` → rotates about 180° counter‑clockwise  
- `360` → roughly one full revolution  

## Implementation Notes  
- `STEPS_PER_REV = 2048` represents one full rotation for this motor.  
- `stepper.setSpeed(10)` configures the target speed to about **10 RPM**.  
- Input is read via `Serial.readStringUntil('\n')`.  
- Steps are derived from the requested angle using:  
  ```cpp
  steps = round((angle / 360.0) * STEPS_PER_REV);
  ```
