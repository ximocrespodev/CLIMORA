# CLIMORA

![2º SMR · Grado Medio](https://img.shields.io/badge/2%C2%BA%20SMR-Grado%20Medio-0284c7?style=flat-square) ![Raspberry Pi 4B](https://img.shields.io/badge/Raspberry%20Pi-4B-c51a4a?style=flat-square&logo=raspberrypi&logoColor=white) ![IoT y Meteorología](https://img.shields.io/badge/IoT-Meteorolog%C3%ADa-0f766e?style=flat-square) ![Estado: En modificación](https://img.shields.io/badge/Estado-En%20modificaci%C3%B3n-d97706?style=flat-square)

> **Estado del repositorio:** En fase de modificación y organización de contenidos.\
> **Última modificación:** 16/12/26 por **Ximo Crespo**.

Proyecto final de grado de **2º SMR (Sistemas Microinformáticos y Redes)** basado en una estación meteorológica IoT construida con **Raspberry Pi 4 Model B**, sensores ambientales y meteorológicos, envío automatizado por SCP hacia un servidor autogestionado (**Servidor-Marta**) y publicación de datos en web y **Meteoclimatic**.

---

## Equipo del proyecto

* **Ximo Crespo Oltra**
* **Harmanpreet Singh Kaur**
* **Borja Crespo Buigues**

---

## Arquitectura general

1. **Estación meteorológica (Raspberry Pi 4B):** Lectura de sensores mediante buses I2C y GPIO, captura de imagen por cámara USB, visualización local en pantalla OLED y generación de ficheros de datos (`JSON` y formato `Meteoclimatic`).
2. **Transporte de datos:** Envío automatizado mediante `SCP` hacia el servidor del proyecto.
3. **Servidor y publicación (`Servidor-Marta`):** Recepción de ficheros, alojamiento web sobre **Apache / PHP / MySQL / WordPress (Elementor)**, administración con **Webmin** (SSL y 2FA), transferencia con **ProFTPD**, protección perimetral con **Cloudflare** y difusión hacia **Meteoclimatic**.

---

## Estructura del repositorio (en actualización)

```text
CLIMORA/
├── README.md
├── .gitignore
└── docs/
    ├── 01-planificacion-y-empresa/
    ├── 02-raspberry-pi-y-red/
    ├── 03-servidor-y-servicios/
    └── 04-problemas-y-soluciones/
```

---

## Nota de trabajo

Este repositorio se encuentra en proceso activo de migración, revisión y ordenación de documentación técnica, configuraciones y código. Algunas carpetas y archivos pueden ampliarse o ajustarse en próximas actualizaciones.
