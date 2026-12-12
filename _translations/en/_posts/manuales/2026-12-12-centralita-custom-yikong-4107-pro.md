---
title: "A custom control unit for my Yikong 4107 Pro | Part 1"
subtitle: "Testing the ESP32 prototype on the bench, from the lights to the instrument display."
description: "How I built and tested an ESP32 control unit for the Yikong 4107 Pro, with lights, sound, an OLED dashboard and telemetry on the RadioMaster MT12."
---

I wanted to drive the **Yikong 4107 Pro** with my RadioMaster MT12 and keep the stock lights. The stock receiver has the lighting logic built in. When you replace it, you also need a way to control each light and decide when it comes on.

In part one, I show the prototype I built to keep those functions and add a dashboard and telemetry. It builds on the layout from my [Yikong 4107 Pro upgrades]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}), with the battery up front and the electronics in the centre.

<!--more-->

![Yikong 4107 Pro alongside the breadboard control unit and its powered-on OLED display]({{ '/img/guias/centralita-custom-yikong-4107-pro/miniatura.webp' | relative_url }})

## From the transmitter to the control unit

I tried a light controller that read the throttle and steering signals. It covered some functions, but I also wanted to switch lights on and off from the transmitter. So I built my own control unit across two breadboards, with an **ESP32** handling the lights, sound and display.

The MT12 talks to the receiver over **ExpressLRS**. I use **CRSF** between the receiver and the control unit to carry multiple channels over a serial connection and send data back to the transmitter. Throttle and steering still use **PWM** to drive the ESC and servo.

## What I tested on the bench

- **Lights and sound.** I test the turn signals and lights from the transmitter. The speaker plays engine sounds as I apply throttle and clicks when the indicators are on.
- **Dashboard.** The **128 × 64 SSD1306 OLED** shows the gear, lights and differential lock status.
- **Tilt.** The MT12 shows *pitch*, how far the nose points up or down, and *roll*, how far the truck leans sideways. One thing I want to try is a transmitter alert when the truck exceeds a set angle.
- **Wi-Fi settings.** I turn on Wi-Fi from the MT12, connect my phone to the ESP32 network and change the dashboard layout in the control unit’s web interface.

## What comes next

The control unit is still a prototype. I have laid out the circuit on perfboard and designed a PCB for the ESP32 DevKit. Next I’ll solder the circuit, fit it inside the chassis and find out how it performs on the trail.
