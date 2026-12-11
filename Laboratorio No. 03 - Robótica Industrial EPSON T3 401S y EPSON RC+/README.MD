# Laboratorio No. 03 — Análisis y Operación del Manipulador EPSON T3-401S

Repositorio del **Laboratorio No. 03: Robótica Industrial — Análisis y Operación del Manipulador EPSON T3-401S** (Universidad Nacional de Colombia, Robótica 2026-II). En esta práctica se analiza el manipulador SCARA **EPSON T3-401S** frente al **Yaskawa Motoman MH6** y al **ABB IRB140**, se revisan configuraciones iniciales, movimientos manuales, niveles de velocidad y tipos de trayectoria en **EPSON RC+ 7.0**, se diseña un gripper neumático por vacío controlado por E/S digitales y se implementa una rutina alternada para dos huevos en una cubeta de `6 × 5` (30 posiciones) siguiendo el movimiento del caballo en el ajedrez.

## Tabla de contenido
1. [Cuadro comparativo EPSON T3-401S, Motoman MH6 y ABB IRB140](#1--cuadro-comparativo-epson-t3-401s-motoman-mh6-y-abb-irb140)
2. [Configuraciones iniciales y posición Home](#2--configuraciones-iniciales-y-posición-home)
3. [Movimientos manuales (articulaciones, cartesianos, traslación y rotación)](#3--movimientos-manuales-articulaciones-cartesianos-traslación-y-rotación)
4. [Niveles de velocidad para movimientos manuales](#4--niveles-de-velocidad-para-movimientos-manuales)
5. [EPSON RC+ 7.0: funcionalidades, comunicación y tipos de trayectoria](#5--epson-rc-70-funcionalidades-comunicación-y-tipos-de-trayectoria)
6. [Comparación entre EPSON RC+ 7.0, RoboDK y RobotStudio](#6--comparación-entre-epson-rc-70-robodk-y-robotstudio)
7. [Diseño del gripper neumático por vacío y E/S digitales](#7--diseño-del-gripper-neumático-por-vacío-y-es-digitales)
8. [Diagrama de flujo de la rutina (patrón de caballo en cubeta 6x5)](#8--diagrama-de-flujo-de-la-rutina-patrón-de-caballo-en-cubeta-6x5)
9. [Plano de planta](#9--plano-de-planta)
10. [Código de la rutina, anexos y videos](#10--código-de-la-rutina-anexos-y-videos)

---

## 1.- Cuadro comparativo EPSON T3-401S, Motoman MH6 y ABB IRB140

Comparación de capacidades técnicas y aplicaciones entre el manipulador SCARA **EPSON T3-401S** y los manipuladores articulados de 6 GDL **Yaskawa Motoman MH6** y **ABB IRB140**. *(Completa o ajusta los valores de catálogo del T3-401S según la ficha técnica del laboratorio).*

| Característica | EPSON T3-401S | Yaskawa Motoman MH6 | ABB IRB 140 |
| --- | --- | --- | --- |
| Tipo / configuración | SCARA (4 GDL: 3 rotacionales + 1 prismático/Z) | Articulado antropomórfico, 6 GDL | Articulado antropomórfico, 6 GDL |
| Carga máxima | ≈ 3 kg *(verificar ficha)* | 6 kg | 6 kg |
| Alcance máximo | *Completar según documentación* | ≈ 1422 mm | ≈ 810 mm |
| Repetibilidad | *Completar según documentación* | ≈ ±0.08 mm | ≈ ±0.03 mm |
| Velocidades / rangos articulares | *Completar según documentación* | S/L/U/R/B/T *(ver ficha)* | Ejes 1–6 *(ver ficha)* |
| Controlador / software | Controlador EPSON / EPSON RC+ 7.0 (SPEL+) | DX100 / DX200 / YRC1000 | IRC5 / RobotStudio (RAPID) |
| Aplicaciones típicas | Pick & place rápido, ensamble de precisión, manipulación en plano horizontal | Manipulación, soldadura, ensamble, paletizado ligero | Ensamble, pick & place, empaque, espacios reducidos |

**Observaciones**
- El **EPSON T3-401S** es un manipulador tipo SCARA orientado a operaciones rápidas en el plano horizontal con desplazamiento vertical en Z y rotación terminal, ideal para tareas de *pick & place* sobre una cubeta de `6 × 5`.
- A diferencia de los robots antropomórficos de 6 GDL (Motoman MH6 y ABB IRB140), el T3-401S no posee orientación libre de muñeca en pitch/roll, lo que simplifica la cinemática en planos paralelos al base y exige un diseño adecuado del efector final.

---

## 2.- Configuraciones iniciales y posición Home

Describe aquí las configuraciones iniciales del **EPSON T3-401S**, cómo se define y verifica la posición de **Home** (por ejemplo, mediante pulsos de encoder / *Robot Manager* / *Jog & Teach* en EPSON RC+ 7.0), su propósito frente a la operación segura y los valores registrados de cada articulación.

| Articulación | Posición Home (ej. pulsos / ° / mm) | Observaciones |
| --- | --- | --- |
| Eje 1 (J1) | *Completar valor* | *Rotación brazo 1* |
| Eje 2 (J2) | *Completar valor* | *Rotación antebrazo* |
| Eje 3 (Z) | *Completar valor* | *Desplazamiento vertical* |
| Eje 4 (U) | *Completar valor* | *Rotación del eje Z / herramienta* |

<p align="center">
  <img src="imagenes/home_t3_401s.jpeg" alt="Configuración Home EPSON T3-401S" width="360">
</p>

---

## 3.- Movimientos manuales (articulaciones, cartesianos, traslación y rotación)

1. **Condiciones previas y seguridad**: verificar área libre, modo de operación/potencia segura (*Low Power* al hacer *jogging*) y conexión activa con el controlador.
2. **Movimiento por articulaciones (*Joint*)**: seleccionar el modo articular y usar los controles `+` / `-` de cada eje para mover las articulaciones de forma independiente.
3. **Cambio a modo cartesiano (*World / Tool / Local*)**: cambiar el sistema de coordenadas de *Joint* a cartesiano desde el panel de *Jog & Teach* (o control correspondiente).
4. **Traslaciones y rotaciones en X, Y, Z (y U)**: ejecutar traslaciones a lo largo de los ejes `X`, `Y`, `Z` y rotaciones sobre el eje vertical/herramienta (`U` en configuración SCARA), indicando los botones o teclas empleados y el tipo de paso (*Continuous* o distancia incremental).

---

## 4.- Niveles de velocidad para movimientos manuales

Detalla los niveles de velocidad disponibles para el movimiento manual en **EPSON RC+ 7.0** (por ejemplo, *Low* y *High* en el selector de velocidad del *Jog & Teach* o ajustes de velocidad/aceleración de *jog*):

- **Niveles disponibles**: describir cada nivel y sus parámetros asociados de velocidad/aceleración en modo manual.
- **Cómo cambiar entre niveles**: indicar dónde se selecciona o alterna el nivel de velocidad en la interfaz de EPSON RC+ 7.0.
- **Cómo identificar el nivel establecido en pantalla**: explicar los indicadores visuales o etiquetas mostradas en la interfaz del software/controlador.

---

## 5.- EPSON RC+ 7.0: funcionalidades, comunicación y tipos de trayectoria

- **Principales funcionalidades**: entorno de desarrollo de proyectos en Windows, programación en **SPEL+** (multitarea, control de movimiento, E/S, comunicaciones), *Robot Manager* (*Jog & Teach*, calibración, E/S), simulación y monitoreo.
- **Cómo mueve el manipulador**: interpreta las instrucciones de movimiento y parámetros cinemáticos/dinámicos en **SPEL+** y coordina los ejes del controlador del robot para ejecutar trayectorias y secuencias de E/S.
- **Comunicación con el manipulador**: conexión del PC con el controlador del robot mediante **USB** (o Ethernet según configuración), permitiendo enviar programas, monitorear estados, leer/escribir E/S y operar el manipulador.
- **Tipos de trayectorias en EPSON RC+ 7.0**: resume y contrasta las instrucciones de movimiento disponibles en SPEL+ (por ejemplo, movimiento punto a punto con arco `Jump` / `Go`, interpolación lineal `Move`, interpolación circular `Arc` / `Arc3`, etc., y sus parámetros como velocidad, aceleración o altura de salto).

---

## 6.- Comparación entre EPSON RC+ 7.0, RoboDK y RobotStudio

| Aspecto | EPSON RC+ 7.0 | RoboDK | RobotStudio |
| --- | --- | --- | --- |
| Enfoque / fabricante | Entorno oficial de EPSON para controladores y robots EPSON | Simulación y programación *offline* multimarca | Entorno oficial de ABB (controlador virtual RobotWare) |
| Lenguaje principal | SPEL+ | API Python, C#, MATLAB y postprocesadores | RAPID |
| Simulación y ejecución | Integración directa con el controlador EPSON (USB/red) y simulación del entorno | Simulación 3D, cinemática, colisiones y control remoto vía *drivers* | Simulación de alta fidelidad con controlador virtual ABB |
| Ventajas | Control nativo completo, manejo directo de E/S y parámetros EPSON | Versatilidad multimarca, scripting rápido en Python | Alta fidelidad de controlador y lógica ABB |
| Limitaciones | Exclusivo del ecosistema EPSON | Diferencias posibles de tiempos/instrucciones frente al controlador nativo | Exclusivo de robots ABB; mayor consumo de recursos |

---

## 7.- Diseño del gripper neumático por vacío y E/S digitales

Describe el diseño del gripper neumático por vacío para manipular los huevos de forma segura y estable sin romperlos:

- **Componentes utilizados**: ventosa (material/geometría adecuada para superficie curva y frágil del huevo), generador de vacío/eyector o bomba de vacío, válvula(s) solenoide(s) (sujeción/vacío y liberación/soplado o venteo), regulador/manómetro, tuberías y racores.
- **Configuración de E/S digitales**: indicar qué salidas digitales (`DO_xx`) y/o entradas digitales (`DI_xx`, por ejemplo sensor de vacío/presión) se usan en EPSON RC+ 7.0, su lógica activa (`On` / `Off`) y los tiempos de espera (`Wait`) para asegurar agarre y suelta suaves.
- **Diagrama esquemático**:

```mermaid
flowchart LR
    FA["Fuente de aire / Vacío"] --> RG["Regulador / Filtro"]
    RG --> VS["Válvula Solenoide<br/>(controlada por DO_09)"]
    VS --> VT["Ventosa sobre huevo"]
    CT["Controlador EPSON T3-401S<br/>(E/S digitales)"] -- "Señal DO_09 (On/Off)" --> VS
    VT -. "Sensor de vacío / presión (DI opcional)" .-> CT
```

---

## 8.- Diagrama de flujo de la rutina patrón de caballo en cubeta 6x5

```mermaid
flowchart TD
    A(["Inicio: Function main"]) --> B["Motor On<br/>Power High"]
    B --> C["Accel 50, 50<br/>Speed 50"]
    C --> D["Definir Pallet 1:<br/>Origen, PuntoX, PuntoY<br/>6 columnas x 5 filas"]
    D --> E[["Call CargarRutas"]]
    E --> F["Off DO_09<br/>Vacío apagado"]
    F --> G["Home"]
    G --> H["i = 1"]
    H --> I{"i ≤ 29 ?"}

    I -- Sí --> J[["Call MoverHuevo<br/>RutaA(i) → RutaA(i+1)"]]
    J --> K[["Call MoverHuevo<br/>RutaB(i) → RutaB(i+1)"]]
    K --> L["i = i + 1"]
    L --> I

    I -- No --> M["Off DO_09<br/>Vacío apagado"]
    M --> N["Home"]
    N --> O(["Fin"])

    subgraph MH ["Function MoverHuevo (desde, hasta)"]
        direction TB
        P(["Entrada: desde, hasta"]) --> Q["Jump Pallet(1, desde)"]
        Q --> R["On DO_09<br/>Succiona huevo"]
        R --> S["Wait 0.5 s"]
        S --> T["Jump Pallet(1, hasta)"]
        T --> U["Off DO_09<br/>Suelta huevo"]
        U --> V["Wait 0.5 s"]
        V --> W(["Fend: retorno"])
    end

    subgraph CR ["Function CargarRutas"]
        direction TB
        X(["Inicio"]) --> Y["Cargar RutaA(1..30)<br/>Recorrido del huevo A<br/>1, 14, 25, 21, ... , 23"]
        Y --> Z["Cargar RutaB(1..30)<br/>Recorrido del huevo B<br/>30, 17, 6, 10, ... , 8"]
        Z --> AA(["Fend: retorno"])
    end

    J -.-> P
    E -.-> X
```

---

## 9.- Plano de planta

![Plano de planta](<Imágenes/Plano de planta.PNG>)

---

## 10.- Código de la rutina, anexos y videos

El código se encuentra en la [siguiente carpeta](Codigo) .

---
