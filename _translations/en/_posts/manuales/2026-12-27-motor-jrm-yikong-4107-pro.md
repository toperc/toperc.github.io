---
title: "JRM motor in the Yikong 4107 Pro: is the upgrade worth it?"
subtitle: "Testing the TRCM60A, low-speed control and progress on my custom controller for a future FPV crawler."
video_title: "The JRM motor and Yikong 4107 Pro in action"
description: "My experience with the 2000 KV JRM TRCM60A motor in the Yikong 4107 Pro, FOC control, the RadioMaster MT12, the digital dashboard and a crawler run through mud and rocks."
---

I have fitted the **JRM TRCM60A** to my Yikong 4107 Pro and one improvement particularly surprised me. I can now climb even in high gear. With the original motor, slow technical sections in that gear were impossible for me.

Following the [body and internal layout upgrades]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}), this is the next stage of my project. As well as the motor, I can now control the winch, lights and differential locks from the RadioMaster MT12, and I have installed the digital dashboard in the cab.

<!--more-->

**The video is currently private on YouTube.** Until its visibility changes, playback is available only to authorised accounts.

**Disclosure:** JRM offered me a discount on the motor. Thanks to Jordy Roig for making it possible to test it in this project.

## Switching to the JRM TRCM60A

The Pro's original motor is a 2100 KV brushless outrunner. The JRM is a 2000 KV unit with its electronic speed controller (ESC) integrated into the motor. These are the specifications I discuss in the video.

| Feature | JRM TRCM60A |
| --- | --- |
| KV | 2000 |
| Battery | 2S, 3S or 4S LiPo |
| ESC | Integrated |
| Position sensors | Sensorless |
| Control | FOC |

The KV difference is small. KV describes no-load revolutions per minute per volt and does not by itself determine performance under load.

### What does FOC offer?

Field-oriented control (FOC) regulates motor currents for more precise torque control. In my experience with this unit, starts and very low-speed throttle response are smooth and progressive. I have not noticed the jerky starts we commonly call *cogging* under demanding conditions.

What interests me most is being able to crawl slowly over obstacles even in second gear. This is my impression from real-world use in my Yikong, without comparative torque, speed or current measurements.

### More space inside the truck

The integrated ESC has freed up chassis space. The receiver and servo wiring are now housed in their box, and I want to use the available room to reorganise the custom controller electronics and eventually add GPS.

## Is it worth it if you already own the Pro?

My recommendation depends on how you use the truck. The stock Yikong 4107 Pro is already a capable crawler, and for occasional use I personally would not spend money replacing the motor if you are happy with it.

For me, there are two reasons to make the change:

- I go on trail runs and particularly value smooth low-speed response under load.
- I need more space to continue developing the electronics for my FPV project.

I am very happy with the result, and I was excited to try a motor designed in Mallorca. Each owner can decide whether those advantages justify the cost.

## Custom controller and RadioMaster MT12

The custom controller I previously demonstrated is now wired and connected to the receiver over CRSF. The transmitter screen lets me monitor several vehicle states while driving.

![RadioMaster MT12 screen displaying gear, differential locks and vehicle tilt]({{ '/img/guias/motor-jrm-yikong-4107-pro/mt12.webp' | relative_url }})

- **Winch:** I can reel the cable in or out using the assigned dial on the MT12.
- **Lights:** I control position lights, high beams and indicators.
- **Differentials:** I can see whether the front and rear differentials are locked.
- **Transmission:** I have assigned a three-position switch to high gear, low gear and low gear with dig mode.
- **Tilt:** telemetry shows pitch (front-to-rear tilt) and roll (side-to-side tilt).

Dig mode is configured for low gear and automatically releases the rear differential in accordance with my truck's setup.

### The digital dashboard is now inside the cab

![Digital dashboard installed behind the Yikong steering wheel]({{ '/img/guias/motor-jrm-yikong-4107-pro/cuadro-digital.webp' | relative_url }})

The in-cab display shows indicators, lights, gear, differential locks and an RPM indication that responds to throttle input. It is a scale detail that also lets me continue experimenting with the electronics.

## Trail test through mud and rocks

![Yikong 4107 Pro climbing during the JRM motor test]({{ '/img/guias/motor-jrm-yikong-4107-pro/ruta.webp' | relative_url }})

I took the truck out to see how the whole setup behaved on wet terrain with mud-covered tyres. On some familiar obstacles I was able to progress slowly, although the mud greatly reduced traction. The run gave me a chance to check tilt telemetry on a slope and use the new winch.

The run ends with an accident, as shown in the video. It illustrates how the setup behaves in real-world conditions.

## Next steps: a long-range FPV crawler

I want to develop a long-range FPV crawler with telemetry and record tilt and position data for later overlay on video, like an OSD. Before manufacturing a final circuit board, I still need to improve the custom controller's sound system and keep testing the prototype.

My goal is to document the process so anyone can adapt the project to their own RC truck.

## More on the Yikong

- [Yikong 4107 Pro review]({% post_url reviews/2026-11-08-yikong-4107-pro %}).
- [Yikong 3D parts, wheels and upgrades]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}).
- [Custom controller guide, part one]({% post_url manuales/2026-12-12-centralita-custom-yikong-4107-pro %}).
- [Custom controller video, part one](https://www.youtube.com/watch?v=lXX7MJRFUCE).
