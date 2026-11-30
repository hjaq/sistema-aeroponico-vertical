# Sistema Aeropónico Vertical (SAV)

Sistema de monitoreo y control automatizado con **ESP32** para un cultivo aeropónico vertical de lechuga en 12 torres de PVC, con una aplicación web para el personal técnico agrícola.

> Proyecto personal de **Hobi Jhunior Arotoma Quilca**. Lo diseñé y desarrollé a la medida de un cultivo real en Ayacucho (Perú) y lo sigo mejorando por mi cuenta.

**▶ [Probar la demo en línea](https://hjaq.github.io/sistema-aeroponico-vertical/)**

![Pantalla de monitoreo](docs/capturas/monitoreo.png)

## Qué hace

- Mide 7 variables del cultivo: temperatura y humedad del aire, luz diaria (DLI), nivel del depósito, conductividad (CE), pH y temperatura de la solución.
- Mide la humedad dentro de cada una de las 12 torres para saber si sus 2 nebulizadores están echando niebla.
- Controla la nebulización por ciclos de día y de noche, y dosifica los concentrados A y B y el corrector de pH con tiempo de mezcla.
- Avisa de heladas, de la falta o el exceso de luz, del nivel bajo del depósito, de una torre sin niebla y de los sensores que no responden.
- Sigue controlando el cultivo aunque se caiga el internet: la lógica vive en el ESP32.
- Usa parámetros de cultivo (lechuga, albahaca, espinaca, perejil y fresa) que se pueden crear, editar y eliminar.
- Tiene dos perfiles: el administrador opera y configura; el técnico agrícola solo consulta.

## Demostración

Ábrela en línea en **https://hjaq.github.io/sistema-aeroponico-vertical/** o abre `index.html` en el navegador. Funciona sin instalar nada y con **datos simulados**: el reloj del cultivo va 30 veces más rápido para que se vean los ciclos. En **Configuración → Probar situaciones** puedes provocar una helada, vaciar el depósito, tapar los nebulizadores de una torre o cortar el WiFi.

La app tiene 4 secciones: **Monitoreo** (con la vista de las torres), **Historial**, **Control** y **Configuración** (parámetros de cultivo, sesión y apariencia).

| Monitoreo | Torres | Historial | Control | Configuración |
|---|---|---|---|---|
| ![](docs/capturas/monitoreo.png) | ![](docs/capturas/torres.png) | ![](docs/capturas/historial.png) | ![](docs/capturas/control.png) | ![](docs/capturas/recetas.png) |

## Arquitectura

ESP32 (sensores y relés) ⇄ Firebase Realtime Database ⇄ aplicación web. La web nunca habla directamente con el ESP32: ambos se comunican a través de Firebase.

![Diagrama de conexiones](docs/diagramas/conexiones-hardware.png)

| Función | Componente |
|---|---|
| Microcontrolador | ESP32-DevKitC V4 (WROOM-32E) |
| Temperatura y humedad del aire | DHT22 |
| Temperatura de la solución | DS18B20 sumergible |
| pH | Módulo PH-4502C con sonda E-201-C, a través de un ADS1115 |
| Conductividad | Sensor TDS analógico V1.0, a través del ADS1115 |
| Nivel del depósito | A02YYUW (ultrasónico, UART) |
| Luz | BH1750 |
| Humedad de raíces | 12 sensores XY-MD01 (SHT20) en un bus RS485 con Modbus RTU, uno por torre |
| Actuadores | Módulo de 8 relés, contactor para la bomba de 0,5 HP y 4 bombas peristálticas de 12 V |
| Alimentación | Mean Well LRS-50-12 y reductor LM2596 a 5 V |

## Casos de uso

![Diagrama de casos de uso](docs/diagramas/casos-de-uso.png)

## Estructura

```
index.html                       Aplicación web (demostración con datos simulados)
docs/capturas/                   Capturas de la aplicación
docs/diagramas/                  Diagramas de casos de uso y de conexiones
firmware/sistema_aeroponico/     Código del ESP32 (Arduino IDE)
```

Las instrucciones para compilar y calibrar el firmware están en [firmware/README.md](firmware/README.md).

## Tecnologías

HTML, CSS y JavaScript sin dependencias · ESP32 con el núcleo Arduino · Firebase (Realtime Database y Authentication).

## Autor

**Hobi Jhunior Arotoma Quilca** · Egresado de Ingeniería de Sistemas (UNSCH) · [LinkedIn](https://www.linkedin.com/in/hobiarot)
