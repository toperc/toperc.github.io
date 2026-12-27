---
layout: post
content_type: guide
model_id: yikong-4107-pro
brand_id: yikong
title: "Motor JRM en el Yikong 4107 Pro: ¿merece la pena el cambio?"
subtitle: "Prueba del TRCM60A, control a baja velocidad y los avances de mi centralita para un futuro crawler FPV."
date: 2026-12-27
categories: manuales
tags: rc
published: true
video_id: C1IK4DAltfE
video_title: "El motor JRM y el Yikong 4107 Pro en acción"
image: /img/guias/motor-jrm-yikong-4107-pro/miniatura.webp
description: "Mi experiencia con el motor JRM TRCM60A de 2000 KV en el Yikong 4107 Pro, el control FOC, la RadioMaster MT12, el cuadro digital y una ruta de crawler con barro y rocas."
---

He montado el **JRM TRCM60A** en mi Yikong 4107 Pro y hay un cambio que me ha sorprendido especialmente. Ahora puedo escalar incluso en marcha larga. Con el motor de origen, los pasos lentos con esa relación me resultaban imposibles.

Después de las [mejoras de carrocería y distribución interna]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}), este es el siguiente paso de mi proyecto. Además del motor, ya puedo controlar el cabrestante, las luces y los bloqueos desde la RadioMaster MT12, y he integrado el cuadro digital en la cabina.

<!--more-->

**El vídeo está actualmente en privado en YouTube.** El reproductor estará disponible para las cuentas autorizadas mientras conserve esa visibilidad.

**Transparencia:** JRM me ofreció un descuento para adquirir el motor. Gracias a Jordy Roig por facilitar que pueda probarlo en este proyecto.

## El cambio al JRM TRCM60A

El motor original del Pro es un outrunner brushless de 2100 KV. El JRM es un conjunto de 2000 KV que integra el variador (ESC) en el propio motor. Estas son las características que presento en el vídeo.

| Característica | JRM TRCM60A |
| --- | --- |
| KV | 2000 |
| Batería | LiPo 2S, 3S o 4S |
| ESC | Integrado |
| Sensores de posición | Sensorless |
| Control | FOC |

La diferencia de KV es pequeña. El KV indica las revoluciones por minuto por voltio en vacío y, por sí solo, no determina el comportamiento bajo carga.

### ¿Qué aporta el FOC?

El control orientado al campo (FOC) regula las corrientes del motor para controlar el par de manera más precisa. En mi experiencia con este conjunto, el arranque y la entrega del gas a muy baja velocidad son muy progresivos. No he apreciado los tirones que solemos llamar *cogging* en los arranques exigentes.

Lo que más me interesa es poder superar obstáculos despacio incluso en segunda marcha. Es una sensación obtenida en mi Yikong durante el uso real, sin mediciones de par, velocidad o consumo comparativas.

### El espacio que gano dentro del coche

Al llevar el variador integrado, he podido liberar espacio en el chasis. Ahora queda el receptor con el cableado de los servos en su caja, y quiero aprovechar ese hueco para reorganizar la electrónica de la centralita y añadir más adelante un GPS.

## ¿Merece la pena si tienes el Pro?

Mi recomendación depende del uso que le des al coche. El Yikong 4107 Pro de origen ya es un crawler competente y, para un uso ocasional, personalmente no invertiría en sustituir el motor si estás satisfecho con él.

En mi caso hay dos razones que justifican el cambio:

- Hago rutas y me interesa especialmente la respuesta suave a baja velocidad y con carga.
- Necesito espacio para seguir desarrollando la electrónica del proyecto FPV.

Me ha gustado mucho el resultado y me ilusionaba probar un motor diseñado en Mallorca. Cada propietario puede valorar si esas ventajas compensan el coste.

## La centralita y la RadioMaster MT12

La centralita que mostré anteriormente ya está cableada y conectada al receptor por CRSF. La pantalla de la emisora me permite consultar varios estados del vehículo mientras conduzco.

![Pantalla de la RadioMaster MT12 mostrando marchas, diferenciales e inclinación]({{ '/img/guias/motor-jrm-yikong-4107-pro/mt12.webp' | relative_url }})

- **Winch:** puedo recoger y soltar el cable desde la rueda asignada en la MT12.
- **Luces:** controlo las luces de posición y las largas, además de los intermitentes.
- **Diferenciales:** veo cuándo están bloqueados el delantero y el trasero.
- **Transmisión:** he asignado un interruptor de tres posiciones para marcha larga, marcha corta y marcha corta con modo dig.
- **Inclinación:** la telemetría muestra el pitch (inclinación longitudinal) y el roll (inclinación lateral).

El modo dig está configurado en la marcha corta y libera automáticamente el diferencial trasero de acuerdo con la configuración de mi coche.

### El cuadro digital ya está en la cabina

![Cuadro digital instalado detrás del volante del Yikong]({{ '/img/guias/motor-jrm-yikong-4107-pro/cuadro-digital.webp' | relative_url }})

La pantalla interior muestra intermitentes, luces, la marcha, el bloqueo de los diferenciales y una indicación de revoluciones que reacciona al gas. Es un detalle a escala que también me permite seguir experimentando con la electrónica.

## Prueba en ruta con barro y rocas

![El Yikong 4107 Pro escalando durante la prueba del motor JRM]({{ '/img/guias/motor-jrm-yikong-4107-pro/ruta.webp' | relative_url }})

Me fui de ruta para comprobar cómo se comportaba todo el conjunto con el terreno húmedo y los neumáticos cargados de barro. En algunos pasos que ya conocía pude avanzar poco a poco, pero el barro reducía mucho el agarre. Hubo ocasión de comprobar la telemetría en una pendiente y de utilizar el nuevo winch.

La ruta acaba con un accidente, como se ve en el vídeo. La salida sirve para conocer el comportamiento del montaje en condiciones reales.

## Próximos pasos: crawler FPV de largo alcance

Quiero desarrollar un crawler FPV con telemetría y poder registrar los datos de inclinación y posición para superponerlos posteriormente sobre el vídeo, al estilo de un OSD. Antes de fabricar una placa definitiva, todavía tengo que mejorar el sistema de sonido de la centralita y seguir probando el prototipo.

Mi objetivo es documentar el proceso para que cualquiera pueda adaptar el proyecto a su propio coche RC.

## Más sobre el Yikong

- [Review del Yikong 4107 Pro]({% post_url reviews/2026-11-08-yikong-4107-pro %}).
- [Piezas 3D, ruedas y mejoras del Yikong]({% post_url manuales/2026-11-23-mejoras-yikong-4107-pro %}).
- [Guía de la centralita custom, primera parte]({% post_url manuales/2026-12-12-centralita-custom-yikong-4107-pro %}).
- [Vídeo de la centralita custom, primera parte](https://www.youtube.com/watch?v=lXX7MJRFUCE).
