---
layout: post
content_type: guide
model_id: yikong-4107-pro
brand_id: yikong
title: "Centralita custom para mi Yikong 4107 Pro | Parte 1"
subtitle: "El prototipo con ESP32 en el banco, desde las luces hasta el cuadro de instrumentos."
date: 2026-12-12
categories: manuales
tags: rc
published: true
image: /img/guias/centralita-custom-yikong-4107-pro/miniatura.webp
description: "Así he montado y probado una centralita con ESP32 para el Yikong 4107 Pro: luces, sonido, cuadro OLED y telemetría en la RadioMaster MT12."
---

Quería manejar el **Yikong 4107 Pro** con la RadioMaster MT12 y conservar las luces de serie. El problema es que el receptor original lleva incorporada la lógica de las luces. Cuando lo cambias, también tienes que resolver cómo encender cada luz y en qué momento.

En esta primera parte enseño el prototipo que he montado para recuperar esas funciones y añadir un cuadro de instrumentos y telemetría. Parto de la distribución que expliqué en las [mejoras del Yikong 4107 Pro]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}), con la batería delante y la electrónica centrada.

<!--more-->

![Yikong 4107 Pro junto a la centralita en protoboard y la pantalla OLED encendida]({{ '/img/guias/centralita-custom-yikong-4107-pro/miniatura.webp' | relative_url }})

## Del mando a la centralita

Probé un gestor de luces que leía las señales del gas y la dirección. Me servía para algunas funciones, pero quería poder encender y apagar las luces a voluntad desde la emisora. Por eso decidí montar mi propia centralita sobre dos protoboards, con un **ESP32** que coordina luces, sonido y pantalla.

La MT12 se comunica por radio con el receptor mediante **ExpressLRS**. Entre el receptor y la centralita uso **CRSF**, que lleva varios canales por una conexión en serie y permite devolver datos a la emisora. El gas y la dirección siguen usando **PWM** para controlar el variador y el servo.

## Qué he probado en el banco

- **Luces y sonido.** Pruebo los intermitentes y las luces desde la emisora. El altavoz reproduce el sonido del motor al dar gas y el tic-tac de los intermitentes.
- **Cuadro de instrumentos.** La **OLED SSD1306 de 128 × 64** muestra información como la marcha, las luces y el estado de los diferenciales.
- **Inclinación.** En la MT12 puedo ver el *pitch*, cuánto sube o baja el morro, y el *roll*, cuánto se ladea el coche. Una aplicación que quiero probar es que la emisora me avise si supero un ángulo de inclinación.
- **Ajustes por Wi-Fi.** Activo el Wi-Fi desde la MT12, conecto el móvil a la red del ESP32 y cambio el diseño del cuadro desde la página de la centralita.

## El siguiente paso

La centralita sigue en fase de prototipo. Tengo diseñado el montaje en placa perforada y también una PCB para el ESP32 DevKit. Mi siguiente paso es soldar el circuito, recogerlo dentro del chasis y comprobar qué tal funciona en ruta.
