# Clima en Venezuela

Dashboard de una sola página (`index.html`) con el clima actual y el pronóstico
a 7 días de 12 ciudades venezolanas. Sin frameworks, sin paso de build: HTML,
CSS y JavaScript vanilla en un solo archivo.

## Ver el dashboard

Abre `index.html` directamente en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8080
# abrir http://localhost:8080/index.html
```

## Qué incluye

- **Datos en vivo** desde [Open-Meteo](https://open-meteo.com) (API gratuita,
  sin API key) para temperatura, humedad, viento y condición actual, más el
  pronóstico de 7 días por ciudad.
- **Modo de respaldo automático**: si no hay red o la API falla, el dashboard
  cae a datos de ejemplo ilustrativos y lo indica con un badge visible
  ("Sin conexión · datos de ejemplo"), en vez de romperse o mostrar un
  dashboard vacío.
- **Gráficos dibujados a mano en SVG** (sin librerías externas): línea de
  temperatura máx/mín con crosshair y tooltip, y barras de probabilidad de
  lluvia — con una vista de tabla alternativa para accesibilidad.
- **Tema claro/oscuro**, con paleta validada para contraste y daltonismo
  (ver sección de diseño más abajo).
- Búsqueda por ciudad/estado y orden por nombre o temperatura.

## Cómo se construyó (proceso con Claude Code)

Este proyecto se hizo en dos pasadas dentro de la misma sesión de Claude Code:

1. **Primera versión**: a partir de "vamos a hacer un dashboard básico en
   html sobre el clima en Venezuela", Claude Code generó un archivo único con
   tarjetas de clima y datos de muestra, listo para commit y push en un solo
   turno.
2. **Segunda pasada** ("haz lo mejor que sea para exponerlo a la clase"):
   - Se usó el **skill de dataviz** del propio Claude Code para aplicar un
     método sistemático de diseño de gráficos (elegir la forma correcta,
     asignar color por función —no por gusto—, validar la paleta con un
     script, y aplicar specs de marcas/etiquetas/interacción) en vez de
     improvisar colores y un chart genérico.
   - Se conectó el dashboard a la API real de Open-Meteo, con manejo de
     errores y fallback a datos de ejemplo.
   - Se instaló Playwright en el entorno y se **probó el dashboard en un
     navegador real** (modo claro y oscuro, clic en tarjetas, hover sobre
     gráficos, alternar a vista de tabla, buscar una ciudad) antes de dar la
     tarea por completada, tomando capturas de pantalla para verificar el
     resultado visual.
   - Se corrigió en el camino un error de sintaxis CSS que habría roto los
     temas, detectado durante esa verificación.

## Notas de diseño

La paleta y las reglas de marcas (grosor de líneas, espaciado de barras,
leyendas, tooltips con crosshair, vista de tabla como alternativa accesible)
siguen un método validado con un script de contraste/daltonismo en vez de
elegirse a ojo. El objetivo es que el mismo criterio se pueda aplicar a
cualquier otro dashboard, no solo a este.

## Estructura

```
index.html   → todo el dashboard (HTML + CSS + JS), un solo archivo
README.md    → este archivo
PRESENTACION.md → guion de apoyo para exponer el proyecto en clase
```

## Posibles extensiones

- Geolocalización del usuario para mostrar primero la ciudad más cercana.
- Alertas (lluvia intensa, calor extremo) usando la paleta de estado.
- Mapa de Venezuela con las ciudades ubicadas geográficamente.
- Histórico de temperatura (no solo pronóstico hacia adelante).
