# Temperatura PT100 por Modbus RTU con un MikroTik KNOT

[🇬🇧 English](README.md) · 🇪🇸 Español

Lee una sonda PT100 a través del módulo RS-485 Eletechsup **PTA9B01**, usando un
**MikroTik KNOT** (RouterOS 7) como maestro Modbus. La temperatura puede mostrarse en la
consola del router, publicarse en MQTT o leerse de forma remota por Modbus TCP desde cualquier
PC de la red.

**Autor:** Victor Bolaños Guerra

---

## Contenido

| Ruta | Descripción |
|---|---|
| `pta9b01.py` | Cliente en Python que lee el sensor por Modbus TCP desde un PC |
| `temp-show.rsc` | Script de RouterOS que muestra la temperatura en la consola |
| `temp-mqtt.rsc` | Script de RouterOS que publica la temperatura en MQTT |
| `mqtt-setup.rsc` | Configuración del broker y del programador para el publicador MQTT |
| `docs/PT-100-485-MB-protocol.pdf` | Documentación del fabricante (PT-100-485/MB) |
| `images/` | Fotos de la instalación y diagrama de cableado |

## Flujo de datos

```
Sonda PT100 ──► PTA9B01 ──RS-485 (Modbus RTU, esclavo 1)──► MikroTik KNOT (RouterOS 7)
                                                              │
              ┌───────────────────────────────────────────────┼──────────────────────────┐
              ▼                                               ▼                          ▼
   Modbus TCP, puerto 502                        temp-mqtt.rsc (programador)     temp-show.rsc
   pta9b01.py en un PC                           publica en Mosquitto            salida en consola
```

---

## Hardware

| Elemento | Detalles |
|---|---|
| Router | [MikroTik KNOT, RB924iR-2nD-BT5&BG77](https://help.mikrotik.com/docs/spaces/UM/pages/41680915/RB924i-2nD-BT5+BG77) |
| RouterOS | 7.25.1 (probado) |
| Módulo de sensor | Eletechsup PT-100-485/MB (PTA9B01) |
| Sonda | PT100, de 2 o 3 hilos, acero inoxidable, 30 mm × 6,5 mm |
| Alimentación | 8–25 V CC (se recomienda 12 V) |
| Rango | Versión A: de -20 a +400 °C · Versión B: de -20 a +220 °C |
| Precisión | 1 % |
| Serie | 9600 baudios, 8N1 (por defecto) |

### Instalación

![Instalación en el KNOT](images/setup.jpg)

### Cableado

![Diagrama de cableado](images/wiring.jpeg)

- **RS-485:** conecta los terminales **A+** y **B-** del módulo al terminal RS-485 del KNOT.
  Si intercambias A y B, no habrá comunicación.
- **Alimentación:** conecta **VIN** y **GND** a 8–25 V CC.
- **Sonda de 3 hilos:** el cable rojo a **P+** y los otros dos a **P-** y **GND**.
  Quita el puente de cierre para evitar errores de medida.
- **Sonda de 2 hilos:** el cable rojo a **P+** y el azul a **P-**. El **puente de cierre debe
  estar cerrado**; si no, la sonda no se puede medir.
- **Longitud del cable:** por encima de 50 m, añade una resistencia de terminación de 120 Ω al final del bus.

---

## Mapa de registros Modbus

Fuente: protocolo del fabricante, ver [`docs/PT-100-485-MB-protocol.pdf`](docs/PT-100-485-MB-protocol.pdf).

| Dirección | Contenido | Unidad | Acceso | Notas |
|---|---|---|---|---|
| `0x0000` | Temperatura | 0,1 °C | Lectura (03) | 16 bits con signo. `255` = 25,5 °C |
| `0x0001` | Resistencia PT100 | 0,1 Ω | Lectura (03) | `1000` = 100,0 Ω |
| `0x0002` | Dirección de estación (esclavo) | — | Lectura / Escritura (06) | Lectura por difusión `0xFF`, escritura 1–247 |
| `0x0003` | Velocidad en baudios | — | Lectura / Escritura (06) | 0 = 1200, 1 = 2400, 2 = 4800, 3 = 9600 (por defecto), 4 = 19200, 5 = restablecer valores de fábrica |
| `0x0004` | Corrección de temperatura | 0,1 °C | Solo escritura | Introduce la lectura correcta para calibrar |
| `0x0005` | Corrección de resistencia | 0,1 Ω | Solo escritura | Introduce la resistencia correcta para calibrar |
| `0x0006` | Intervalo de envío automático | s | Lectura / Escritura (06) | `0` = modo consulta (por defecto), `1`–`255` = informes no solicitados |

> **Aviso:** escribir en `0x0002`–`0x0006` cambia la configuración del módulo.
> No escribas en ellos si no sabes lo que haces. El registro `0x0006` debe quedarse en `0`
> para que el módulo responda solo cuando el maestro lo pide, que es lo que asumen los scripts de este repositorio.

### Ejemplos de tramas (RTU)

Leer la temperatura de la estación 1:

```
Petición : 01 03 00 00 00 01 84 0A
Respuesta: 01 03 02 00 DB F8 1F     → 0x00DB = 219  → 21,9 °C
Respuesta: 01 03 02 FF 90 F2 3F     → 0xFF90 = 65424 → (65424 - 65536) / 10 = -11,2 °C
```

Leer la resistencia PT100 de la estación 1:

```
Petición : 01 03 00 01 00 01 D5 CA
Respuesta: 01 03 02 03 E9 79 3A     → 0x03E9 = 1001 → 100,1 Ω
```

**Los valores negativos** usan complemento a dos: cualquier valor superior a `32767` es negativo, y la
temperatura es `(valor − 65536) / 10`.

---

## Configuración en el KNOT

1. Comprueba que el puerto Modbus está asignado a la interfaz RS-485 a 9600 baudios:

   ```
   /port print
   ```

   El puerto `modbus` debería mostrar `USED-BY: modbus` y `BAUD-RATE: 9600`.

2. Activa el servicio Modbus:

   ```
   /iot modbus set disabled=no
   /iot modbus print
   ```

3. Comprueba que el sensor responde. Sustituye `slave-id` si tu módulo usa otra dirección:

   ```
   /iot modbus transceive address=1 function=3 data=00000001
   ```

   Una respuesta correcta tiene `status: ok` y un valor como `values: 274`, que son 27,4 °C.

---

## Scripts

### Salida por consola (`temp-show.rsc`)

Crea un script que muestra la temperatura al ejecutarlo:

```
/system script run temp-show
```

Salida:

```
PTA9B01: 27.4 C
```

### Publicador MQTT (`temp-mqtt.rsc`, `mqtt-setup.rsc`)

1. Crea el script. Pega el contenido de `temp-mqtt.rsc` como `source`, escapando las comillas como
   se indica en los comentarios del archivo, o créalo desde el menú Scripts de RouterOS.
2. Ajusta la dirección del broker en `mqtt-setup.rsc` a la IP de tu Mosquitto y ejecuta sus comandos:

   ```
   /iot mqtt brokers add name=mosquitto address=<ip-del-broker> port=1883 auto-connect=yes
   /iot mqtt connect broker=mosquitto
   /system scheduler add name=temp-mqtt-sched interval=30s on-event=temp-mqtt
   ```

3. Suscríbete desde un PC para ver los valores:

   ```
   mosquitto_sub -h <ip-del-broker> -t "knot/#" -v
   ```

Cada mensaje es texto plano, por ejemplo `knot/pta9b01/temp 27.5`.

### Cliente en Python (`pta9b01.py`)

Lee el sensor por Modbus TCP, de modo que el KNOT actúa como pasarela de RS-485 a TCP por el puerto 502.
Usa solo la biblioteca estándar de Python.

```
python3 pta9b01.py 192.168.88.1
python3 pta9b01.py 192.168.88.1 --interval 5
```

Opciones: `--port`, `--unit` (ID de esclavo), `--register`, `--timeout`, `--interval`.

Salida de ejemplo:

```
12:14:14  raw=   275  temperature=27.5 C
```

---

## Solución de problemas

| Síntoma | Causa probable |
|---|---|
| `connection refused` | El servicio Modbus del KNOT está desactivado (`/iot modbus print`) |
| `no response (timeout)` | Falta de alimentación, A y B invertidos o ID de esclavo incorrecto |
| `Modbus exception 2` | La dirección de registro no existe en este módulo |
| `cannot multiply integer number by ip address` | RouterOS interpreta literales decimales como `0.1` como direcciones IP. Usa aritmética con enteros, como hacen los scripts |

---

## Notas y limitaciones

- La precisión no se ha comparado todavía con un termómetro de referencia calibrado. El fabricante indica un 1 %.
- El registro `0x0001` (resistencia) está documentado, pero estos scripts no lo usan.
- El registro de corrección de temperatura `0x0004` no se ha modificado.
- Modbus TCP funciona por consulta: el cliente tiene que pedir el valor. El script de MQTT publica según un programador.

---

## Fuentes

- [Documentación del producto RB924i-2nD-BT5&BG77](https://help.mikrotik.com/docs/spaces/UM/pages/41680915/RB924i-2nD-BT5+BG77)
- [Manual de Modbus de RouterOS](https://manual.mikrotik.com/docs/internet-of-things/modbus/)
- [Manual de MQTT de RouterOS](https://manual.mikrotik.com/docs/internet-of-things/mqtt/)
- [Protocolo PT-100-485/MB (PDF del fabricante)](docs/PT-100-485-MB-protocol.pdf)
