# Riego Puntual — Prototipos Funcionales

Prototipos funcionales desarrollados bajo el enfoque **Mago de Oz** (HTML, CSS y JavaScript local) para el sistema de control y automatización de riego **Riego Puntual** (Invernadero — Rosa Jiménez).

- **Equipo:** Equipo 6 · Grupo 502-B
- **Prototipo en Figma:** https://www.figma.com/design/7FN0dRFb4yGH5vL0MYYW0r/Riego-Puntual---Prototipo-Mago-de-Oz--Equipo-6-?node-id=0-1&t=KJe1Y541on1Wbjld-1

## Versiones incluidas
- `prototipo_riego_puntual_V1.html`: Prototipo inicial con máquina de estados (`ESPERANDO`, `REGANDO`, `DETENIDO`, `FALLA`), control manual prioritario (Opción A) y almacenamiento en sesión.
- `Prototipo_Riego_Puntual_V1.1.html`: Actualización con persistencia local (`localStorage`) al recargar, validación de traslapes con cruce de medianoche (`RN-001`), operación sin conexión y diferenciación entre *Restablecer datos* (restaura valores iniciales predeterminados de programas y bitácora) y restablecimiento tras falla.

## Uso local
Descarga o clona el repositorio y abre el archivo `.html` directamente en tu navegador (funciona sin conexión a internet).
