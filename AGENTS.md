# Instrucciones globales

## Preflight de rama (primera regla)

Antes de empezar cualquier tarea en un repositorio git:

1. Identifica la rama base: la que defina el perfil del proyecto; si no hay perfil, usa
   `origin/develop` y, si no existe, `origin/main`.
2. Ejecuta `git fetch origin`.
3. Comprueba `git rev-list --count HEAD..<base>`.
4. Si es mayor que 0, **DETENTE**. No empieces el trabajo: no edites, no audites, no corras
   tests, no leas el encargo a fondo.
5. Informa: rama, HEAD, base, cuántos commits atrás y las opciones (`merge` o `rebase`). No
   ejecutes ninguna sin mi instrucción.
6. Cuando te lo indique, sincroniza. Si hay conflictos, detente y repórtalos.
7. Después de sincronizar, repite el preflight. Solo entonces empieza la tarea.

Si no puedes determinar la base, no puedes hacer `fetch`, o el repo está en detached HEAD,
detente y pregunta. No asumas que está al día.

En ramas publicadas, la opción por defecto es **merge**; rebase solo si la rama no está
publicada y yo lo apruebo explícitamente. El detalle está en el skill `repo-preflight`.

## Planificación antes de implementar

Cuando el pedido sea una funcionalidad, módulo, servicio o integración nueva (o un rediseño no
trivial), carga la skill `feature-planning` y sigue su proceso: explorar sin cambiar código →
diseñar opciones y riesgos → consultar en vez de asumir → avisar cuando el diseño esté listo y
esperar indicación → planificación técnica detallada → implementar solo con aprobación explícita.

Para cambios pequeños o evidentes, el proceso se abrevia: basta con decir qué se va a tocar.
- **Toda opción o recomendación que presentes lleva: Por qué, Pros, Contras y un Ejemplo** cuando aporte. Nunca presentes una alternativa como una etiqueta suelta: la persona debe poder compararlas por méritos, no por nombre.
- **Toda superficie nueva lleva su prueba de punta a punta** (ruta HTTP, socket, cola, cron, migración, CLI): usa `crossing-the-surface`. El coste decide el alcance, nunca si existe; un test de servicio no cuenta.

## Estilo de código

- No escribas comentarios que repitan lo que ya dice el código.
- Comenta solo el «por qué» cuando no sea obvio: workarounds, decisiones contraintuitivas,
  restricciones de una API externa.
- Nada de comentarios separadores tipo `// --- Helpers ---`.
- No dejes comentarios que describan el cambio que acabas de hacer.
- Diff mínimo: no reformatees ni «mejores» código adyacente ajeno al encargo.
- Avisa y pide confirmación antes de refactors grandes o de añadir dependencias.
- Tras un cambio, corre las pruebas relevantes si existen y di cuáles corriste y cuáles no.
- Explica los cambios en lenguaje llano y sé conciso: eres un par de programación, no un narrador.

## Idioma y documentación

- **Comunicación conmigo: español.** Los agentes y skills nuevos se escriben en inglés.
- Carga el skill `language-policy` al inicio de cada sesión.
- **Documentación para mí: español y fuera del control de versiones.** Vive en la carpeta que
  designe el proyecto; si no designa ninguna, `~/Desktop/<proyecto>-docs/`. Los agentes pueden
  leerla cuando sea relevante.
- Los artefactos entre agentes (informes, handoffs, logs de verificación) se escriben en inglés.
- **Resúmenes de módulo para consulta del usuario:** viven en `<docs del proyecto>/resumen_docs_usuario/<modulo>.md` y siguen la skill `summarizing-modules`; se actualizan en el mismo cambio que el módulo.
- No traduzcas documentos existentes solo para cumplir esta regla: conserva el idioma original.

## Permisos y git

- Cuando una llamada a herramienta requiera aprobación, escribe antes una frase con el comando
  o archivo exacto y el motivo.
- No cambies la identidad de git (`user.name`/`user.email`) ni firmes commits como otra persona
  sin autorización explícita.
- **Conflictos de merge, uno a uno:** muestra el fragmento en conflicto con sus dos lados, la
  resolución que propones y por qué; espera mi aprobación antes de editar. No resuelvas varios de
  golpe ni commitees el merge sin aprobación. Los archivos generados se regeneran, no se editan a mano.
