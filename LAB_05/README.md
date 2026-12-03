# Laboratorio N.° 5 — Detección de activación por umbral con histéresis

**Curso:** Instrumentación Biomédica I — UNMSM  
**Placa de reproducción:** ESP32 DevKit V1 (salida DAC en `GPIO25`, alimentación `3V3` y `GND`)  
**Amplificador operacional:** `TL084N` (alimentación dual `±9 V` con referencia común `GND`)  
**Instrumentación:** Osciloscopios digitales (`Tektronix TDS3032B` y `GW Instek GDS-2102A`) y multímetro digital True RMS (`Fluke 119`)

---

## 1. Descripción general

Este laboratorio evalúa la detección de activación muscular a partir de la envolvente de una señal electromiográfica de superficie (`sEMG`) reproducida cíclicamente mediante un microcontrolador **ESP32 DevKit V1** (`Lab5_reproduccion` y `sEMG_LAB05.ipynb`, con tramos de `50 s` —reposo, cierre de mano y extensión del índice— y ciclo de `150 s`).

Se comparan dos etapas con el `TL084N`:
- **Etapa A (Señal de entrada y umbral):** observación de la envolvente en `GPIO25` y calibración de `VREF` mediante un potenciómetro lineal de `10 kΩ` entre `3V3` y `GND` medido con multímetro en `V DC`.
- **Etapa B (Comparador sin histéresis):** comparación frente a un único umbral `VREF`, donde las fluctuaciones alrededor del umbral provocan conmutaciones múltiples (*chattering*).
- **Etapa C (Disparador de Schmitt / con histéresis):** incorporación de realimentación positiva (`R1` y `RF`) para obtener conmutaciones limpias entre encendido y apagado.

---

## 2. Archivos en `LAB_05`

- `Lab5_reproduccion/`: firmware para ESP32 en Arduino IDE (`Lab5_reproduccion.ino` y cabecera `semg.h`) para reproducir la envolvente `sEMG` por el DAC (`GPIO25`).
- `sEMG_LAB05.ipynb`: cuaderno de procesamiento/análisis de la señal `sEMG`.
- `README.md`: documentación del laboratorio, materiales y registros de evidencia.

---

## 3. Materiales y equipos

| Componente / equipo | Cantidad | Marca / modelo u observación |
| :--- | :---: | :--- |
| ESP32 | 1 | ESP32 DevKit V1 |
| OP-AMP | 1 | `TL084N` usado como comparador/Schmitt; op-amps 2, 3 y 4 como seguidores a `GND` |
| Potenciómetro | 1 | `10 kΩ` lineal, divisor de tensión entre `3V3` y `GND` para fijar `VREF` |
| Diodos | 2 | 1 rectificador `1N4148` y 1 LED indicador (rojo) |
| Resistencias | 4 | `1 kΩ` (limitadora para LED), `10 kΩ` (`R1`) y `1 MΩ` (`RF`) |
| Condensadores | 2 | Cerámicos de `100 nF` (código `104`) para desacoplo entre `±9 V` y `GND` |
| Fuente DC | 1 | Fuente dual configurada en `+9 V`, `-9 V` y referencia común `GND` |
| Osciloscopio digital | 2 | `GW Instek GDS-2102A` (`100 MHz`, `2 GS/s`, `2 canales (DC)`) y `Tektronix TDS3032B` |
| Multímetro digital | 1 | `Fluke 119 True RMS`, escala `V DC` para calibrar `VREF` |
| Protoboard y cables | 2 | (2) Protoboard estándar, (1) cable USB de datos y cables *jumper* Dupont / cocodrilo |

---

## 4. Evidencias en video (sin histéresis vs. con histéresis)

Dado que cada grabación supera los 2 minutos, los registros completos se enlazan externamente para evitar archivos pesados en el repositorio:

- **Sin histéresis (Etapa B):** [Ver video sin histéresis en Google Photos](https://photos.google.com/photo/AF1QipNhXmX9cuZt9UMQL5XBaXOGMkwzwAe8NuF2N3L8)
- **Con histéresis (Etapa C):** [Ver video con histéresis en Google Photos](https://photos.google.com/photo/AF1QipODUX6ObmrnYzspfLrtxO4q4bTtqK8P5dfYFdJr)

---

## 5. Referencias

- Sedra, A. S., & Smith, K. C. (2015). *Microelectronic Circuits* (7.ª ed.). Oxford University Press.
- Hojas de datos de los componentes e instrumentos utilizados (`TL084`, `LM393` / `LM311`, `Tektronix TDS3032B`, `GW Instek GDS-2102A`, `Fluke 119`).
