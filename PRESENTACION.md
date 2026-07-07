# Guion para exponer Claude Code en clase

Usa este proyecto (`index.html`) como caso real: no es una demo preparada,
es el resultado real de dos prompts en una sola sesión. La idea es mostrar
el proceso, no solo el resultado final.

## 1. Qué es Claude Code (1 minuto)

Un agente de IA que corre en la terminal (o en la nube, como en esta sesión)
y que no solo **escribe código**: también **lee el proyecto, ejecuta
comandos, navega la web, prueba lo que construye y hace commit/push por su
cuenta**, con supervisión del desarrollador. La diferencia frente a "pedirle
código a un chat" es que aquí el agente **actúa** sobre un entorno real.

## 2. El punto de partida: un prompt en español informal

> "vamos a hacer una dashboard basico en html sobre el clima en venezuela"

Con eso, sin especificar ciudades, estructura ni estilo, Claude Code:

- Decidió qué ciudades incluir (12 ciudades principales, cubriendo varias
  regiones del país).
- Generó una interfaz completa (tarjetas, tipografía, layout responsive).
- Hizo commit y push a la rama de trabajo sin que nadie tuviera que escribir
  git a mano.

**Punto para la clase**: la ambigüedad no detiene al agente — toma decisiones
razonables y las deja abiertas a corrección, en vez de bloquearse pidiendo
specs perfectas.

## 3. La segunda vuelta: "haz lo mejor que sea para exponerlo a la clase"

Este prompt es deliberadamente abierto. Antes de escribir una sola línea,
Claude Code **preguntó** qué alcance querían (mejorar el dashboard, escribir
un README, o un guion de presentación) en vez de asumir. Eso es clave:

**Punto para la clase**: un buen agente no adivina silenciosamente decisiones
grandes — pregunta cuando la respuesta cambia el trabajo, y sigue solo
cuando el camino es claro.

Con el alcance confirmado (los tres), el agente:

1. Cargó su propio **skill de diseño de datos** (un conjunto de reglas y un
   script de validación de contraste/daltonismo) antes de tocar un gráfico.
2. Reescribió el dashboard para consumir **datos reales en vivo** (Open-Meteo,
   API pública sin key) con manejo de errores y fallback a datos de ejemplo.
3. Construyó gráficos SVG a mano (línea con crosshair + tooltip, barras de
   probabilidad de lluvia) siguiendo esas reglas de diseño.
4. **Instaló Playwright y abrió el dashboard en un navegador real** dentro del
   propio entorno para verificar tema claro/oscuro, clics, hover y búsqueda —
   y encontró y corrigió un error de CSS *antes* de entregarlo.
5. Escribió el README y este guion.
6. Hizo commit y push de todo.

## 4. Lo que esto demuestra (los puntos fuertes a resaltar)

- **De lenguaje natural a código funcionando**, sin que el humano escriba
  sintaxis.
- **Uso de herramientas reales**: terminal, navegador, sistema de archivos,
  git — no solo texto generado.
- **Verificación antes de entregar**: no se conforma con "el código compila",
  sino que *abre la app y mira qué pasa*, en dos temas visuales distintos.
- **Aplica conocimiento propio de forma consistente** (el skill de dataviz)
  en vez de improvisar colores o un chart genérico cada vez.
- **Maneja la ambigüedad con criterio**: pregunta cuando importa, decide
  cuando no.
- **Resiliencia**: el dashboard mismo tiene un fallback si la API externa no
  responde — mismo principio que el agente aplicó a su propio trabajo (probar
  y no asumir que "debería funcionar").

## 5. Sugerencia de demo en vivo

1. Muestra el `index.html` funcionando (abre en el navegador, cambia de tema,
   haz clic en una ciudad, pasa el mouse por el gráfico).
2. Muestra el primer commit vs. el segundo en git (`git log --oneline`,
   `git show` del primer commit) para contrastar la versión 1 con la versión
   final.
3. Lee en voz alta los dos prompts originales — la clase verá que la
   complejidad del resultado no vino de un prompt complicado, sino de la
   capacidad del agente de planear, usar herramientas y verificar su trabajo.

## 6. Preguntas frecuentes que puede hacer la clase

- **¿Escribe código perfecto siempre?** No — por eso se probó en el
  navegador y se encontró un bug de CSS antes de entregar. La verificación es
  parte del proceso, no un extra opcional.
- **¿Puede romper cosas?** Sí, por eso pide confirmación antes de acciones
  riesgosas (force-push, borrar archivos, etc.) y trabaja en una rama
  separada, no directo sobre producción.
- **¿Reemplaza a un desarrollador?** Actúa como un colaborador rápido que
  necesita dirección y revisión — el criterio de qué construir y cuándo
  aceptar el resultado sigue siendo humano.
