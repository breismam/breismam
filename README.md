<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/bb612f08-b16d-47f8-b29b-525829a4a0e4" />
# Electrónica que se alimenta y se inspira en la naturaleza

Trabajo en la intersección de **bioelectroquímica, instrumentación, sistemas embebidos e IoT**. Este perfil muestra lo que construyo y cómo lo construyo.

---

## En qué estoy trabajando

### BioHarvest: energía desde plantas para nodos IoT

Cosecha de energía a partir de la interacción electroquímica entre una planta y el suelo, usando electrodos biocompatibles. El reto es que la fuente entrega muy poca potencia y con alta impedancia, así que todo el sistema se diseña alrededor de ese límite.

```
 Electrodos            Cosechador             Almacenamiento        Nodo
 biocompatibles        de ultrabaja           y regulación          embebido
 (planta-suelo)        potencia                                     + sensores
 ┌───────────┐        ┌──────────────┐       ┌───────────────┐     ┌──────────────┐
 │  Ánodo    │──mV───▶│  Elevador /  │──────▶│ Supercap. /   │────▶│ MCU bajo     │
 │  Cátodo   │  µW    │  gestión MPPT│       │ regulador LDO │     │ consumo      │
 └───────────┘        └──────────────┘       └───────────────┘     │ + radio      │
       │                                                           └──────────────┘
       └──── Caracterización: curvas de polarización y EIS ────▶ modelo del electrodo
```

- Caracterización electroquímica y espectroscopía de impedancia (EIS) para comparar materiales de electrodo.
- Diseño del front-end y de la gestión de energía para operar con duty cycle muy bajo.
- Validación experimental del nodo alimentado solo por la planta.

### BioSwarm-Sense: sensores que se coordinan como un enjambre

Red distribuida de sensores capacitivos para detectar metales pesados en ríos amazónicos, inspirada en inteligencia colectiva. Presentada en el Ideatón Oxford TIDE Centre - CAF 2026.

```
   Nodo ──┐
   Nodo ──┼──▶ Pasarela ──▶ Nube / análisis ──▶ Mapa de calidad del agua
   Nodo ──┤       ▲
   Nodo ──┘       └── los nodos se reparten la tarea de medir según energía y contexto
```

- Sensado capacitivo de bajo costo y bajo consumo.
- Operación autónoma en campo y comunicación inalámbrica de largo alcance.
- Coordinación descentralizada entre nodos en lugar de un control central.

### Marcha tolerante a fallas en robots con patas

Reconfiguración de la marcha cuando una pata falla, con el algoritmo de luciérnagas (Firefly Algorithm) como optimizador. Trabajo en curso hacia publicación.

---

## Repositorios

| Repositorio | Qué contiene |
|:--|:--|
| **Proteus IoT Projects** | Simulaciones y ejemplos de sistemas IoT: microcontrolador, sensores y comunicaciones, listos para abrir y simular. |
| **Medical Assistant Colombia** | Herramientas digitales para la gestión y el acceso a servicios de salud mediante automatización. |
| **Apps Android (Kotlin)** | Aplicaciones nativas, incluyendo marketplaces y apps de comercio local. |

---

## Con qué lo hago

| Capa | Herramientas |
|:--|:--|
| Hardware embebido | STM32, ESP32, FPGA con VHDL, LVGL |
| Firmware y software | C, C++, Python, Kotlin, C#, JavaScript, Assembly |
| Simulación y diseño | LTspice, NGSpice, Proteus, KiCad, ANSYS |
| Medición | Instrumentación electroquímica, adquisición de datos, EIS |
| Algoritmos | Machine learning, aprendizaje por refuerzo, optimización metaheurística |

---

## Contacto

GitHub: [github.com/breismam](https://github.com/breismam)
