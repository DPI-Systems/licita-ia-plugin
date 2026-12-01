---
name: preparar-oferta
description: Prepara la documentación de una oferta a una licitación pública con Licita IA siguiendo los procedimientos tipo de la plataforma (qué presentar en cada sobre, estudio de costes, modelos y anexos a rellenar). Úsala cuando pidan «qué tenemos que presentar», «hazme el estudio de costes», «prepara la oferta», «qué anexos hay que rellenar» o la lista de documentación de un sobre.
license: MIT
metadata:
  autor: DPI Systems
  servidor: https://licita-ia.es/api/mcp
---

# Preparar una oferta

## Antes de nada: Licita IA tiene que estar conectado

- Si no tienes disponibles las herramientas de Licita IA (no aparecen, o piden iniciar sesión),
  di a la persona que conecte Licita IA. En ChatGPT: Complementos → Licita IA → Conectar. En
  Claude: Personalizar → Conectores → Licita IA → Conectar.
  - Si no tiene cuenta, la crea en ese mismo paso, y al terminar vuelve sola a autorizar.
  - No respondas «no hay datos»: sin conexión no has consultado nada.
- Si combinas estos datos con los de otra fuente, di de dónde sale cada uno.

Licita IA guarda **recetas**: procedimientos tipo (estudio de costes, checklist de sobres,
extraer modelos) con sus fases y sus reglas de validación. Las ejecutas tú, fase a fase, y Licita
comprueba cada entrega con las MISMAS reglas que su agente en la web.

## 1. Elegir la receta y preparar la licitación

- `ver_receta()` sin argumentos lista las recetas disponibles.
- `ver_receta(procedimiento=<id o nombre>, licitacion_id=<id>)` devuelve el índice completo y el
  estado en esa licitación (con su tarjeta de progreso). Antes de empezar, di a la persona qué va
  a recibir: el estudio de costes, por ejemplo, vuelca partidas y generadores de gasto, no valora.
- Requisito: los documentos de la licitación PROCESADOS. Si no lo están, propón
  `procesar_documentos` y espera con `ver_trabajo`. No descargues los PDF a mano para seguir.
- Si la organización no tiene la receta disponible, dilo una vez y sigue con el método manual.

## 2. Ejecutarla, fase a fase

- `ver_receta(procedimiento, fase=<id>, licitacion_id)` da las instrucciones y los modelos de
  validación de la fase, enteros.
- Lee con `ver_tablas` (índice completo de tablas, filas de una tabla, BC3), `buscar_en_documentos`
  y `leer_documento` (por páginas devuelve los `chunk_id` para citar). Cita siempre con el
  `chunk_id` que te dieron: nunca lo inventes.
- Entrega CADA salida con `guardar_entregable`: te dice si valida y, si no, qué falla. Corrige y
  vuelve a entregarla hasta que valide. Las tablas largas, en tandas con `anadir=true`.
- Al final, `generar_excel` vuelca las salidas validadas al Excel con la marca de Licita, que queda
  en el Workbench.
- Cierra con un resumen: cuántas filas hay de cada tabla y TODOS los puntos a revisar que
  devuelve la tarjeta, uno por uno. No des la receta por terminada si alguna fase no valida.
- Lo que la receta marca como «sólo en la web» (rellenar el Word con la plantilla de la empresa)
  no se puede hacer desde aquí: dilo.
- Para la documentación propia de la empresa (certificados, solvencia acreditada, CV),
  `buscar_documentacion_corporativa`.

## 3. Método manual (sin receta)

1. `listar_documentos` y localiza el PCAP.
2. Busca «documentación a presentar», «sobre», «archivo electrónico», «DEUC», «declaración
   responsable», «anexo».
3. Construye la lista por sobre: documento, quién lo firma, formato, de dónde sale y página
   del pliego que lo exige.
4. Señala lo que suele hacer perder ofertas: compromisos de adscripción de medios, criterios
   que no pueden ir en el sobre administrativo, garantía provisional, plazo de presentación.

## 4. Entrega

Una tabla por sobre o fase, con la cita en cada fila, y al final lo que falta por decidir o
conseguir. Nunca inventes un requisito: si no está en el pliego, no va.
