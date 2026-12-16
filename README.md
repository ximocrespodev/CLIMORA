# CLIMORA

![2º SMR · Grado Medio](https://img.shields.io/badge/2%C2%BA%20SMR-Grado%20Medio-0284c7?style=flat-square) ![Raspberry Pi 4B](https://img.shields.io/badge/Raspberry%20Pi-4B-c51a4a?style=flat-square&logo=raspberrypi&logoColor=white) ![IoT y Meteorología](https://img.shields.io/badge/IoT-Meteorolog%C3%ADa-0f766e?style=flat-square) ![Estado: En modificación](https://img.shields.io/badge/Estado-En%20modificaci%C3%B3n-d97706?style=flat-square)

> **Estado del repositorio:** En fase de modificación y organización de contenidos.\
> **Última modificación:** 16/12/26 por **Ximo Crespo**.

**CLIMORA** (inicialmente concebido bajo el nombre *Cloudy*) es el proyecto final de grado de **2º SMR (Sistemas Microinformáticos y Redes)**. Consiste en una estación meteorológica IoT montada sobre **Raspberry Pi 4 Model B** capaz de capturar variables ambientales y meteorológicas en tiempo real, tomar fotografías del entorno, mostrar información en local y enviar los datos de forma automatizada hacia un servidor autogestionado (**Servidor-Marta**) para su visualización web y difusión hacia **Meteoclimatic**.

---

## Tabla de contenidos

* [Equipo y roles](#equipo-y-roles)
* [Arquitectura del sistema](#arquitectura-del-sistema)
* [Stack tecnológico y componentes](#stack-tecnol%C3%B3gico-y-componentes)
* [Estructura del repositorio](#estructura-del-repositorio)
* [Estado de avance y siguientes pasos](#estado-de-avance-y-siguientes-pasos)
* [Nota de trabajo](#nota-de-trabajo)

---

## Equipo y roles

<details> <summary><strong>Ver reparto de responsabilidades del equipo</strong></summary>

* **Ximo Crespo Oltra:** Coordinación general, programación en Python para la lectura de sensores y generación de ficheros (`JSON` / `Meteoclimatic`), automatización de envíos vía `SCP`, y despliegue/administración del portal y panel web en WordPress / Elementor.
* **Harmanpreet Singh Kaur:** Diseño electrónico (`I2C` y `GPIO`), soldadura y montaje en PCB, integración de sensores y periféricos (BME280, BH1750, ADS1115, anemómetro, veleta, pluviómetro, cámara USB y pantalla OLED) y fabricación de caja estanca, escudo solar y estructura.
* **Borja Crespo Buigues:** Redacción y estructura de la memoria del proyecto, estudio de mercado y plan de empresa, análisis DAFO/CAME, viabilidad económica, PRL, ODS y apoyo en pruebas, redes y seguridad.

</details>

---

## Arquitectura del sistema

El flujo de funcionamiento de **CLIMORA** conecta la captura física en el exterior con el alojamiento web y las redes de observación meteorológica:

```text
[Sensores I2C / GPIO + Cámara USB]
               │
               ▼
   [Raspberry Pi 4B + OLED]
 (Python + Scripts + SCP / Cron)
               │
               ▼
       [Servidor-Marta]
 (Apache · PHP · MySQL · WordPress)
   ├── Webmin (SSL + 2FA)
   ├── ProFTPD + Cloudflare
   └── Publicación -> Meteoclimatic
```

<details> <summary><strong>Detalle paso a paso del flujo de datos</strong></summary>

1. **Captura local:** Los sensores miden temperatura, humedad, presión atmosférica, luminosidad, viento, lluvia y dirección, mientras la cámara USB captura imagen del cielo/entorno.
2. **Procesamiento y formato:** Los scripts en Python consolidan las mediciones y generan los ficheros de intercambio (`JSON` para consumo web y formato `DATA2` para `Meteoclimatic`), mostrando lecturas en la pantalla OLED local.
3. **Transferencia automatizada:** Mediante automatización con `SCP` y tareas/bucles programados, los ficheros y capturas viajan de forma periódica hacia **Servidor-Marta**.
4. **Publicación y consulta:** El servidor aloja la web y el panel de datos sobre **Apache / PHP / MySQL / WordPress (Elementor)**, protegido con **Cloudflare** y administrado mediante **Webmin** (con SSL y 2FA) y **ProFTPD**, además de alimentar **Meteoclimatic**.

</details>

---

## Stack tecnológico y componentes

| Bloque | Tecnologías / Hardware | Función principal |
| :--- | :--- | :--- |
| **Nodo de campo** | Raspberry Pi 4B, Raspberry Pi OS (32 bits) | Ejecución desatendida, lectura de sensores, pantalla OLED y envíos |
| **Sensores y periféricos** | BME280, BH1750, ADS1115, anemómetro, veleta, pluviómetro, cámara USB (`uvccapture`), OLED | Medición ambiental/meteorológica, captura visual y consulta local |
| **Red y transporte** | SSH (claves públicas), VNC, mDNS (`.local`), SCP, `cron` / `screen` | Acceso remoto, resolución local y envío periódico de datos |
| **Servidor y web** | Servidor-Marta, Apache, PHP, MySQL, WordPress, Elementor | Recepción de datos, portal web y panel de visualización |
| **Seguridad y difusión** | Cloudflare, Webmin (SSL + 2FA), ProFTPD, Meteoclimatic | Protección perimetral, gestión del servidor y difusión meteorológica |

---

## Estructura del repositorio

Las casillas marcadas (`[x]`) indican las secciones ya incorporadas; el resto corresponde a la estructura completa prevista del proyecto:

```text
CLIMORA/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-planificacion-y-empresa/
│   │   ├── [x] planificacion-y-roles.pdf
│   │   ├── [x] plan-de-empresa-y-viabilidad.pdf
│   │   └── [x] prl-y-ods.pdf
│   ├── 02-raspberry-pi-y-red/
│   │   └── [x] raspberry-pi-y-red.pdf
│   ├── 03-servidor-y-servicios/
│   │   └── [x] servidor-y-servicios.pdf
│   └── 04-problemas-y-soluciones/
│       └── [x] problemas-y-soluciones.pdf
├── hardware/
│   ├── [ ] esquemas-y-conexiones/
│   ├── [ ] montaje-y-carcasa/
│   └── [ ] lista-de-componentes/
├── raspberry-pi/
│   ├── [ ] scripts-sensores/
│   ├── [ ] automatizacion-y-envios/
│   └── [ ] configuracion-sistema/
└── servidor-y-web/
    ├── [ ] configuracion-servicios/
    └── [ ] web-y-panel/
```

---

## Estado de avance y siguientes pasos

* \[x\] Estructura inicial del repositorio, `.gitignore` y `README.md`
* \[x\] Documentación de `01-planificacion-y-empresa` (`planificacion-y-roles.pdf`, `plan-de-empresa-y-viabilidad.pdf`, `prl-y-ods.pdf`)
* \[x\] Documentación de `02-raspberry-pi-y-red` (`raspberry-pi-y-red.pdf`)
* \[x\] Documentación de `03-servidor-y-servicios` (`servidor-y-servicios.pdf`)
* \[x\] Documentación de `04-problemas-y-soluciones` (`problemas-y-soluciones.pdf`)
* \[ \] Subida y organización de los archivos de `hardware/`
* \[ \] Subida y documentación de los scripts y automatizaciones de `raspberry-pi/`
* \[ \] Subida y documentación de las configuraciones y recursos de `servidor-y-web/`

---

## Nota de trabajo

Este repositorio se encuentra en **fase de modificación** y ordenación progresiva. Los contenidos, rutas y archivos pendientes se irán incorporando y depurando conforme avance la migración del proyecto.
