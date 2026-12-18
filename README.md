# Beagle_Temperature (2023)

**Driver de kernel Linux a nivel de registros (I2C2 + BMP280) y servidor web multiproceso en C para BeagleBone Black (TI Sitara AM335x) — Proyecto académico 2023.**

[![Platform](https://img.shields.io/badge/Platform-BeagleBone%20Black%20(AM335x)-orange?style=flat-square)](https://beagleboard.org/black)
[![Language](https://img.shields.io/badge/Language-C%20(Kernel%20%26%20POSIX)-00599C?style=flat-square&logo=c&logoColor=white)](https://github.com/jcostasuarez/Beagle_Temperature)
[![Kernel](https://img.shields.io/badge/Linux%20Kernel-4.19.94--ti--r42-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.kernel.org/)
[![Sensor](https://img.shields.io/badge/Sensor-Bosch%20BMP280%20(I2C2)-2ea44f?style=flat-square)](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp280/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE.md)

---

## Descripción

**Beagle_Temperature** es un sistema embebido de adquisición y monitoreo de temperatura desarrollado sobre **BeagleBone Black** con Linux embebido para la cátedra **Técnicas Digitales III (TD3)** de la **UTN FRBA**.

En lugar de utilizar el subsistema `i2c-core` estándar de Linux, el proyecto implementa desde cero un **módulo de kernel (`bmp280_sitara.ko`)** que toma el control directo del periférico **I2C2 del SoC AM335x** mediante `ioremap`, manejo de interrupciones de hardware, `mutex` y `completions`, exponiendo las mediciones compensadas del sensor **Bosch BMP280** como un *character device* en `/dev/bmp280_sitara`.

En espacio de usuario, un **servidor HTTP concurrente escrito en C** lee periódicamente el dispositivo, almacena un historial en **memoria compartida System V** sincronizada con un **semáforo POSIX**, y sirve una interfaz web con gráfico en tiempo real usando **Chart.js**.

---

## Arquitectura del sistema

```mermaid
flowchart TD
    subgraph HW["Hardware"]
        BMP["Sensor Bosch BMP280 (I2C 0x76)"]
        BUS["Bus I2C2 — P9.19 (SCL) / P9.20 (SDA)"]
        BMP <--> BUS
    end

    subgraph KS["Kernel Space — Linux 4.19 (AM335x)"]
        DT["Device Tree (am335x-boneblack.dtb)<br/>Nodo i2c_td3@4819c000 · compatible: bmp280_sitara"]
        I2C["Driver I2C2 Sitara (i2c_sitara.c)<br/>ioremap · Pinmux · CM_PER · IRQ · Mutex · Completion"]
        DRV["Driver BMP280 (bmp280.c + driver.c)<br/>Chip ID · Calibración dig_T1..T3 · Compensación"]
        CDEV["Character Device (bmp280_cdevice.c)<br/>/dev/bmp280_sitara (clase: temp)"]

        DT -.->|"of_match / probe + IRQ 30"| DRV
        I2C <--> DRV
        DRV <--> CDEV
    end

    subgraph US["User Space — Servidor Web en C"]
        PROD["Proceso Productor (fork)<br/>Lee /dev/bmp280_sitara cada 1 s"]
        SHM["Memoria Compartida SysV (key 0x123)<br/>Buffer FIFO de 20 muestras + Semáforo POSIX"]
        HTTP["Servidor TCP/HTTP (puerto 8090)<br/>fork() por cada cliente conectado"]
        WEB["Navegador Web<br/>HTML/CSS + Chart.js + GET /GetData (JSON)"]

        PROD -->|"buffer_put"| SHM
        SHM -->|"buffer_avg / get"| HTTP
        HTTP <-->|"HTTP/1.1"| WEB
    end

    BUS <--> I2C
    CDEV -->|"read()"| PROD
```

---

## Características principales

### Driver de kernel (`driver/`)
- **Platform Driver con Device Tree**: se vincula mediante `of_match_table` al nodo `i2c_td3@4819c000` (`compatible = "bmp280_sitara"`), tomando el control del periférico I2C2 (`0x4819C000`) y su línea de interrupción (`IRQ 30`).
- **Control bare-metal del periférico I2C2 del AM335x**:
  - Configuración directa del **Control Module** (`0x44E10000`) para multiplexar los pines de `I2C2_SDA` y `I2C2_SCL`.
  - Habilitación del clock periférico en **CM_PER** (`0x44E00000`, offset `0x44`).
  - Transacciones I2C **dirigidas por interrupciones** (`XRDY`, `RRDY`, `ARDY`, `NACK`, `AL`) con exclusión mutua (`mutex`) y sincronización bloqueante con timeout (`wait_for_completion_interruptible_timeout`).
- **Manejo completo del sensor BMP280**:
  - Verificación de `CHIP_ID` (`0x58`), *soft reset* (`0xB6`) y lectura de coeficientes de calibración de fábrica (`dig_T1`, `dig_T2`, `dig_T3`).
  - Configuración en **Normal Mode** (oversampling de temperatura `1x`, presión `4x`, *standby* `1 ms`, filtro IIR coeficiente `16`) al abrir el dispositivo y paso a **Sleep Mode** al cerrarlo.
  - Lectura de temperatura cruda de 20 bits y cálculo de temperatura compensada en **centésimas de °C** (ej.: `2450` = `24.50 °C`).
- **Interfaz *Character Device***: expone `/dev/bmp280_sitara` implementando `open`, `read` y `release`.

### Servidor Web en C (`webserver/`)
- **Arquitectura multiproceso**:
  - Un proceso hijo dedicado consulta `/dev/bmp280_sitara` cada 1 segundo y actualiza un buffer FIFO de las últimas **20 mediciones** (temperatura y tiempo transcurrido).
  - El proceso padre acepta conexiones TCP (hasta `10` en cola) y crea un proceso hijo por cada petición HTTP.
- **IPC seguro**: memoria compartida System V (`shmget`/`shmat`) protegida mediante semáforo POSIX con nombre (`sem_open`).
- **Visualización web**: entrega HTML con el promedio actual en °C y °F, además de un gráfico de evolución temporal alimentado por un endpoint JSON (`/GetData`) renderizado con **Chart.js**.

---

## Conexión de hardware

Conectar el módulo **BMP280** al header **P9** de la BeagleBone Black utilizando el bus **I2C2**:

| Pin BMP280 | Pin BeagleBone Black | Señal / Registro AM335x | Descripción |
| :--- | :--- | :--- | :--- |
| `VCC` | `P9_03` o `P9_04` | `VDD_3V3B` | Alimentación 3.3 V |
| `GND` | `P9_01` o `P9_02` | `DGND` | Masa |
| `SCL` | `P9_19` | `UART1_RTSn` (`0x97C`) → `I2C2_SCL` | Reloj I2C2 (Mode 3, pull-up) |
| `SDA` | `P9_20` | `UART1_CTSn` (`0x978`) → `I2C2_SDA` | Datos I2C2 (Mode 3, pull-up) |
| `SDO` | `GND` | — | Selecciona dirección I2C `0x76` |
| `CSB` | `VCC` (3.3 V) | — | Selecciona interfaz I2C |

---

## Estructura del repositorio

```text
Beagle_Temperature/
├── Makefile                          # Targets de despliegue y conexión SSH con la placa
├── LICENSE.md                        # Licencia MIT
├── backup/
│   ├── uEnv.txt                      # Configuración de U-Boot (kernel 4.19.94-ti-r42, dtb personalizado)
│   └── device_tree_backup/           # Respaldo de archivos .dtb originales de la placa
├── driver/
│   ├── Makefile                      # Compilación e instalación del módulo de kernel bmp280_sitara.ko
│   ├── device-tree/
│   │   ├── Makefile                  # Compilación (.dts → .dtb) e instalación en /boot/dtbs/
│   │   └── am335x-boneblack.dts      # Device Tree modificado con nodo i2c_td3@4819c000
│   ├── inc/
│   │   ├── bmp280.h                  # Registros, constantes y API del sensor BMP280
│   │   ├── bmp280_cdevice.h          # Definiciones del character device (/dev/bmp280_sitara)
│   │   ├── i2c_sitara.h              # Mapa de registros AM335x (I2C2, CM_PER, Control Module)
│   │   ├── types.h                   # Tipos auxiliares
│   │   └── utils.h                   # Helpers de manipulación de bits y polling
│   └── src/
│       ├── driver.c                  # Registro del platform_driver (init, exit, probe, remove)
│       ├── i2c_sitara.c              # Implementación bare-metal I2C2 e ISR de interrupciones
│       ├── bmp280.c                  # Inicialización, lectura y compensación del BMP280
│       ├── bmp280_cdevice.c          # File operations (open, read, write, release)
│       └── utils.c                   # Operaciones sobre registros y polling no bloqueante
└── webserver/
    ├── Makefile                      # Compilación y ejecución del servidor HTTP
    ├── inc/
    │   ├── server.h                  # Configuración del servidor TCP y timeouts
    │   ├── server_client.h           # Manejo de solicitudes HTTP
    │   ├── server_temp.h             # Interfaz de lectura del driver
    │   └── buffer.h                  # Estructura de buffer FIFO en memoria compartida
    ├── src/
    │   ├── server.c                  # Proceso principal, socket TCP y fork de productor/clientes
    │   ├── server_client.c           # Router HTTP, entrega de estáticos y generación de JSON
    │   ├── server_temp.c             # Lectura de /dev/bmp280_sitara y conversión a °C
    │   └── buffer.c                  # Gestión de shmget/shmat y semáforo POSIX
    └── public/
        ├── html/header.html          # Vista principal con gráfico Chart.js
        ├── css/style.css             # Estilos de la interfaz web
        └── image/logo-utn-frba.png   # Logo institucional
```

---

## Requisitos previos

### En la BeagleBone Black
- Imagen Debian para BeagleBone Black (probado con kernel **`4.19.94-ti-r42`**).
- Headers del kernel instalados (`/lib/modules/$(uname -r)/build`).
- Herramientas de compilación: `gcc`, `make`, `device-tree-compiler` (`dtc`).

```bash
sudo apt-get update
sudo apt-get install -y build-essential linux-headers-$(uname -r) device-tree-compiler
```

### En la PC host (opcional, para despliegue por SSH/USB)
- Conexión USB con la BeagleBone Black en la IP por defecto `192.168.7.2`.
- `sshpass` (utilizado por los targets `copy_to_board`, `connect_to_board` y `open_dmesg_board`).

---

## Instalación y uso

### 1. Clonar el repositorio (en la BeagleBone Black o en la PC host)

```bash
git clone https://github.com/jcostasuarez/Beagle_Temperature.git
cd Beagle_Temperature
```

> Si trabajás desde una PC host conectada por USB, podés transferir el proyecto con `make copy_to_board` (copia el repositorio a `/home/debian/tp_td3`).

### 2. Compilar e instalar el Device Tree

Primero realizá una copia de seguridad del `.dtb` actual, compilá el `am335x-boneblack.dts` modificado e instalalo en `/boot/dtbs/$(uname -r)/`:

```bash
cd driver/device-tree
make backup
make all
```

Verificá que `/boot/uEnv.txt` incluya la selección del Device Tree compilado (podés usar `backup/uEnv.txt` como referencia):

```ini
dtb=am335x-boneblack.dtb
```

Reiniciá la placa para aplicar el nuevo Device Tree:

```bash
sudo reboot
```

### 3. Compilar y cargar el driver de kernel

```bash
cd driver
make
make install_module
```

Esto compila `bmp280_sitara.ko`, inserta el módulo con `insmod` y otorga permisos `666` a `/dev/bmp280_sitara`.

Para verificar que el *probe* y el registro del dispositivo fueron exitosos:

```bash
dmesg | tail -n 30
```

Para probar una lectura directa desde la consola (devuelve la temperatura en centésimas de °C):

```bash
make read
# Equivalente a: sudo cat /dev/bmp280_sitara
```

### 4. Compilar y ejecutar el servidor web

> **Importante:** el servidor debe ejecutarse desde el directorio `webserver/` para resolver correctamente las rutas relativas a `public/`.

```bash
cd ../webserver
make
```

El target por defecto compila `bin/webserver` y lo inicia automáticamente en el puerto **`8090`**. También podés iniciarlo manualmente indicando otro puerto:

```bash
./bin/webserver 8090
```

Abrí en el navegador:

```text
http://192.168.7.2:8090
```

> **Nota sobre la IP del frontend:** `webserver/public/html/header.html` realiza el `fetch` hacia `http://192.168.7.2:8090/GetData`. Si accedés a la BeagleBone Black por Ethernet o con otra dirección IP/puerto, actualizá esa URL (o utilizá ruta relativa `/GetData`).

### 5. Descargar el módulo de kernel

```bash
cd driver
make remove_module
```

---

## Endpoints HTTP

| Método | Ruta | Content-Type | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | `text/html` | Página principal con gráfico de temperatura y promedio en °C / °F |
| `GET` | `/GetData` | `application/json` | Últimas 20 muestras de temperatura y marcas de tiempo en segundos |
| `GET` | `/styles.css` | `text/css` | Hoja de estilos de la interfaz |
| `GET` | `/logo-utn-frba.png` | `image/png` | Logo de la UTN FRBA |

Ejemplo de respuesta de `GET /GetData`:

```json
{
  "temp": [24.12, 24.15, 24.18, 24.20],
  "time": [1.00, 2.01, 3.02, 4.03]
}
```

---

## Targets de `make` disponibles

| Directorio | Comando | Acción |
| :--- | :--- | :--- |
| `/` (raíz) | `make copy_to_board` | Copia el proyecto a `/home/debian/tp_td3` vía `scp` |
| `/` (raíz) | `make connect_to_board` | Abre una sesión SSH contra `debian@192.168.7.2` |
| `/` (raíz) | `make open_dmesg_board` | Muestra `dmesg -wH` en vivo desde la placa |
| `driver/` | `make` | Limpia y compila el módulo `bmp280_sitara.ko` |
| `driver/` | `make device_tree` | Compila e instala `am335x-boneblack.dtb` |
| `driver/` | `make install_module` | Inserta el módulo y asigna permisos a `/dev/bmp280_sitara` |
| `driver/` | `make remove_module` | Remueve el módulo con `rmmod` |
| `driver/` | `make read` | Lee una muestra directamente desde `/dev/bmp280_sitara` |
| `webserver/` | `make` | Limpia, compila `bin/webserver` y lo ejecuta en el puerto `8090` |
| `webserver/` | `make clean` | Elimina los directorios `bin/` y `obj/` |

---

## Autor y contexto académico

- **Autor:** Juan Costa Suárez — [GitHub](https://github.com/jcostasuarez) · [LinkedIn](https://www.linkedin.com/in/jcostasuarez)
- **Cátedra:** Técnicas Digitales III — UTN FRBA (2023)

## Licencia

Este proyecto se distribuye bajo la licencia **MIT** — ver [LICENSE.md](LICENSE.md) para más detalles.  
*(El módulo de kernel declara `MODULE_LICENSE("Dual BSD/GPL")` por compatibilidad con símbolos del kernel Linux).*
