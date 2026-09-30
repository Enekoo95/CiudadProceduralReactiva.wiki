# TDD
## Objetivos Técnicos
### Lista:
Desarrollar un sistema capaz de generar proceduralmente una pequeña ciudad.

Utilizar C++ para desarrollar los principales sistemas del proyecto.

Utilizar Blueprints para configurar y hacer partes secundarias del proyecto como el menú.

Implementar un sistema de habitantes con diferentes estados de comportamiento.

Implementar un sistema de eventos que permita generar acontecimientos dentro de la ciudad.

Implementar un sistema de percepción que permita a los habitantes detectar acontecimientos cercanos.

Utilizar State Machines o una estructura equivalente para controlar los diferentes estados de los habitantes.

Utilizar Material Editor para representar visualmente los estados de los habitantes y determinados acontecimientos.

Utilizar Niagara para desarrollar los efectos visuales y partículas.

Mantener una estructura que permita añadir nuevos eventos y comportamientos.

Conseguir una simulación estable con un número controlado de habitantes.

## Riesgos Técnicos
Riesgo: La generación de la ciudad puede ser demasiado compleja.       Solución: Empezar con una zona pequeña y reglas sencillas.

Riesgo: Edificios u objetos pueden aparecer en posiciones invalidas.   Solución: Definir zonas y reglas validas.

Riesgo: Los comportamientos de IA pueden convertirse muy complejos.    Solución: Simplificar la maquina de estados lo máximo posible.

## Guías de Estilo
El proyecto se hará en Unreal y se usará principalmente C++ y después Blueprints para cosas más secundarias como el menú o la UI.

## Librerías Externas
Como librerías externas se usarán Niagara System, Material Editor y Blueprints.

## Políticas de Ramas
Estará la rama main y de ahí saldrán ramas y los commits se harán poniendo Add, Update y Fix y después la explicación de lo que se ha hecho.

## Presupuesto de Performance
La idea principal es que sea una ciudad pequeña con unos pocos habitantes para que no se vaya la idea a más tiempo del que tenemos.

## Método de Entrega de Builds
Las builds se harán desde Unreal y se harán poniendo el nombre del proyecto y la versión.

## Versionado
V1: Generación procedural básica, movimiento de cámara y aparición de habitantes.

V2: IA de los habitantes, estados y percepciones e iniciar sistema de eventos.

V3: Finalizar sistema de eventos, crear reacciones de los habitantes, crear materiales y empezar con el Niagara System.

V4: Terminar todo lo visual e integrar.

## Plataforma y Requisitos
Se hará para PC y se necesitará Windows 11.

## Elección de Engine
Se usará Unreal Engine como motor por los recursos que tiene como Niagara System y poder aprender más sobre el motor.