# 🌦️ CLIMORA — Estación Meteorológica IoT

> *Más cerca del cielo — Tu estación, tu clima, sin sorpresas.*

**Climora** (anteriormente *Cloudy*) es un proyecto de fin de grado de **2º de Sistemas Microinformáticos y Redes (SMR)** desarrollado en Dénia / Benissa (Alicante). Consiste en una estación meteorológica autónoma basada en **Raspberry Pi 4B** que mide variables climáticas locales en tiempo real, las muestra en una pantalla OLED integrada y las envía a un servidor propio para su visualización web y publicación en **Meteoclimatic**.

---

## 🎯 Problema y objetivo

Las aplicaciones meteorológicas convencionales suelen tomar datos de estaciones situadas a decenas de kilómetros, lo que provoca lecturas poco precisas para microclimas locales. **Climora** ofrece una solución económica, cercana y fiable orientada a:
* **Sector agrícola:** control exacto de lluvia, viento y temperatura por parcela.
* **Ayuntamientos y protección civil:** monitorización local y prevención ante episodios meteorológicos adversos (como episodios de DANA).

---

## 🏗️ Arquitectura del sistema

1. **Captura de datos (Raspberry Pi 4 Model B):**
   * **Bus I2C:** Sensor ambiental **BME280** (temperatura, humedad y presión), sensor de luminosidad **BH1750**, conversor analógico-digital **ADS1115** (para la veleta) y **pantalla OLED SSD1306**.
   * **Pines GPIO:** **Anemómetro** (GPIO 5) y **pluviómetro** de balancín (GPIO 6) mediante interrupciones de *reed switch*.
   * **Cámara USB:** Captura periódica de imágenes del cielo mediante `uvccapture`.
2. **Procesamiento y envío (`Python` + `Bash`):**
   * Lectura unificada de sensores con reinicio diario automático del pluviómetro.
   * Generación de `datos_sensor.json` (para la web) y `meteoclimatic.txt` (formato `DATA2`).
   * Transferencia segura automatizada por **SCP** (con claves SSH) hacia el servidor.
3. **Servidor propio y visualización (`Servidor-Marta`):**
   * Servidor físico sobre Linux Mint con **Apache2**, **PHP**, **MySQL**, **ProFTPD**, **SSH** y administración mediante **Webmin** (SSL con Let's Encrypt + 2FA).
   * Dominio principal `climora.es` protegido tras **Cloudflare** (CDN, reglas de seguridad y Turnstile) con panel privado en WordPress/Elementor y conexión pública con **Meteoclimatic**.

---

## 📂 Estructura del repositorio

```text
CLIMORA/
├── docs/               # Memoria final, plan de empresa, guías de red/servidor y troubleshooting
├── hardware/           # Esquemas electrónicos, pinout I2C/GPIO y montaje en caja estanca
├── raspberry-pi/       # Scripts en Python para sensores, código unificado y envío por SCP
├── web-y-servidor/     # Widgets frontend (HTML/JS), antigua web Cloudy y configs de Apache/FTP
└── presentacion/       # Material visual y diapositivas de defensa del proyecto
