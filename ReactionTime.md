

# Human Reaction Time Measurement

> *I built an Arduino-controlled drop-and-catch rig to measure how long it takes to catch a falling stick. An accelerometer tracked the stick’s motion, a touch sensor registered hand contact, and a force-sensing resistor recorded how the grip changed during the catch.*
---

## PROJECT OVERVIEW

How long does it take someone to catch a stick once it actually starts falling? 

We mounted a servo on a wooden frame to hold the stick in the same starting position for each trial. Pressing a button on the rig commands the servo to open. The participant catches the falling stick by hand, and the Arduino sends the results to the Serial Monitor.

The servo takes time to open, so we put an **accelerometer on the stick** to detect the start of free fall and the impact of the catch. The time between those events is our **drop-to-catch measurement**. It includes the participant’s hand movement. A separate **touch sensor** lets us compare that measurement with the time from the servo command to first hand contact. A **force-sensing resistor (FSR)** records how the grip changes during the first 200 ms after contact.

<p align="center">
<img src="{{ '/assets/reaction-time/prototype.jpg' | relative_url }}" width="420" alt="Wooden test frame with a servo at the top, an instrumented stick suspended below it, and control electronics at the base">
</p>

*The working prototype. The servo at the top of the wooden frame releases the instrumented stick.*

---

## PROJECT DEMONSTRATION

Watch the stick beneath the servo as the participant starts the trial and catches it. The laptop’s Serial Monitor displays the result after the catch.

<p align="center">
  <video controls playsinline preload="metadata" width="360" style="max-width: 100%; height: auto;" aria-label="Working drop-and-catch system demonstration">
    <source src="{{ '/assets/reaction-time/demo.mp4' | relative_url }}" type="video/mp4">
  </video>
</p>

<p align="center">
  <a href="{{ '/assets/reaction-time/demo.mp4' | relative_url }}">Open the 22-second demonstration video (MP4)</a>
</p>

---

## 01/ TEST RIG & INSTRUMENTATION

An **Arduino Mega 2560** controlled the servo and collected the sensor readings. Pressing a button started a trial and commanded the servo to release one stick from the wooden frame.

| Component | Role in the measurement |
| --- | --- |
| Accelerometer on the stick | Detected the onset of free fall and the deceleration at the catch. These two events defined the primary timing interval. |
| Copper tape and touch sensor | Registered the first confirmed hand contact, providing a second timing measurement from servo command to touch. |
| Force-sensing resistor (FSR) | Recorded the sensor reading at first contact and the highest reading in the following 200 ms. Values were logged as raw counts. |

---

## 02/ CIRCUIT SCHEMATIC

The push button starts the trial, and the servo is the circuit’s mechanical output. The touch sensor and accelerometer supply the timing signals. The FSR forms part of a voltage divider so the Arduino can read changes in grip as an analog signal.

<p align="center">
  <a href="{{ '/assets/reaction-time/wiring.png' | relative_url }}">
    <img src="{{ '/assets/reaction-time/wiring.png' | relative_url }}" width="850" style="max-width: 100%; height: auto;" alt="Breadboard wiring for the Arduino Mega 2560, release servo, push button, touch sensor, and force-sensing resistor. Open the full-size diagram.">
  </a>
</p>

*Select the wiring diagram to view it at full size.*

| Arduino Mega 2560 pin | Connection in our firmware |
| --- | --- |
| D3 | Reads the start button using the internal pull-up resistor. |
| D9 | Sends the position command to the release servo. |
| D2 | Reads the touch sensor’s digital output when the participant contacts the copper tape. |
| A0 | Reads the FSR voltage divider at contact and during the 200 ms sampling window. |
| D20 (SDA) and D21 (SCL) | Connect the stick-mounted accelerometer to the Mega’s I²C bus. |

---

## 03/ TIMING & CONTROL LOGIC

The firmware moved from **Idle** to **Wait for Catch**, then to **Measure Force** and **Reset**.

- **Detecting release.** The Arduino sampled vertical acceleration every 2 ms. Three consecutive readings below 0.25 g confirmed free fall, and the firmware kept the timestamp of the first qualifying sample. A subsequent reading at or above 0.65 g marked the catch impact.
- **Confirming contact.** The touch signal had to remain active for 5 ms. Once confirmed, the firmware used the timestamp and FSR reading from the first contact sample. This kept the confirmation delay out of the reported touch time.
- **Handling missed catches.** A trial timed out after 3 seconds. Before rearming, the controller checked that the button was released and the touch sensor was clear, preventing a held button or lingering contact from triggering the next trial.

---

## 04/ TEST RESULTS

The Serial Monitor recorded four consecutive catches with both timing measurements available. The accelerometer-based **drop-to-catch interval ranged from 152 to 252 ms**, with a mean of **206 ms** across these four trials. This measures the complete catch, including the time it takes the participant to move their hand and stop the stick.

| Trial | Free fall to impact (ms) | Servo command to touch (ms) | FSR at contact (raw counts) | Peak FSR within 200 ms (raw counts) |
| --- | ---: | ---: | ---: | ---: |
| 8 | 252 | 914 | 110 | 618 |
| 9 | 181 | 281 | 362 | 464 |
| 10 | 152 | 332 | 99 | 408 |
| 11 | 239 | 324 | 332 | 391 |

<p>
<a href="{{ '/assets/reaction-time/trial-log.png' | relative_url }}">View the original Serial Monitor output for trials 8–11 →</a>
</p>

### What the measurements tell us

Trial 8 shows why the choice of sensor matters. The stick was in free fall for **252 ms** before impact, while **914 ms** elapsed between the servo command and touch detection. That 662 ms gap includes differences at both ends of the interval, so these readings alone cannot tell us how much of it came from servo travel.

The force sensor also captured something a contact switch alone would miss. In trial 8, its reading rose from **110 counts at contact to 618 counts** within 200 ms. This shows how the grip developed after initial contact. Converting those readings to newtons would require calibration against known loads.

---

## TOOLS & SKILLS

**Hardware** · Arduino Mega 2560, servo motor, accelerometer, touch sensor, force-sensing resistor  
**Software** · Arduino C++, I²C communication, finite-state machine design, serial data logging  
**Engineering** · Sensor integration, event detection, prototype testing, interpretation of measurement data

---

<hr>

<p align="center">
<a href="{{ '/' | relative_url }}">← Back to Portfolio</a>
&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
<a href="{{ '/Mandrel' | relative_url }}">Next Project →</a>
</p>
