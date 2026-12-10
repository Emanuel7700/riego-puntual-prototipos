# Instructivo de Uso — Riego Puntual (v1.1)

**Prototipo local Mago de Oz** (`Prototipo_Riego_Puntual_V1.1.html`) para el control y supervisión de riego en el Invernadero Rosa Jiménez — Equipo 6 (Grupo 502-B, UTM).

## 1. Apertura sin conexión (`file:///`)
1. Descarga o clona el repositorio y ubica el archivo `Prototipo_Riego_Puntual_V1.1.html`.
2. Ábrelo directamente en un navegador de escritorio moderno (Chrome, Edge o Firefox), incluso sin conexión a internet.
3. Los programas (`riego_puntual_programas`) y la bitácora (`riego_puntual_bitacora`) se conservan en `localStorage` al recargar (`F5`) o cerrar y reabrir la pestaña en el mismo navegador y perfil.

## 2. Control de reloj (`1x` / `60x`) y programación diaria
- **Reloj `1x` / `60x`:** alterna entre tiempo real (`1x`) y simulación acelerada (`60x`) para revisar horarios y eventos.
- **Programas diarios:** configura hora de inicio (`HH:MM`) y duración entera de **1 a 180 minutos** (valores fuera de rango muestran `ERR-001`).
- **Cruce de medianoche (ciclo de 1440 min):** un horario que rebasa las `00:00` (por ejemplo, `23:50` por `20` minutos hasta `00:10`) se evalúa en el ciclo circular completo para bloquear traslapes (`ERR-002`) y permitir horarios contiguos exactos (como iniciar a las `00:10`).

## 3. Riego manual prioritario (`Opción A`)
- El campo de riego manual sugiere **15 minutos** por defecto (editable entre **1 y 180 minutos**).
- Al iniciar el riego manual, el sistema pasa a **REGANDO** y abre la válvula simulada.
- Si llega la hora de un programa automático mientras hay un riego manual activo, el riego manual continúa sin interrupción y el programa coincidente se **omite sin reencolarse**, asentando el motivo en la bitácora.
- Al pulsar **Detener Riego**, corta el riego, pasa a **DETENIDO**, registra los minutos regados en la bitácora y evita un segundo paro redundante (`ERR-005`).

## 4. Fallas y diferencia entre restablecimientos
- **Provocar Falla:** cierra la válvula simulada de inmediato (`< 1.0 s`), pasa a **FALLA** y bloquea nuevos arranques con `ERR-004`.
- **Restablecer Sistema / Falla:** regresa el controlador de **FALLA** a **ESPERANDO** sin reanudar riegos cortados ni reencolar omitidos, y **sin borrar** programas ni bitácora.
- **Restablecer datos:** restaura los programas y la bitácora a los valores iniciales predeterminados del prototipo (no sustituye el restablecimiento de falla).
