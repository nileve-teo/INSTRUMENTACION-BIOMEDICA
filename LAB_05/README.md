# Laboratorio N.° 5 — Detección de activación por umbral con histéresis

**Curso:** Instrumentación Biomédica I — UNMSM (Escuela Profesional de Ingeniería Biomédica)  
**Docente:** Dra. María Elisia Armas Alvarado  
**Placa de reproducción:** ESP32 DevKit V1 (salida DAC en `GPIO25`, alimentación `3V3` y `GND`)  
**Amplificador operacional:** `TL084N` (alimentación dual `±9 V` con referencia común `GND`)  
**Instrumentación:** Osciloscopios digitales (`Tektronix TDS3032B` y `GW Instek GDS-2102A`) y multímetro digital True RMS (`Fluke 119`)

---

## 1. Descripción general

Este laboratorio evalúa la detección de activación muscular a partir de la envolvente de una señal electromiográfica de superficie (`sEMG`) reproducida cíclicamente mediante un microcontrolador **ESP32 DevKit V1** (`Lab5_reproduccion` y `sEMG_LAB05.ipynb`, con tramos de `50 s` —reposo, cierre de mano y extensión del índice— y ciclo de `150 s`).

En el montaje físico se trabajó con una referencia inicial calculada de `VREF = 0,566 V` (a partir de `0,266 V` en reposo y `0,866 V` en extensión del índice) y un ajuste fino experimental de `VREF = 0,572 V`, además de comparar frente al cuaderno de simulación en Google Colab (`VREF = 0,5370 V`):

- **Etapa A (Señal de entrada y umbral):** observación de la envolvente en `GPIO25` y calibración de `VREF` mediante un potenciómetro lineal de `10 kΩ` entre `3V3` y `GND` medido con multímetro en `V DC`.
- **Etapa B (Comparador sin histéresis):** comparación frente a un único umbral `VREF`, donde las fluctuaciones alrededor del umbral provocan conmutaciones múltiples (*chattering*).
- **Etapa C (Disparador de Schmitt / con histéresis):** incorporación de realimentación positiva (`R1` formado por dos resistencias de `10 kΩ` en serie, medidos `9,79 kΩ` y `9,74 kΩ` / `19,53 kΩ` total, y `RF = 1 MΩ` nominal / `1,209 MΩ` medido; saturaciones medidas `+7,20 V` y `-8,90 V`) para obtener transiciones más estables entre encendido y apagado.

---

## 2. Archivos, simulación y documento del informe

- `Lab5_reproduccion/`: firmware para ESP32 en Arduino IDE (`Lab5_reproduccion.ino` y cabecera `semg.h`) para reproducir la envolvente `sEMG` por el DAC (`GPIO25`).
- `sEMG_LAB05.ipynb`: cuaderno local de procesamiento y análisis de la señal `sEMG`.
- **Simulación en Google Colab:** [Abrir cuaderno en Google Colab](https://colab.research.google.com/drive/1yoqPpPhrLMSvO_TDpkaR6iw3KA9BPA-q?usp=sharing)
- **Informe de laboratorio:** [Ver informe en Google Docs](https://docs.google.com/document/d/1o5V1hj5ktrcAfNKfRmQbTr21xfJH8Zff/edit?usp=sharing&ouid=102070209439496936534&rtpof=true&sd=true)
- `README.md`: documentación del laboratorio, materiales, capturas y registros de evidencia.

---

## 3. Materiales y equipos

| Componente / equipo | Cantidad | Marca / modelo u observación |
| :--- | :---: | :--- |
| ESP32 | 1 | ESP32 DevKit V1 (`GPIO25`, `3V3`, `GND`) |
| OP-AMP | 1 | `TL084N` usado como comparador/Schmitt; op-amps 2, 3 y 4 como seguidores a `GND` |
| Potenciómetro | 1 | `10 kΩ` lineal, divisor de tensión entre `3V3` y `GND` para fijar `VREF` |
| Diodo de protección | 1 | Rectificador `1N4148` en serie con el LED para tensión inversa |
| LED indicador | 1 | LED rojo como actuador visual de salida |
| Resistencias | 4 | `1 kΩ` (limitadora para LED), dos de `10 kΩ` en serie para `R1` (`9,79 kΩ` + `9,74 kΩ` medidos) y `1 MΩ` para `RF` (`1,209 MΩ` medido) |
| Condensadores | 2 | Cerámicos de `100 nF` (código `104`) para desacoplo entre `±9 V` y `GND` |
| Fuente DC | 1 | Fuente dual configurada en `+9 V`, `-9 V` y referencia común `GND` |
| Osciloscopio digital | 2 | `GW Instek GDS-2102A` (`100 MHz`, `2 GS/s`, `2 canales (DC)`) y `Tektronix TDS3032B` |
| Multímetro digital | 1 | `Fluke 119 True RMS`, escala `V DC` para calibrar `VREF` y medir componentes |
| Protoboard y cables | 2 | (2) Protoboard estándar, (1) cable USB de datos y cables *jumper* Dupont / cocodrilo |

---

## 4. Evidencias: simulación, capturas y videos

### Gráficas de simulación (Google Colab)

<img width="3400" height="1800" alt="ETAPA_B_ESTADOS_LED" src="https://github.com/user-attachments/assets/9de17a55-2175-41b2-88ea-2f4126a053b7" />
<img width="3400" height="1800" alt="ETAPA_C_ESTADOS_LED" src="https://github.com/user-attachments/assets/55e1c7d1-a043-4f51-8a44-ee8eb919d95e" />

### Registros fotográficos adicionales y repetición experimental

Debido a un inconveniente en el osciloscopio durante la primera sesión de laboratorio (sin visualización en pantalla, aunque con parpadeo de conmutaciones visible en el protoboard), se realizaron pruebas adicionales para registrar las señales:

- **Parpadeo en protoboard (incidencia inicial):** [Ver álbum en Google Photos](https://photos.app.goo.gl/93C54F8pyTgyhz2S8)
- **Etapa B — Primer tramo de conmutaciones:**

<img width="4080" height="1884" alt="20261201_160756" src="https://github.com/user-attachments/assets/6df8e92f-d715-4436-bf56-7cff43c152ff" />

- **Etapa B — Segundo tramo de conmutaciones:**

<img width="4080" height="1884" alt="20261201_160825" src="https://github.com/user-attachments/assets/894f3c60-36dc-4f7d-bfff-d3ccfa41b737" />

- **Etapa C — Estado activo y resto de fotografías/capturas:**
  
<img width="4080" height="1884" alt="20261201_162052" src="https://github.com/user-attachments/assets/b7d33240-a128-4d3e-80b8-147a394824aa" />
[Ver álbum completo en Google Photos](https://photos.app.goo.gl/SvsJK4euE6xguT8f6)

### Evidencias en video (sin histéresis vs. con histéresis)

Dado que cada grabación supera los 2 minutos, los registros se enlazan en YouTube Shorts para evitar archivos pesados en el repositorio:

- **Sin histéresis (Etapa B):** [Ver video sin histéresis en YouTube Shorts](https://youtube.com/shorts/JqdNlR6Tk2s?si=s2IA8v5U77G8JmU0)
- **Con histéresis (Etapa C):** [Ver video con histéresis en YouTube Shorts](https://youtube.com/shorts/kxp9U9DpbDA?si=kyjyasR5GmlaL-bY)

---

## 5. Referencias

- Sedra, A. S., & Smith, K. C. (2015). *Microelectronic Circuits* (7.ª ed.). Oxford University Press.
- Hojas de datos y manuales de los componentes e instrumentos utilizados (`TL084`, `LM393` / `LM311`, `ESP32`, `Tektronix TDS3032B`, `GW Instek GDS-2102A`, `Fluke 119`).
