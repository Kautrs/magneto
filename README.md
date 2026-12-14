# 🧲 MAGNETO 1:1 · WMM2025 + UNIX-360 + Kvant-Verk

Simulador geofísico, orbital y magnetosférico en tiempo real a **escala 1:1** (`1 Rₑ = 6,371 km`), autocontenido en un único archivo HTML sin dependencias externas.

Combina modelos científicos reales (**WMM2025**, **Shue et al. 1998**, **NOAA SWPC Live** y efemérides **VSOP87/ELP2000**) con el sistema determinista de tiempo **UNIX-360** y la convención física corregida del universo *Rumptkgest / Kvant-Rekt*.

---

## ✨ Características Principales

### 1. Física Geomagnética y Clima Espacial Real
* **Modelo Geomagnético Mundial (WMM2025):** Armónicos esféricos de grado 4 con variación secular para calcular intensidad (`µT`), declinación, inclinación y coordenadas magnéticas (`MLT`) en cualquier punto del globo.
* **Convención Física Corregida (*Kvant-Rekt*):** Visualiza el flujo real de carga eléctrica (regla de la mano izquierda): emisión desde el **Polo Norte Ártico** (`Nord-Emis`) y entrada hacia el **Polo Sur Antártico** (`Sud-In`), incluyendo la deriva histórica del polo desde **1890 hasta 2026**.
* **Telemetría Solar NOAA en Vivo:** Conexión directa con los feeds de `services.swpc.noaa.gov` para ajustar la magnetopausa (**modelo de Shue 1998**), la velocidad del viento solar (`km/s`), el campo interplanetario (`Bz`) y el pronóstico `Kp` a 72 horas.
* **Cinturones de Van Allen y Corriente Anular (`Ring Current`):** Simulación de partículas atrapadas por invariante adiabático y anillo ecuatorial dinámico según el índice `Dst`.

### 2. Escala Orbital 1:1 y Sistema UNIX-360
* **Proporciones Reales:** Tierra (`1 Rₑ`), Cola Magnetosférica (`20 Rₑ`), Órbita Lunar (`60.3 Rₑ`) y distancia Tierra–Sol (`1 UA ≈ 23,455 Rₑ`) proyectadas en un espacio tridimensional continuo.
* **Meridiano Fijo UNIX `0°` vs. Equinoccio Móvil:** Contrasta visualmente el meridiano ancla fijo de 1970 (línea morada) contra el desplazamiento del meridiano del equinoccio de otoño (línea roja) y la precesión axial acumulada.
* **Globo Terrestre HD:** Contornos continentales detallados, archipiélagos, relieve de cordilleras, retícula geográfica curva, halo atmosférico Rayleigh, franja crepuscular ionosférica (*Línea Gris*) y luces urbanas en el lado nocturno.

### 3. Herramientas Interactivas
* **🎯 Sonda Magnética Anclable:** Haz clic o toca cualquier punto sobre el globo para fijar una mira y leer su campo magnético e inclinación en tiempo real.
* **📍 GPS y Brújula Móvil:** Calcula la intensidad del escudo sobre tu ubicación exacta y compara el Norte Geográfico frente al Norte Magnético.
* **📡 Radar Háptico Explorador:** Utiliza el magnetómetro del dispositivo móvil (en navegadores compatibles) para detectar anomalías magnéticas locales.

---

## 🚀 Uso e Instalación

No requiere compilación, servidores ni paquetes de Node.js:
1. Descarga o clona este repositorio.
2. Abre `index.html` directamente en cualquier navegador moderno o publícalo mediante **GitHub Pages**.

---

## 📜 Licencia

**CC0 1.0 Universal (Dominio Público)** — Libre para usar, modificar, estudiar y distribuir sin restricciones.
