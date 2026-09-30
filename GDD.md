# GDD
## Overview
Desarrollar una pequeña ciudad procedural en la que suceda un acontecimiento y genere diferentes reacciones a los habitantes cercanos. El proyecto se centrará en combinar una generación procedural, sistemas de eventos, comportamientos, shaders y partículas.
## Project Pillars
### Generación Procedural
Crear una pequeña zona de una ciudad con creación procedural: Calles, edificios, cosas de la ciudad como bancos o árboles y los habitantes.
### Sistema de Eventos
Crear acontecimientos que pueden pasar dentro de la ciudad. En el momento en el que pase el acontecimiento que los habitantes cercanos lo detecten. 
### Comportamientos
Hacer que los ciudadanos que hay cerca del acontecimiento reaccionen al evento dependiendo de lo que haya pasado y de su cercanía.
### Shaders y Partículas
Utilizar shaders y partículas para representar los eventos de la ciudad y los estados de los ciudadanos.
## Project Flow
Estos son los principales estados por los que puede pasar el proyecto:
<img width="960" height="720" alt="Project flow" src="https://github.com/user-attachments/assets/931c76d8-8617-4648-9215-7cd60a1291f3" />

## Features y Sistemas
### Generación Procedural
**Descripción General:**

Sistema encargado de generar la ciudad procedural con reglas predefinidas.

La generación tendrá diferentes elementos propios de una ciudad: calles, edificios, plazas o zonas abiertas como un parque, elementos urbanos (bancos, basuras, árboles, farolas...) y puntos donde estén los ciudadanos.

**Objetivos:**

-Investigar técnicas de generación procedural

-Quitar la necesidad de tener que diseñar manualmente los escenarios.

### Sistema de Habitantes
**Descripción General:**

Sistema encargado de controlar los habitantes de la ciudad. Cada habitante contará con diferentes estados que son como se comportan a los diferentes acontecimientos.

**Objetivos:**

Crear habitantes que sean capaces de responder a los acontecimientos con estados de forma coherente y visual.

### Sistema de Eventos
**Descripción General:**

Sistema que hace crea los acontecimientos en la ciudad y comunica a los habitantes cercanos que ha habido uno. 

Por ejemplo: Una explosión o una celebración.

**Objetivos:**

Crear eventos que hagan reaccionar a los habitantes. 

### Shaders y Partículas
**Descripción General:**

Sistema encargado de representar visualmente los acontecimientos y estados de los habitantes.

Por ejemplo: Cambio visual de un habitante de tranquilo a alerta, efectos de una explosión...

**Objetivos:**

Investigar y aprender a hacer más shaders y VFX.

## Tutorialización + Accessibilidad
### Tutorialización
Al ser una experiencia experimental el tutorial será sencillo: Como mover la cámara, como generar y eliminar la ciudad, como activar un acontecimiento, que significan los diferentes estados de los habitantes y como observar las reacciones.

### Accesibilidad

Habrá que tener en cuenta la buena diferenciación de los estados de los habitantes. Controles sencillos con posibilidad de poder pausar reanudar la simulación. Poner también tamaño de letras legibles.

## Objetivo Usuario

El objetivo final sería observar como los habitantes de una ciudad reaccionan ante diferentes acontecimientos.

Para ello el jugador podrá: generar una ciudad procedural, explorarla con la cámara, ver como reaccionan los habitantes 

## Controles
Mover cámara: WASD

Rotar cámara: Ratón

Zoom: Rueda del ratón

Activar evento: Click izquierdo

Pausar: Esc

Reiniciar ciudad: R o desde el menú de pausa

Salir: Desde el menú de pausa