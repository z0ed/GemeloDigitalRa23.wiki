

**Curso:** Automatización y Control de Procesos  **Estudiante(s):** _[nombres]_
**Fecha:** Noviembre 2026  **Universidad:** Universidad de La Sabana

> **Resumen.** Se construyó el gemelo digital del sistema de monitoreo de nivel de un tanque químico desarrollado en RA2.2. El **activo físico** (pulsadores y LEDs sobre un protoboard con un Arduino UNO) y el **activo virtual** (programa Ladder y HMI en CODESYS) se conectan mediante **Modbus RTU**. Un puente en Python enlaza CODESYS con la plataforma IoT **Ubidots** a través de **OPC UA** y **HTTPS**, de modo que el estado del tanque se publica en la nube y también puede modificarse desde ella. Los tres entornos (protoboard, HMI y Ubidots) permanecen sincronizados en ambas direcciones.

---

## Tabla de contenido

1. [Planteamiento del problema](#1-planteamiento-del-problema)
2. [Arquitectura del gemelo digital](#2-arquitectura-del-gemelo-digital)
3. [Fase de diseño](#3-fase-de-diseño)
4. [Fase de implementación](#4-fase-de-implementación)
5. [Fase de validación](#5-fase-de-validación)
6. [Problemas encontrados y soluciones](#6-problemas-encontrados-y-soluciones)
7. [Conclusiones](#7-conclusiones)
8. [Referencias](#8-referencias)

---

## 1. Planteamiento del problema

¿Cómo puede un gemelo digital mejorar el monitoreo y la operación de un tanque de líquido químico, permitiendo supervisarlo y actuar sobre él tanto en planta como de forma remota?

En RA2.2 se diseñó la lógica combinacional que detecta el estado del tanque a partir de tres sensores de nivel, se validó en CODESYS y se implementó en hardware con OpenPLC. En RA2.3 se exige que ambos activos dejen de ser independientes:

| # | Requisito de la actividad | Cómo se cumple |
|---|---|---|
| 1 | Usar el activo físico de RA2.3 | Protoboard con 3 pulsadores (sensores) y 5 LEDs (indicadores) + Arduino UNO |
| 2 | Usar el activo virtual de RA2.3 | Programa Ladder y HMI en CODESYS V3.5 SP22 |
| 3 | Conectar ambos activos vía Arduino por Modbus | Arduino como esclavo **Modbus RTU** por USB; CODESYS como maestro |
| 4 | Publicar el estado del tanque en una plataforma IoT | Puente Python publica sensores, indicadores y estado en **Ubidots** |
| 5 | Modificar el estado desde la plataforma IoT | Interruptores del dashboard de Ubidots escriben en CODESYS vía **OPC UA** |

---

## 2. Arquitectura del gemelo digital

```mermaid
flowchart LR
    subgraph FISICO["Activo físico"]
        BTN["3 pulsadores<br/>B1 B2 B3"]
        LED["5 LEDs<br/>H1 a H5"]
        ARD["Arduino UNO R3<br/>esclavo Modbus RTU"]
        BTN --> ARD
        ARD --> LED
    end

    subgraph VIRTUAL["Activo virtual - PC"]
        PLC["CODESYS Control Win V3<br/>lógica Ladder"]
        HMI["HMI CODESYS<br/>interruptores y lámparas"]
        PY["Puente Python<br/>puente_tanque_ubidots.py"]
        HMI <--> PLC
    end

    subgraph NUBE["Plataforma IoT"]
        UBI["Ubidots STEM<br/>dispositivo tanque"]
        DASH["Dashboard<br/>switches e indicadores"]
        UBI <--> DASH
    end

    ARD <-->|"Modbus RTU<br/>USB COM7 19200 8N1"| PLC
    PLC <-->|"OPC UA<br/>opc.tcp://localhost:4840"| PY
    PY <-->|"HTTPS REST<br/>X-Auth-Token"| UBI
```

| Capa | Elemento | Función | Protocolo |
|---|---|---|---|
| Campo | Pulsadores y LEDs | Simulan los sensores de nivel y las alarmas luminosas | Señales digitales 5 V |
| Interfaz de E/S | Arduino UNO (CH340) | Lee pulsadores y enciende LEDs según órdenes del controlador | Modbus RTU (esclavo ID 1) |
| Control | CODESYS Control Win V3 x64 | Ejecuta la lógica del tanque y sincroniza las fuentes de mando | Modbus RTU (maestro) |
| Supervisión local | HMI CODESYS | Operación y visualización en planta | Interna |
| Integración | Puente Python | Traduce entre el controlador y la nube | OPC UA ↔ HTTPS |
| Nube | Ubidots STEM | Supervisión y mando remoto | REST API v1.6 / v2.0 |

---

## 3. Fase de diseño

### 3.1 Lógica de control (heredada de RA2.2)

Los sensores están a distintas alturas, por lo que si un sensor superior detecta líquido, los inferiores también deben detectarlo. Cualquier combinación que viole esta restricción física es un **fallo de sensor**.

| Variable CODESYS | Señal | Descripción |
|---|---|---|
| `MINIMUMFILL` | B1 | Sensor de nivel mínimo (inferior) |
| `MIDDLE` | B2 | Sensor de nivel correcto (medio) |
| `TOPOVERFLOW` | B3 | Sensor de rebose (superior) |
| `CORRECT` | H1 | Nivel correcto |
| `LOW` | H2 | Nivel bajo |
| `HIGH` | H3 | Desbordamiento |
| `EMPTY` | H4 | Tanque vacío |
| `ERROR` | H5 | Falla de sensor |

**Tabla de verdad**

| B3 | B2 | B1 | Estado | Salida activa | Código `estado` |
|:-:|:-:|:-:|---|---|:-:|
| 0 | 0 | 0 | Tanque vacío | H4 `EMPTY` | 0 |
| 0 | 0 | 1 | Nivel bajo | H2 `LOW` | 1 |
| 0 | 1 | 1 | Nivel correcto | H1 `CORRECT` | 2 |
| 1 | 1 | 1 | Desbordamiento | H3 `HIGH` | 3 |
| 0 | 1 | 0 | ❌ Imposible | H5 `ERROR` | 4 |
| 1 | 0 | 0 | ❌ Imposible | H5 `ERROR` | 4 |
| 1 | 1 | 0 | ❌ Imposible | H5 `ERROR` | 4 |
| 1 | 0 | 1 | ❌ Imposible | H5 `ERROR` | 4 |

**Ecuaciones booleanas**

- `EMPTY` = /B1 · /B2 · /B3
- `LOW` = B1 · /B2 · /B3
- `CORRECT` = B1 · B2 · /B3
- `HIGH` = B1 · B2 · B3
- `ERROR` = B3·/B2 + B2·/B1 + B3·/B1

El código numérico `estado` (0 a 4) se agregó en esta fase para representar el tanque con una sola variable en la nube.

```mermaid
stateDiagram-v2
    direction LR
    VACIO: EMPTY (0)
    BAJO: LOW (1)
    CORRECTO: CORRECT (2)
    DESBORDA: HIGH (3)
    ANOMALIA: ERROR (4)
    VACIO --> BAJO: llena hasta B1
    BAJO --> CORRECTO: llena hasta B2
    CORRECTO --> DESBORDA: llena hasta B3
    DESBORDA --> CORRECTO: vacía bajo B3
    CORRECTO --> BAJO: vacía bajo B2
    BAJO --> VACIO: vacía bajo B1
    BAJO --> ANOMALIA: combinación imposible
    CORRECTO --> ANOMALIA: combinación imposible
```

### 3.2 Diseño de las comunicaciones

**Mapa Modbus RTU** (Arduino = esclavo ID 1; CODESYS = maestro)

| Tipo Modbus | Dirección | Función | Pin Arduino | Variable CODESYS |
|---|:-:|---|:-:|---|
| Discrete Input | 0 | FC02 lectura | 2 | `B1_HW` |
| Discrete Input | 1 | FC02 lectura | 3 | `B2_HW` |
| Discrete Input | 2 | FC02 lectura | 4 | `B3_HW` |
| Coil | 0 | FC15 escritura | 8 | `CORRECT` (LED verde) |
| Coil | 1 | FC15 escritura | 9 | `LOW` (LED amarillo) |
| Coil | 2 | FC15 escritura | 10 | `HIGH` (LED rojo) |
| Coil | 3 | FC15 escritura | 11 | `EMPTY` (LED rojo) |
| Coil | 4 | FC15 escritura | 12 | `ERROR` (LED rojo) |

**Variables en Ubidots** (dispositivo `tanque`)

| Etiqueta Ubidots | Variable CODESYS | Sentido | Widget |
|---|---|---|---|
| `minimo` | `MINIMUMFILL` | ↔ bidireccional | Switch |
| `medio` | `MIDDLE` | ↔ bidireccional | Switch |
| `rebose` | `TOPOVERFLOW` | ↔ bidireccional | Switch |
| `vacio` | `EMPTY` | → solo publicación | Indicator |
| `bajo` | `LOW` | → solo publicación | Indicator |
| `correcto` | `CORRECT` | → solo publicación | Indicator |
| `desborda` | `HIGH` | → solo publicación | Indicator |
| `anomalia` | `ERROR` | → solo publicación | Indicator |
| `estado` | código 0–4 | → solo publicación | Metric + Line chart |

**¿Por qué un puente en PC y OPC UA?** El Arduino UNO no tiene conectividad WiFi y su único puerto serie (USB) queda dedicado a Modbus. Por eso la conexión a internet se hace desde el PC, que ya ejecuta CODESYS. CODESYS Control Win incluye un servidor **OPC UA** estándar, que permite leer y escribir variables del programa desde Python sin modificar la lógica.

### 3.3 Diseño de la sincronización bidireccional

Los tres sensores pueden ser modificados por **tres fuentes**: el pulsador físico, el interruptor del HMI y el switch de Ubidots. El reto de diseño es que en un PLC **cada variable debe tener un solo "dueño" que la escriba**:

- El I/O Mapping de Modbus copia el estado del pulsador a la variable **en cada ciclo**. Si se mapeara directo a `MINIMUMFILL`, sobrescribiría continuamente el valor puesto por el HMI o por Ubidots.
- El pulsador es **momentáneo** (TRUE solo mientras se presiona), mientras que el HMI y Ubidots son **interruptores** (mantienen su estado).

**Solución adoptada: pulsación como "toggle"** (equivalente a la luz de una escalera con dos interruptores):

1. Modbus escribe en variables propias (`B1_HW`, `B2_HW`, `B3_HW`), nunca en los sensores.
2. Un bloque `R_TRIG` detecta el **flanco de subida** de cada pulsador y genera un pulso de un solo ciclo (`P1`, `P2`, `P3`).
3. Un rung de toggle **invierte** el sensor cuando hay pulso y lo **mantiene** cuando no lo hay:
   `MINIMUMFILL := (P1 AND NOT MINIMUMFILL) OR (NOT P1 AND MINIMUMFILL)`

Así el HMI y Ubidots escriben directamente en `MINIMUMFILL`, el pulsador lo invierte, y todas las vistas muestran el mismo valor. Las salidas (`EMPTY`…`ERROR`) tienen un único dueño, la lógica Ladder, por lo que se publican sin conflicto.

**Sincronización con la nube.** El puente aplica la regla "gana el último cambio":

```mermaid
sequenceDiagram
    autonumber
    participant F as Pulsador físico
    participant P as CODESYS (PLC + HMI)
    participant B as Puente Python
    participant U as Ubidots

    Note over F,P: Dirección planta → nube
    F->>P: Modbus FC02: B1_HW = 1
    P->>P: R_TRIG + toggle: MINIMUMFILL = TRUE, LOW = TRUE
    P->>F: Modbus FC15: LED amarillo ON
    B->>P: OPC UA lectura (cada 2 s)
    B->>U: POST minimo = 1, bajo = 1, estado = 1

    Note over U,P: Dirección nube → planta
    U->>U: Usuario activa switch "medio"
    B->>U: GET último valor de minimo, medio, rebose
    B->>P: OPC UA escritura MIDDLE = TRUE
    P->>P: Ladder: CORRECT = TRUE
    P->>F: Modbus FC15: LED verde ON
    B->>U: POST correcto = 1, estado = 2
```

Para evitar "ecos" (que un valor recién publicado vuelva desde Ubidots y revierta el PLC), el puente ignora cambios de la nube en una variable durante 4 s después de publicarla. Además, agrupa todo en **un solo envío por ciclo** para respetar el límite de peticiones de la cuenta STEM.

---

## 4. Fase de implementación

### 4.1 Activo físico

**Componentes**

| Componente | Cantidad | Función |
|---|:-:|---|
| Arduino UNO R3 compatible (CH340) | 1 | Interfaz de E/S, esclavo Modbus |
| Protoboard de 400 puntos | 1 | Montaje |
| Pulsadores de 12 mm (blanco, amarillo, rojo) | 3 | Sensores B1, B2, B3 |
| LEDs (1 verde, 1 amarillo, 3 rojos) | 5 | Indicadores H1–H5 |
| Resistencias 220 Ω | 5 | Limitación de corriente de LEDs |
| Resistencias 10 kΩ | 3 | Pull-down de entradas |
| Cables jumper macho-macho | ~20 | Conexiones |
| Cable USB A-B | 1 | Alimentación y enlace Modbus |

**Esquema eléctrico**

- **Entradas (pull-down):** 5V → pulsador → pin Arduino, con resistencia de 10 kΩ desde ese mismo pin a GND. Sin presionar = 0, presionado = 1.
- **Salidas:** pin Arduino → LED (ánodo, pata larga) → LED (cátodo) → resistencia 220 Ω → GND.

<img width="336" height="465" alt="imagen" src="https://github.com/user-attachments/assets/177d10f1-b7c1-4983-b2b4-2ee5e2aacf43" />


**Cableado en el protoboard**

| Elemento | Conexión |
|---|---|
| Arduino 5V (cable naranja) | Riel + |
| Arduino GND (cable gris) | Riel − |
| LED H5 rojo | Pata larga con jumper a D12; pata corta → 220 Ω → riel − |
| LED H3 rojo | Pata larga con jumper a D10; pata corta → 220 Ω → riel − |
| LED H1 verde | Pata larga con jumper a D8; pata corta → 220 Ω → riel − |
| LED H2 amarillo | Pata larga con jumper a D9; pata corta → 220 Ω → riel − |
| LED H4 rojo | Pata larga con jumper a D11; pata corta → 220 Ω → riel − |
| Pulsador B1 (blanco) | Cruza el canal central; 5V en un lado; D2 y pull-down en la pata diagonal opuesta |
| Pulsador B2 (amarillo) | Igual que B1, con D3 |
| Pulsador B3 (rojo) | Igual que B1, con D4 |

Cada pulsador se cableó con 5V en una fila y con el pin del Arduino y la pull-down en la **pata diagonalmente opuesta**. Así funciona sin importar la orientación del pulsador. Las patas de cada LED van en **filas distintas**; si quedan en la misma fila, el LED queda en cortocircuito.

### 4.2 Firmware del Arduino (esclavo Modbus RTU)

El Arduino ya no contiene lógica: solo lee los pulsadores, responde al maestro y enciende los LEDs que este le ordena. Se usó la librería **ModbusRTUSlave** (C. M. Bulliner), instalada con todas sus dependencias (ModbusADU, ModbusRTUComm, ModbusSlaveLogic).

```cpp
#include <ModbusRTUSlave.h>

const uint8_t  SLAVE_ID = 1;
const uint32_t BAUD     = 19200;
const uint8_t NUM_DI = 3, NUM_COILS = 5;
const uint8_t pinesEntrada[NUM_DI]   = {2, 3, 4};           // B1, B2, B3
const uint8_t pinesSalida[NUM_COILS] = {8, 9, 10, 11, 12};  // H1..H5

bool discreteInputs[NUM_DI];
bool coils[NUM_COILS];
ModbusRTUSlave modbus(Serial);

void setup() {
  for (uint8_t i = 0; i < NUM_DI; i++) pinMode(pinesEntrada[i], INPUT);   // pull-down externo
  for (uint8_t i = 0; i < NUM_COILS; i++) { pinMode(pinesSalida[i], OUTPUT); digitalWrite(pinesSalida[i], LOW); }
  modbus.configureCoils(coils, NUM_COILS);
  modbus.configureDiscreteInputs(discreteInputs, NUM_DI);
  Serial.begin(BAUD);              // desde la v3 de la librería, Serial.begin va antes de modbus.begin
  modbus.begin(SLAVE_ID, BAUD);
}

void loop() {
  for (uint8_t i = 0; i < NUM_DI; i++) discreteInputs[i] = digitalRead(pinesEntrada[i]);
  modbus.poll();
  for (uint8_t i = 0; i < NUM_COILS; i++) digitalWrite(pinesSalida[i], coils[i] ? HIGH : LOW);
}
```

Carga: Arduino IDE → Placa *Arduino Uno* → Puerto *COM7* → Subir. Después se **cierra el IDE** para liberar el puerto. Este firmware reemplaza al de OpenPLC usado en RA2.2.

### 4.3 Programa CODESYS

**Variables de PLC_PRG**

```iecst
PROGRAM PLC_PRG
VAR
    MINIMUMFILL : BOOL;    (* Sensor nivel mínimo - B1 *)
    MIDDLE      : BOOL;    (* Sensor nivel medio - B2 *)
    TOPOVERFLOW : BOOL;    (* Sensor de rebose - B3 *)
    CORRECT     : BOOL;    (* H1 *)
    LOW         : BOOL;    (* H2 *)
    HIGH        : BOOL;    (* H3 *)
    EMPTY       : BOOL;    (* H4 *)
    ERROR       : BOOL;    (* H5 *)

    B1_HW, B2_HW, B3_HW : BOOL;      (* Pulsadores físicos, escritos por Modbus *)
    trigB1, trigB2, trigB3 : R_TRIG; (* Detección de flanco de subida *)
    P1, P2, P3 : BOOL;               (* Pulso de un ciclo por pulsación *)
END_VAR
```

**Programa Ladder (11 networks)**

| Network | Lógica | Salida |
|:-:|---|---|
| 1 | /MINIMUMFILL · /MIDDLE · /TOPOVERFLOW | `EMPTY` |
| 2 | MINIMUMFILL · /MIDDLE · /TOPOVERFLOW | `LOW` |
| 3 | MINIMUMFILL · MIDDLE · /TOPOVERFLOW | `CORRECT` |
| 4 | MINIMUMFILL · MIDDLE · TOPOVERFLOW | `HIGH` |
| 5 | TOPOVERFLOW·/MIDDLE + MIDDLE·/MINIMUMFILL + TOPOVERFLOW·/MINIMUMFILL | `ERROR` |
| 6 | `B1_HW` → R_TRIG `trigB1` (CLK → Q) | `P1` |
| 7 | P1·/MINIMUMFILL + /P1·MINIMUMFILL | `MINIMUMFILL` |
| 8 | `B2_HW` → R_TRIG `trigB2` | `P2` |
| 9 | P2·/MIDDLE + /P2·MIDDLE | `MIDDLE` |
| 10 | `B3_HW` → R_TRIG `trigB3` | `P3` |
| 11 | P3·/TOPOVERFLOW + /P3·TOPOVERFLOW | `TOPOVERFLOW` |

```text
Network 6 (detección de pulsación):
   B1_HW        +--------+                                   P1
 ---| |---------| R_TRIG |--------------------------------( )---
                |CLK    Q|  trigB1
                +--------+

Network 7 (toggle):
     P1      MINIMUMFILL                                MINIMUMFILL
 ---| |---------|/|----+-----------------------------------( )---
     P1      MINIMUMFILL|
 ---|/|---------| |-----+
```

Los networks 6 a 11 se ubicaron después de la lógica original; esto introduce un retardo de un ciclo de tarea (milisegundos), imperceptible frente al ciclo Modbus.

<img width="1303" height="788" alt="imagen" src="https://github.com/user-attachments/assets/90515d1f-c3f8-46a4-87ed-664519687237" />
<img width="1381" height="217" alt="imagen" src="https://github.com/user-attachments/assets/f90f4e76-2894-4b8e-b1ff-c20da31327c5" />


**HMI.** Tres interruptores enlazados a `PLC_PRG.TOPOVERFLOW`, `PLC_PRG.MIDDLE` y `PLC_PRG.MINIMUMFILL`, y cinco lámparas: DESBORDA (`HIGH`), CORRECTO (`CORRECT`), BAJO (`LOW`), VACÍO (`EMPTY`) y ANOMALÍA (`ERROR`).

<img width="905" height="504" alt="imagen" src="https://github.com/user-attachments/assets/022bf330-740d-4d27-b0b6-2595221d567e" />

### 4.4 Configuración Modbus en CODESYS

En CODESYS V3.5 SP22 (Modbus 4.6) el maestro se llama **Modbus Client** y el esclavo **Modbus Server**.

1. **Árbol de dispositivos:** `Device` → *Add Device* → *Fieldbuses → Modbus → Modbus Serial Port* → **Modbus COM**. Debajo de este, **Modbus Client, COM Port**, y debajo del cliente, **Modbus Server, COM Port**.

   ```text
   Device (CODESYS Control Win V3 x64)
    ├─ PLC Logic → Application → PLC_PRG, Visualization, Symbol Configuration
    └─ Modbus_COM
        └─ Modbus_Client_COM_Port
            └─ Modbus_Server_COM_Port
   ```

2. **Parámetros**

   | Dispositivo | Parámetro | Valor |
   |---|---|---|
   | Modbus_COM | COM port / Baud / Parity / Data / Stop | 7 / 19200 / NONE / 8 / 1 |
   | Modbus_Client_COM_Port | Transmission mode | RTU |
   | | Response timeout / Time between frames | 1000 ms / 20 ms |
   | | Auto-restart communication | Activado |
   | Modbus_Server_COM_Port | Server address / Response timeout | 1 / 1000 ms |

3. **Canales (pestaña Modbus Server Channel)**

   | # | Nombre | Access type | Trigger | Offset | Longitud |
   |:-:|---|---|---|:-:|:-:|
   | 0 | Botones | Read Discrete Inputs (FC 02) | Cyclic, 50 ms | 0x0000 | 3 |
   | 1 | Luces | Write Multiple Coils (FC 15) | Cyclic, 100 ms | 0x0000 | 5 |

4. **I/O Mapping:** Botones Bit0–2 → `B1_HW`, `B2_HW`, `B3_HW`; Luces Bit0–4 → `CORRECT`, `LOW`, `HIGH`, `EMPTY`, `ERROR`. *Always update variables* = **Enabled 1**.

<img width="1047" height="309" alt="imagen" src="https://github.com/user-attachments/assets/8808a47e-70ad-4726-80db-5e3b72b54da3" />

<img width="915" height="424" alt="imagen" src="https://github.com/user-attachments/assets/439da7c6-f665-4d46-ad09-697d696ff957" />

<img width="1197" height="621" alt="imagen" src="https://github.com/user-attachments/assets/adbbab50-60b3-4d3f-91c3-9ad38e434e37" />


5. **Ejecución en el runtime real:** desactivar *Online → Simulation*, iniciar **CODESYS Control Win V3 x64** (la ventana de consola debe mostrar `CODESYS Control ready`), y en *Device → Communication Settings → Scan Network* seleccionar el equipo. Luego *Login* con descarga y *Start*. Los íconos de Modbus_COM, Client y Server pasan a verde.

### 4.5 Publicación OPC UA

1. *Application* → *Add Object* → **Symbol Configuration**, con **Support OPC UA features** activado.
2. Compilar y marcar en PLC_PRG las 8 variables: `MINIMUMFILL`, `MIDDLE`, `TOPOVERFLOW`, `EMPTY`, `LOW`, `CORRECT`, `HIGH`, `ERROR`.
3. *Device → Communication Settings → Device → Change Runtime Security Policy* → **Allow anonymous login** (o usar usuario y contraseña en el puente).
4. Descargar el programa de nuevo. El servidor queda disponible en `opc.tcp://localhost:4840`.

### 4.6 Puente Python CODESYS ↔ Ubidots

Archivo `puente_tanque_ubidots.py` (Python 3.14, librerías `asyncua` y `requests`).

```bash
pip install asyncua requests
python puente_tanque_ubidots.py
```

| Parámetro | Valor |
|---|---|
| `UBIDOTS_TOKEN` | Token por defecto de la cuenta (Perfil → API Credentials) |
| `DEVICE_LABEL` | `tanque` |
| `UBIDOTS_URL` | `https://industrial.api.ubidots.com/api` |
| `OPCUA_URL` | `opc.tcp://localhost:4840` |
| `POLL_S` | 2 s (periodo del ciclo) |
| `GRACIA_S` | 4 s (ventana anti-eco) |

**Algoritmo de cada ciclo**

1. Lee por OPC UA los 3 sensores de CODESYS.
2. Lee de Ubidots el último valor de `minimo`, `medio` y `rebose` (una sola petición, API v2.0).
3. Para cada sensor:
   - si cambió en Ubidots (y no es un eco) → lo **escribe en CODESYS**;
   - si cambió en CODESYS (HMI o pulsador) → lo agrega al envío.
4. Lee las 5 salidas. Si cambiaron, agrega `vacio`, `bajo`, `correcto`, `desborda`, `anomalia` y `estado`.
5. Hace **un solo** `POST /api/v1.6/devices/tanque` con todos los cambios. Solo marca un cambio como publicado si Ubidots responde OK; ante un error 429 espera 5 s y reintenta.

El puente localiza `PLC_PRG` recorriendo el espacio de direcciones OPC UA, por lo que no depende del índice de *namespace* ni del nombre del equipo, y se reconecta solo si CODESYS se reinicia.

### 4.7 Dashboard en Ubidots

El dispositivo `tanque` y sus variables se crean automáticamente con el primer envío del puente. Después se armó el dashboard **Gemelo Digital – Tanque**:

| Fila | Widgets | Variables |
|---|---|---|
| Control | 3 × Switch (On = 1, Off = 0) | `minimo`, `medio`, `rebose` |
| Monitoreo | 5 × Indicator + 1 × Metric | `vacio`, `bajo`, `correcto`, `desborda`, `anomalia`, `estado` |
| Historial | 1 × Line chart | `estado` |

<img width="1411" height="895" alt="imagen" src="https://github.com/user-attachments/assets/f840f1f4-0abd-4c04-9b4b-d2617d046614" />

---

## 5. Fase de validación

### 5.1 Comunicación Modbus (activo físico ↔ activo virtual)

| Prueba | Acción | Resultado esperado | Resultado |
|:-:|---|---|:-:|
| M1 | Sin acción | VACÍO en HMI, LED D11 encendido | ✅ |
| M2 | Pulsar blanco (B1) | MINIMUM FILL = ON en HMI, BAJO, LED amarillo | ✅ |
| M3 | Activar MIDDLE en HMI | CORRECTO, LED verde | ✅ |
| M4 | Pulsar rojo (B3) | OVERFLOW = ON en HMI, DESBORDA, LED D10 | ✅ |
| M5 | Desactivar MIDDLE en HMI | ANOMALÍA, LED D12 | ✅ |
| M6 | Pulsar amarillo (B2) dos veces | MIDDLE cambia ON → OFF en HMI | ✅ |

### 5.2 Plataforma IoT (activo virtual ↔ nube)

| Prueba | Acción | Resultado esperado | Resultado |
|:-:|---|---|:-:|
| U1 | Arranque del puente | Ubidots crea `tanque` y publica el estado actual | ✅ |
| U2 | Pulsador físico B1 | Switch `minimo` cambia solo en Ubidots; indicador `bajo` encendido | ✅ |
| U3 | Interruptor del HMI | Switch correspondiente cambia en Ubidots | ✅ |
| U4 | Switch `medio` en Ubidots | MIDDLE cambia en HMI, LED verde encendido | ✅ |
| U5 | Combinación imposible desde Ubidots | `anomalia` = 1, `estado` = 4, LED D12 | ✅ |

### 5.3 Las 8 combinaciones de sensores

| B3 | B2 | B1 | Estado esperado | `estado` | HMI | LEDs | Ubidots |
|:-:|:-:|:-:|---|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | EMPTY | 0 | ✅ | ✅ | ✅ |
| 0 | 0 | 1 | LOW | 1 | ✅ | ✅ | ✅ |
| 0 | 1 | 1 | CORRECT | 2 | ✅ | ✅ | ✅ |
| 1 | 1 | 1 | HIGH | 3 | ✅ | ✅ | ✅ |
| 0 | 1 | 0 | ERROR | 4 | ✅ | ✅ | ✅ |
| 1 | 0 | 0 | ERROR | 4 | ✅ | ✅ | ✅ |
| 1 | 1 | 0 | ERROR | 4 | ✅ | ✅ | ✅ |
| 1 | 0 | 1 | ERROR | 4 | ✅ | ✅ | ✅ |

### 5.4 Tiempos de respuesta

| Trayecto | Tiempo aproximado | Determinado por |
|---|---|---|
| Pulsador → HMI / LED | < 0,2 s | Ciclos Modbus de 50 ms (lectura) y 100 ms (escritura) |
| HMI / pulsador → Ubidots | 2 – 4 s | Periodo del puente (2 s) + latencia HTTPS |
| Ubidots → HMI / LED | 2 – 4 s | Periodo del puente (2 s) + ciclo Modbus |

---

## 6. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| El HMI no podía controlar los sensores cuando estaban mapeados por Modbus | Modbus sobrescribe la variable en cada ciclo (dos "dueños") | Variables propias `Bx_HW` + `R_TRIG` + toggle (sección 3.3) |
| El mapeo de OpenPLC no admitía 5 salidas digitales en pines 8–12 | El firmware estándar de OpenPLC para el UNO solo tiene 4 salidas digitales (7, 8, 12, 13) | Firmware Modbus propio con la librería ModbusRTUSlave |
| "No driver found" en Modbus_COM, Client y Server | CODESYS estaba en **modo Simulación**, que no tiene acceso a puertos COM | Desactivar *Simulation* y ejecutar en CODESYS Control Win V3 |
| No aparecía la opción "Enabled 2" en *Always update variables* | La versión del dispositivo Modbus solo ofrece "Enabled 1" | Usar Enabled 1; las variables se usan en MainTask |
| Ubidots respondía 401 Unauthorized | Token copiado incorrectamente | Usar el *Default token* de API Credentials |
| Ubidots respondía 429 Too Many Requests | Dos envíos seguidos por ciclo superaban el límite de la cuenta STEM | Un solo envío por ciclo y espera de 5 s ante 429 |
| `python` no se reconocía en Windows | El alias de Microsoft Store interceptaba el comando | Abrir una consola nueva / desactivar los alias / usar la ruta completa |
| Pulsadores de 12 mm no cabían en las columnas e–f | Separación de patas mayor que el canal central | Pulsador cruzando el canal y cableado en patas diagonales |

---

## 7. Conclusiones

- El gemelo digital integra tres entornos (planta física, control virtual y nube) que permanecen **sincronizados en ambas direcciones**: cualquier cambio en un pulsador, en el HMI o en Ubidots se refleja en los otros dos.
- **Modbus RTU** demostró ser un medio sencillo y robusto para convertir un microcontrolador económico en un módulo de E/S remoto de un PLC, separando la lógica (CODESYS) del hardware (Arduino).
- El problema de **múltiples fuentes de mando** sobre una misma variable se resolvió con técnicas clásicas de PLC (detección de flancos con `R_TRIG` y lógica de toggle), sin modificar la lógica original del tanque.
- **OPC UA** permitió exponer las variables del controlador a software externo de forma estándar, y el puente Python lo enlazó con la API REST de Ubidots, cumpliendo la supervisión y el mando remoto.
- La validación confirmó el comportamiento correcto en las 8 combinaciones de sensores, con latencias inferiores a 0,2 s en planta y de 2 a 4 s hacia y desde la nube, adecuadas para el monitoreo de un tanque.
- Como trabajo futuro, un ESP32 con WiFi podría reemplazar al Arduino y al puente en PC, publicando directamente en Ubidots por MQTT.

---

## 8. Referencias

[1] CODESYS GmbH, "CODESYS Modbus," *CODESYS Online Help*. [En línea]. Disponible: https://content.helpme-codesys.com/en/CODESYS%20Modbus/_mod_start_page.html

[2] CODESYS GmbH, "OPC UA Server," *CODESYS Online Help*. [En línea]. Disponible: https://content.helpme-codesys.com/en/CODESYS%20Communication/_cds_runtime_opc_ua_server.html

[3] C. M. Bulliner, "ModbusRTUSlave – Arduino library," GitHub. [En línea]. Disponible: https://github.com/CMB27/ModbusRTUSlave

[4] Ubidots, "API Reference – Authentication," *Ubidots Docs*. [En línea]. Disponible: https://docs.ubidots.com/reference/authentication

[5] FreeOpcUa, "opcua-asyncio (asyncua)," GitHub. [En línea]. Disponible: https://github.com/FreeOpcUa/opcua-asyncio

[6] Modbus Organization, *MODBUS Application Protocol Specification V1.1b3*, 2012. [En línea]. Disponible: https://modbus.org

[7] M. Grieves y J. Vickers, "Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems," en *Transdisciplinary Perspectives on Complex Systems*, Springer, 2017.

---

> **Declaración de uso de IA:** durante el desarrollo de este proyecto se utilizó asistencia de inteligencia artificial como herramienta de apoyo para la resolución de problemas, la orientación técnica y la estructuración de la documentación.