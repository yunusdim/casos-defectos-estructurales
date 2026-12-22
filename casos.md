# Casos — defectos estructurales reportados

Corte: 2026-09-09. Abre la segunda línea de casos, sobre gobierno determinista de contexto, a partir de RICK Runtime v9. La auditoría en vivo de los 33 casos de la primera línea es del 18-ago. La actualización previa fue del 17-ago (incorpora el movimiento del 16-ago en 6 casos — 4 cierres nuevos y 2 respuestas sustantivas de mantenedor — sobre la base del segundo rastrillaje de 6 categorías nuevas y el filing de 11 issues más: 9 en vivo + 2 code-only). Ledger de todos los casos donde participé: qué se planteó, qué aporté, qué pasó, si hay historia o no. Verificado contra el estado real de cada issue/discussion/reporte, no contra memoria de sesión. Movimientos verificados al 16-sep-2026 registrados en cada caso afectado y en la sección de circulación de Engine Provenance al final. El 14-oct-2026 se agregó el caso 44 (primera línea, ruff #1149): el índice pasa a 44, el censo agregado sigue siendo el del 9-sep (33 en primera línea, 10 en segunda, 43 indexados a esa fecha). El 17-oct-2026 se actualizó la circulación de goose #11041: el punto que dejé quedó en el código (PR #12914) y candado con test. El 28-oct-2026 se actualizaron contra el estado en vivo los casos 2, 7, 10, 11, 14, 18, 23, 32 y 34 (cierres de dependency-cruiser #1078, maven-pmd-plugin #724 y transformers #29279; eslint #21223 en agenda del TSC; diff_cover #619 pasa a incierto); con eso se recontó el censo en vivo: 44 indexados (34 en primera línea, 10 en segunda), 42 issues con 14 cerrados y 28 abiertos, más 1 comentario en discussion y 1 reporte MSRC, y 30 casos con respuesta registrada del proyecto (comentario, acción o cierre). El 3-nov-2026 se actualizaron los casos 11 (SwiftLint #6871: PR #6872 cerrada por su autor) y 28 (simian #23: reproducido, fix del CLI en PR #28); el censo pasa a 31 casos con respuesta y 13 sin respuesta. El 27-nov-2026 se actualizaron contra el estado en vivo los casos 6, 7, 9, 10, 20, 38 y 43 y la circulación (claude-code #81562 y oh-my-pi #10294, cerrados por inactividad); el censo pasa a 18 cerrados y 24 abiertos entre los 42 issues, y a 33 casos con respuesta y 11 sin respuesta. El 4-dic-2026 se actualizó el caso 29 (audit-ci #356, cerrado con respuesta); el censo pasa a 19 cerrados y 23 abiertos, y a 34 casos con respuesta y 10 sin respuesta. El 14-dic-2026 se actualizaron los casos 1 (ArchUnit #1700, primera respuesta del mantenedor) y 28 (simian #23, cerrado); el censo pasa a 20 cerrados y 22 abiertos, y a 35 casos con respuesta y 9 sin respuesta. El 22-dic-2026 se actualizaron los casos 16 (bandit #1467: un tercero probó el fix, otro publicó un segundo fix, respondí el mismo día) y 6 (spec-kit #4106, cerrado por el bot de stale el 20-dic junto con la PR #4160); el censo pasa a 21 cerrados y 21 abiertos, y sigue en 35 casos con respuesta y 9 sin respuesta. El Resumen de abajo queda como censo del 9-sep.

Resumen: 31 issues de GitHub + 1 comentario en discussion + 1 reporte MSRC = 33 casos en la primera línea (+ 1 intento bloqueado, mypy-baseline, no cuenta como caso), más 10 en la segunda: 43 en total. 11 cerrados: 4 con resultado a favor (import-linter #375 completed con la PR #376 mergeada y crédito en docs/authors.md; jscpd #938 implementado y publicado en la release v5.1.0; knip #1949 aceptado y derivado a #1532, que al 9-sep sigue abierto; gemini-cli #28859 completed con la PR #29252 del mantenedor mergeada el 8-sep), 3 con comentario del mantenedor (phpstan #15078 completed tras respuesta sustantiva, golangci-lint #6714 declined, deptry #1654 not-planned con "AI slop") y 4 sin ningún comentario (dependency-check #8751, pip-audit #1113 y diff_cover #619, todos not-planned/completed mudos, más Hypothesis #4854 cerrado por política de AI). Entre los abiertos con intercambio real: SwiftLint #6871 tiene PR de fix abierta por un tercero; dependency-cruiser #1078 con las dos propuestas aceptadas como trabajo futuro; eslint #21223 etiquetado `core` y `feature`, con la implementación en discusión en el equipo; eslint #21226 respondido con repro verificado tras el pedido de caso de uso; stylelint #9438 retitulado por el mantenedor (jeddy3) y aceptado como pedido de función; gitleaks #2239 y bandit #1467 reproducidos de forma independiente por terceros. MSRC: cerrado el 24-ago-2026 como Low severity, sin CVE, fix planificado — detalle completo en el caso 15. El resto, sin respuesta todavía.

---

## 1 · TNG/ArchUnit #1700

**Link**: https://github.com/TNG/ArchUnit/issues/1700
**Estado**: Open, label `question`. **schulzjo-tng (mantenedor) se asignó el issue el 14-dic y preguntó; respondí el mismo día.**

Qué planteé: `FreezingArchRule` está bien diseñado (absorbe violación puntual, no permite la clase — no degenera como el criterio de separación genérico predice). El gap: no expone el tamaño del store congelado ni su delta. Un build verde con el store creciendo 40 líneas y uno con el store bajando 40 son indistinguibles desde afuera. Pedí exponer store size / delta.

Qué pasó:

**14-dic-2026**: schulzjo-tng se asignó el issue, le puso el label `question` y preguntó dos cosas: si `freeze.store.default.allowStoreCreation=false` y `allowStoreUpdate=false` no resuelven la observación, y qué formato de reporte propongo para el número de violaciones (por ejemplo un JUnit report para la CI), porque no le quedaba claro el problema.

**14-dic-2026**: respondí planteando primero el problema: un build verde con una regla congelada solo dice que no apareció una violación desconocida, no si la deuda congelada baja o sube. Las dos propiedades vuelven el store de solo lectura en CI y cierran ahí el crecimiento silencioso, pero no cubren el flujo donde el store se actualiza localmente y se commitea. Como formato propuse una línea por regla congelada en la salida del test, con la cantidad de violaciones almacenadas y cuántas se sacaron y agregaron desde la última escritura del store, visible en el log o el system-out de JUnit.

Pendiente: respuesta del mantenedor.

---

## 2 · sverweij/dependency-cruiser #1078

**Link**: https://github.com/sverweij/dependency-cruiser/issues/1078
**Estado**: **Closed (completed)** el 22-sep por el owner. **v18.3.0 con delta y shrink-only, v18.4.0 con entradas stale en los reporters y exit no-cero.**

Qué planteé: el known-violations file hace bien la granularidad (por instancia, no por regla), y ya imprime el count en cada corrida verde — mejor que la mayoría. Pero el count es nivel, no cambio: `⚠ 20 known violations ignored` es igual si el store creció de 12 a 20 o bajó de 28 a 20. Pedí delta contra el archivo en disco, y/o modo shrink-only para `depcruise-baseline`.

Qué pasó — verificado en vivo el 16-sep-2026:

— **sverweij** (owner) publicó la **v18.3.0** con las dos propuestas y una tercera pieza: conteo de delta al actualizar la baseline (total, nuevas, existentes, removidas), un modo shrink-only que no admite violaciones nuevas, y el flag `--baseline-shrink-only`. PRs #1079 (delta), #1085 (prune/shrink-only) y #1088 (flag CLI). Me etiquetó al anunciar la release.

— Respondí agradeciendo y pidiendo que confirme un solo punto de diseño: que la clave de comparación excluya la severidad. Un retune warn a error es la misma violación para el ratchet y no debe resurgir el set entero como nuevo; un cambio de from/to bajo la misma regla sí es otra. Pendiente su confirmación de la clave.

Resultado del caso: las dos propuestas planteadas, escritas y publicadas por el owner en una release.

**16-sep-2026**: sverweij confirmó que la severidad queda fuera de la clave de comparación, y sugirió anotarlo en la documentación.

**22-sep-2026**: sverweij publicó la **v18.4.0**: los reporters que emiten violaciones (`err`, html, markdown) muestran la cantidad de entradas stale de la baseline, y los que corresponde pueden salir con código no-cero cuando hay stale. Según el owner la v18.3.0 salió el 13-sep. Con las dos versiones dio el issue por resuelto y lo cerró como completed.

**28-oct-2026**: respondí confirmando que las dos mitades quedan cubiertas (el conteo visible y ahora su cambio) y que vale documentar que la severidad no entra en la clave, porque eso evita que un cambio de severidad se lea como churn.

Sin pendientes.

---

## 3 · seddonym/import-linter #375

**Link**: https://github.com/seddonym/import-linter/issues/375
**Estado**: Open. **Respuesta sustantiva del owner: descarta (a), acepta (b) y ofrece PR.**

Qué planteé: `ignore_imports` con entradas literales está bien (absorción por instancia) y `unmatched_ignore_imports_alerting` (default error) fuerza a limpiar excepciones muertas — ambos correctos. El gap: los wildcards (`**`) rompen ambas garantías a la vez, permiten una clase entera y quedan "matched" mientras el conjunto que cubren crece de 1 a 40 sin que nada alerte. Pedí (a) trackear match count por expresión wildcard y alertar cuando crece, y (b) reportar el total de imports ignorados en un contrato KEPT.

Qué pasó — verificado en vivo el 17-ago-2026:

— **seddonym** (owner) respondió reformulando el planteo en sus términos: *"the use of wildcards in ignore_imports can mask new violations being added"*, y lo defendió como comportamiento intencional: *"Arguably, that's the point of expressions with wildcards in them... If you want the contract to fail if a new violation is added, just don't use wildcards - list each import individually."*

— Descartó **(a)** con una razón técnica concreta: *"I think I'm going to rule this one out for the moment. At the moment the linter is stateless, that would be a big change."*

— Aceptó **(b)**: *"I'm certainly open to this."* Propuso formato concreto (`Territory layers KEPT (3 ignored imports)`) tras un flag de CLI, con la reserva de que por sí solo quizás no alcance para detectar aumentos, y cerró con *"Happy to consider a PR for it."*

— Adelantó que la UI interactiva futura sería el lugar para el detalle de qué imports matchean cada ignore.

— Respondí el 17-ago-2026: concedí el punto del wildcard, acepté el descarte de (a) por el argumento del linter stateless, y **tomé la PR de (b)**. Adopté el formato que él mismo propuso, respondí su reserva de que el conteo por sí solo no deja ver los aumentos (correcto dentro de una corrida, pero el número queda en el log del build y el aumento aparece en un diff de CI entre corridas), y dejé tres definiciones a cerrar antes de escribir la PR: nombre y default del flag (`--show-ignored-counts`, off por default), caso cero (omitir el paréntesis o imprimir `(0 ignored imports)`), y semántica del conteo (aristas del grafo ignoradas vs entradas de `ignore_imports` que matchearon — para un wildcard que cubre 12 aristas dan 12 y 1; propuse aristas).

— **seddonym respondió el 19-ago-2026 con la especificación cerrada**: sin flag nueva ("just add it to the output"), se omite el paréntesis si el conteo es cero, y el conteo es el tamaño del set `imports_to_remove` de `remove_ignored_imports` — exactamente lo que yo había propuesto como default. Dio además el formato de salida exacto.

— **PR abierta el 19-ago-2026: `seddonym/import-linter#376`**, "Show count of ignored imports in contract output", contra `main`. Implementa la especificación al detalle: la función devuelve ahora `(warnings, ignored_import_count)`, los cinco tipos de contrato lo propagan a `ContractCheck`, y `render_contract_result_line` imprime el sufijo nuevo, omitido en cero. Test unitario existente actualizado con el conteo esperado, más entradas en `docs/release_notes.md` y `docs/authors.md`. Corrida real de `pytest` (243 tests) y del comando `import-linter lint` contra un proyecto de prueba, con salida idéntica al ejemplo que dio el propio seddonym.

— **seddonym revisó la PR el 19-ago-2026 y pidió cambios** (`requested changes`), con tres observaciones. Una de formato: que el conteo de ignorados no se imprima como un bloque aparte del de warnings sino combinado en una sola cláusula (`My contract KEPT (19 ignored imports, 1 warning)`), y dio los cuatro casos exactos. Una de cobertura: `render_contract_result_line` no tenía ningún test, y señaló dónde agregarlo y que había que darle soporte al contrato de prueba para recibir el conteo. Y una de compatibilidad hacia atrás, la de fondo: cambiar el tipo de retorno de `remove_ignored_imports` de `list[str]` a tupla rompe a quien tenga contratos personalizados que la llamen. Pidió un camino de transición — parámetro opcional o función nueva, con `DeprecationWarning` anunciando el cambio para 2.15 — y de paso propuso devolver un objeto más rico, `ImportRemoval`, con los imports removidos y los warnings.

— Le pregunté cuál de las dos opciones de compatibilidad prefería antes de escribir nada. Respondió el 19-ago que le daba lo mismo: *"I'm not sure. I'd like to get to a point where the API is clean again in a further release, open to either approach, whichever seems best."*

— **Los tres cambios se pushearon el 23-ago-2026, commit `7a16f7d`.** El sufijo ahora es una sola cláusula que combina ambos conteos, omitiendo la parte que valga cero. Se agregó `TestRenderContractResultLine` cubriendo las cuatro combinaciones más el caso BROKEN, con el campo `ignored_import_count` sumado al contrato de prueba tal como él indicó. Para la compatibilidad elegí la función nueva, por su propio criterio de que la API termine limpia: `remove_ignored_imports` conserva su firma y su comportamiento pero emite `DeprecationWarning` apuntando a 2.15, y la nueva `remove_ignored_imports_and_report` devuelve el `ImportRemoval` que él bosquejó, con `ignored_import_count` como propiedad derivada de `removed_imports`. Los cinco tipos de contrato pasaron a la función nueva. Corrida real de `pytest` (475 tests, excluyendo los que requieren el extra `[ui]`) y del CLI, con la salida combinada verificada. Tras el push GitHub marcó las tres observaciones como `Outdated`.

— **Mergeada el 24-ago-2026.** seddonym la aceptó e incorporó a `main`, cerrando el issue #375 como completado. Antes del merge aplicó él mismo cuatro ajustes de criterio propio: acortó la nota de release, retiró un comentario explicativo, quitó el `DeprecationWarning` de `remove_ignored_imports` — conservando la función nueva pero sin el aviso — y unificó el color del conteo de ignorados con el de los warnings. La rama quedó en 7 commits, 309 líneas agregadas y 19 eliminadas.

— Resultado del caso: planteo aceptado en su parte (b), especificado por el owner, implementado y **mergeado al proyecto**. La feature queda en la próxima release de import-linter, y la autoría figura en `docs/authors.md` del repositorio.

---

## 4 · openrewrite/rewrite #8498

**Link**: https://github.com/openrewrite/rewrite/issues/8498
**Estado**: Open. Sin historia — 0 comentarios de mantenedores (solo bot de project automation agregándolo al board).

Qué planteé: `runRecipeCycles` sale por tres caminos (fixpoint, panic, budget agotado) y los tres devuelven el mismo `RecipeRun`, sin distinguir cuál fue. Argumenté con mi propio trabajo en reparación estructural iterada: la salida por budget agotado no es un resultado, es un artefacto de control — y cité un issue previo del propio repo (#2415) cerrado con una respuesta que trata ambas salidas como equivalentes. Pedí exponer cycle count y/o razón de terminación.

Qué pasó: nada aún, más allá del bot de triage.

---

## 5 · HypothesisWorks/hypothesis #4854 — CERRADO

**Link**: https://github.com/HypothesisWorks/hypothesis/issues/4854
**Estado**: **Closed** (por el mantenedor).

Qué planteé: sugerencia de documentación — un property test que lee su umbral desde el módulo bajo test es tautológico (no puede fallar aunque el umbral esté mal), y property-based testing empuja exactamente hacia esa forma por buenas prácticas (no duplicar el literal). Con medición propia: 17 de 19 reglas de una suite siguieron en verde con una constante rota a propósito. Propuse la regla del "un ancla": un solo test que fija el valor literal, el resto referencia la constante real.

Qué pasó — con historia real:
— **Liam-DeVoe** (mantenedor) cerró el issue citando la política de uso de AI del repo (CONTRIBUTING.rst#ai-policy) — el issue no tenía el disclosure requerido de asistencia por IA.

— Respondí reconociendo el error explícitamente ("Fair, and my mistake"), aclaré los términos que la política pide (dirección de la investigación, verificación de fuentes, responsabilidad del contenido), notifiqué que agregué disclosure a los demás issues abiertos, y ofrecí reescribirlo más corto y en palabras propias si el maintainer lo prefería.

— Sin respuesta posterior. Issue permanece cerrado, sin reapertura.

---

## 6 · github/spec-kit #4106 — el caso con más interacción

**Link**: https://github.com/github/spec-kit/issues/4106
**Estado**: **Closed (not planned)** el 20-dic por el bot de stale, tras 30 días sin actualización. **Preset mergeado al catálogo de la comunidad (16-sep). PR de un tercero (#4160) que lo llevaba al core, cerrada sin merge por el mismo bot el 20-dic.**

Qué planteé: `/speckit.analyze` no detecta cuando un vocabulario cerrado (un set de valores admisibles) se enumera distinto en distintas partes de una spec — ni la verificación estructural ni el oráculo de trayectorias lo cubren. Con un caso medido propio: un sistema de 40 módulos generado por contrato, 4 defectos sobrevivieron verificación completa, los 4 eran la misma clase de error (transcripción de una definición), uno de ellos exactamente este.

Qué pasó — historia sustancial:
— **mnriem** (colaborador) respondió pidiendo que se construya primero como preset para ver cómo funciona en la práctica.

— Acepté, pregunté sobre la forma correcta de extender un comando core sin tener que mantener una copia completa. mnriem aclaró: los presets soportan append/prepend/wrap, no solo replace.

— Publiqué una **corrección propia** sobre el caso motivador original (el párrafo que describía el defecto estaba mal — las dos enumeraciones del contrato entregado en realidad coincidían, la que difería era un estado intermedio de la corrida, no el artefacto final) — con errata publicada en Zenodo (DOI 10.5281/zenodo.21926137), y honestamente señalé qué le cuesta esto al pedido original (el check propuesto no habría atrapado ese caso específico).

— Aporté un caso real distinto encontrado con un checker propio corriendo sobre 6 contratos propios (553 declaraciones), con una divergencia real de 4 vs 6 miembros del mismo set.

— Construí el preset (append, no copy), con 3 fixtures (1 positivo, 2 controles negativos), reporte de coverage obligatorio, y honestidad explícita sobre 3 corridas del check contra sus propias fixtures donde 2 de 3 dieron resultado correcto por razón equivocada (grouping fallaba silenciosamente).

— **mnriem**: "Solid — appreciate the correction, and the 4-vs-6 case is squarely what this is for. Looking forward to the preset." — feedback positivo explícito.

— Reporté medición de campo sobre 11 contratos reales propios: 5 no aplican, 6 con 303 declaraciones inspeccionadas, 44 reconocidas (15%), 0 divergencias — con la limitación declarada de que sé que hay una divergencia real en ese corpus que el check no puede alcanzar (es contra la fuente, no entre declaraciones).

— **mnriem**, 17-ago-2026: *"Looks like solid progress. Have you rolled it into a preset we can include in the community catalog? Did I miss that?"* — pide el preset explícitamente y menciona inclusión en el community catalog.

— **Un tercero abrió una PR sobre este issue: `github/spec-kit#4160`**, "feat(analyze): detect closed vocabulary drift", por **AnkitPorwal04**, desde `AnkitPorwal04:feat/4106-closed-vocabulary-analysis`, declarando *"Fixes #4106"*. No tengo relación con esa PR ni forkeé el repo. Su propio disclosure declara que fue implementada, testeada y redactada de forma autónoma por OpenAI Codex (GPT-5), y que el operador humano eligió el objetivo pero no revisó el patch línea por línea antes de mandarlo. Mete el pass directo en el core bundled (`templates/commands/analyze.md` más un test), 2 archivos, 1 commit, checks en verde.

— **Estado de esa PR: mnriem pidió cambios** ("Please address Copilot feedback"). El review automático marcó, entre otras cosas, dos puntos que tocan directamente lo que planteé: (1) que meter el pass en el core saltea el rollout acordado en este issue, que era preset primero y después catálogo; y (2) que reportar solo el mismatch count sin cobertura de reconocimiento deja un cero indistinguible de un pass que no reconoció nada — el mismo argumento de count-sin-identidad del issue origen, encontrado de forma independiente.

— Respondí el 17-ago-2026 abriendo con "Not yet", con la evidencia de composición (383 líneas materializadas, core intacto en la línea 161, pass agregado en la 269), la verificación mecánica de las reglas contra las tres fixtures, los tres archivos que faltaban, y el plan de submission. Declaré también que #4160 no es mía y que no estuve involucrado, y aporté dos hallazgos que le pegan: el punto de cobertura es el mismo que el review automático ya había levantado, y el problema de unidad de `declarations inspected` aplica a cualquier implementación en prosa de este pass, incluida esa.

— **Preset publicado el 17-ago-2026**: `github.com/yunusdim/spec-kit-preset-closed-vocabulary`, MIT, 14 archivos, tag `v1.0.0`. Las dos correcciones que había comprometido quedaron aplicadas antes de tagear: la unidad de `declarations inspected` fijada en líneas no vacías, y la regla de relación declarada explicitada como evaluada antes de agrupar, con el caso `shipment status` / `order status` como ejemplo de que la estabilidad es por regla y no por suerte.

— **Entrada submiteada al catálogo**: PR `github/spec-kit#4179`, desde `yunusdim:patch-1`, con la entrada ordenada alfabéticamente entre `claude-ask-questions` y `command-density`. `download_url` coincide carácter por carácter con el comando de instalación del README. No pedí el label `preset-submission` — lo aplica un mantenedor en triage. Faltaba además la fila en la tabla de `docs/community/presets.md` que exige `PUBLISHING.md`; quedó agregada en la misma rama.

— **Corrección, 18-ago-2026.** La versión anterior de esta entrada, y el propio cuerpo del PR #4179, afirmaban que la corrida end-to-end se había hecho con un modelo leyendo la prosa compuesta y que los tres resultados coincidían con la corrida mecánica. Eso no había ocurrido: lo verificado era mecánico, regla por regla, contra las tres fixtures. Peor, el `evidence/RESULTS.md` que viajaba dentro del tag `v1.0.0` declaraba la tabla de resultados como pendiente, contradiciendo la afirmación desde el propio release. Lo levantó el review automático de Copilot en el PR. Corregido en el cuerpo del PR, en el comentario de este issue, y acá.

— **Release `v1.0.1`, 18-ago-2026**: `evidence/RESULTS.md` con la tabla completada desde corridas reales — `001-divergent` dispara, `002-agreeing` y `003-declared-subset` quedan en silencio, cada una con su cobertura declarada. El catálogo y la fila de la documentación apuntan a ese tag.

— **Issue de submission `github/spec-kit#4192`, 18-ago-2026**: mnriem pidió abrirlo para que corran los workflows automáticos del catálogo — la validación se dispara sobre el issue, no sobre el PR. Creado con la plantilla oficial. Label `enhancement`, sin `preset-submission` todavía.

— Issue sigue abierto. Último comentario de mnriem: *"Nice progress!"*. Pendiente, y todo de terceros: aprobación de los workflows del PR #4179 y cierre de CodeQL, más el label `preset-submission` sobre #4192 en triage.

— **16-sep-2026**: el preset quedó **mergeado en el catálogo de la comunidad** (PR #4201, cerrado por mnriem con *"Thank you!"*), y el issue de submission #4192 quedó cerrado como completado. Volví a este issue con el link del preset publicado, y dejé en la PR de core #4160 las dos advertencias de haber construido el instrumento: reportar coverage en cada corrida (declarations inspected vs recognised, para que un cero no se lea como limpio) y fijar la unidad de `declarations inspected`, hoy indefinida, para que dos agentes sobre la misma spec no reporten coberturas distintas. #4160 sigue abierta con cambios pedidos por mnriem.

**17-nov-2026**: el bot marcó stale el issue #4106 y la PR #4160; ambos se cierran solos a los 30 días sin una actualización sustantiva. La última intervención del mantenedor (mnriem, 17-sep) difiere el cambio de core hasta reunir evidencia de agentes antes y después; el preset sigue en el catálogo.

**20-dic-2026**: el bot cerró el issue #4106 como not planned y la PR #4160 sin merge, los dos por inactividad. Nadie escribió en ninguno de los dos hilos después del 17-nov. La última palabra del mantenedor sigue siendo la del 17-sep: el preset queda como opt-in y la inclusión en core es una decisión aparte, que necesita corridas de agente antes y después mostrando qué se le escapa al analyze actual, qué atrapa el pass y dónde se queda callado. Reabrirlo requiere esa evidencia.

---

## 7 · eslint/eslint #21223

**Link**: https://github.com/eslint/eslint/issues/21223
**Estado**: **Closed (not planned)** el 29-oct por nzakas: el TSC rechazó la propuesta. El gap había sido confirmado por el equipo el 26-oct.

Qué planteé: distinguí este pedido de dos issues previos relacionados y cerrados (#19321 cerrado como duplicado de #17609; #17609 resuelto por detección de fixes circulares en v9.23.0) — argumenté que la detección circular no cubre el caso real: salida silenciosa por `MAX_AUTOFIX_PASSES` agotado con fixes pendientes. Mismo argumento de fondo que en openrewrite: presupuesto agotado no es un resultado, es un control.

Qué pasó — verificado en vivo el 16-ago-2026:

— **mdjermanovic** (mantenedor) respondió citando mi propia línea del pedido y preguntando: *"Can you please clarify the request? Is it to emit a warning (`process.emitWarning()`) when fixable errors remain after 10 fix passes for a file?"*

— Confirmé: *"Yes, exactly that — emit a warning (or equivalent) when the loop exits at MAX_AUTOFIX_PASSES with fixable errors still remaining, distinct from the existing circular-fix warning."*

— **18-ago-2026**: el issue quedó etiquetado `core` y `feature`, y entró al proyecto Triage. **solp721** revisó `verifyAndFix` y confirmó el diagnóstico desde el código — la salida por límite de pasadas cae del loop sin registrar nada, mientras el caso circular ya pasa por `WarningService` — y cerró ofreciéndose: *"if you aren't planning to implement this yourself, I'd like to give it a shot once it's accepted."*

**1-sep-2026**: lyh7c00 abrió la PR #21288 con la forma acordada. Se cerró sin merge el mismo día: mdjermanovic indicó que el issue todavía no estaba aceptado.

**6-sep-2026**: le pasé la implementación a lyh7c00 y ofrecí revisar la PR.

**7-oct-2026**: el bot marcó el issue para auto-cierre. Comenté antes del vencimiento con el estado de la implementación, y que el formatter propuesto por DMartens va encima de esto, no en su lugar.

**26-oct-2026**: SwetaTanwar confirmó que el gap es real y que no lo cubren #17609 ni el warning de circular fixes de v9.23.0. Por ser cambio de comportamiento del core (semver-minor) lo puso en agenda del TSC con un resumen. Labels nuevos: `evaluating` y `tsc agenda`.

**29-oct-2026**: el TSC rechazó la propuesta en su reunión del 29-oct y dejó el comportamiento sin cambios. nzakas cerró el issue como not planned con la resolución.

Sin pendientes.

---

## 8 · phpstan/phpstan #15078 — CERRADO, de la respuesta más hostil a cierre técnico

**Link**: https://github.com/phpstan/phpstan/issues/15078
**Estado**: **Closed** (completed, por el mantenedor).

Qué planteé: `ignoreErrors` de PHPStan es más fuerte que la mayoría de baselines comparables — bounded en ambas direcciones (más ocurrencias de las registradas, falla; menos, también falla con `reportUnmatchedIgnoredErrors`). El gap está adentro de un mismo bucket `(path, message-regex) → count`: reproducido, arreglé una violación real e introduje otra distinta del mismo tipo en el mismo archivo, el count se mantuvo en 2, `[OK] No errors`.

Qué pasó — con historia real, verificado en vivo el 2026-08-15:
— **ondrejmirtes** (mantenedor) respondió primero: *"I'm sorry, this is unreadable AI slop. Please tell me in plain words what are you asking."*

— Respondí en términos llanos, reformulando la afirmación en una frase, y señalé directamente que el tono no correspondía a cómo se abre una respuesta a un reporte, sin escalar ni disculparme de más.

— **ondrejmirtes** volvió con una respuesta sustantiva: *"The current granularity is a good compromise which works pretty well. Finer granularity would require tracking exact lines and recompute them based on Git diffs. There are projects that do that, like https://github.com/DaveLiddament/sarb."* — reconoce el gap, lo justifica como trade-off deliberado, y señala una herramienta externa (sarb) que sí trackea por línea vía diffs de Git.

— Cerrado como completed. Sin reapertura.

---

## 9 · rubocop/rubocop #15570

**Link**: https://github.com/rubocop/rubocop/issues/15570
**Estado**: **Closed (completed)** el 11-nov por bbatsov. **PR #15705 de un tercero (aprylewu) mergeada: el fix entró al código.**

Qué planteé: `TodoAudit#offending_cops_without_todo` filtra por `File.file?`, que es `false` para un string con glob — así que cualquier entrada `Exclude` con wildcard (`**/*_spec.rb`, típico en cops de RSpec generadas automáticamente) nunca entra al set auditado, nunca se marca como stale. Verificado con búsqueda de código: ~6.300 repos con este patrón, incluyendo proyectos grandes (mongodb/mongoid, gocardless/statesman). Pedí expandir los globs antes del filtro.

Qué pasó:

**12-sep-2026**: aprylewu abrió la PR #15705 ("[Fix #15570] Fix false unused todo reports for glob exclusions"). Expande cada entrada de exclusión a los archivos fuente que matchean y la conserva si alguno sigue reportando el cop, en vez de tratar el glob como nombre literal.

**11-nov-2026**: bbatsov mergeó la PR #15705 (commit 3c84b02) y el issue cerró como completed. Es lo que pedí: expandir los globs antes del filtro.

Sin pendientes.

---

## 10 · eslint/eslint #21226 — el caso original de la línea de trabajo

**Link**: https://github.com/eslint/eslint/issues/21226
**Estado**: Open, labels `core` y `enhancement`, en Feedback Needed. **fasttime pidió opinión del equipo sobre la propuesta (28-oct); respondí sus dos objeciones el 27-nov.**

Qué planteé: `eslint-suppressions.json` bucketiza por `(file, rule) → count`, no por identidad de violación. Reproducido: 2 violaciones reales suprimidas (count: 2), arreglé una, introduje otra distinta en el mismo archivo, el count se mantiene en 2 — ni el lint normal ni `--prune-suppressions` (la herramienta de auditoría dedicada) lo detectan. Pedí que `--prune-suppressions` marque, al menos como warning, buckets donde el count coincide pero el set de ocurrencias cambió.

Qué pasó: este es el issue origen — todos los demás casos de "count sin identidad" (stylelint, oxc, golangci-lint, phpstan, swiftlint) citan este issue como precedente.

— **fasttime (mantenedor) respondió el 30-ago-2026 con una objeción de forma, no de fondo**: que estaba planteado como lluvia de ideas y no como pedido de cambio, que la única referencia externa era un texto mío, y que sin un caso de uso concreto no podían convertirlo en tarea accionable. Ofreció como alternativa aclarar la documentación. El issue quedó etiquetado `needs info`.

— **Respondí el 1-sep-2026 concediendo la objeción de encuadre** — era un planteo de problema, no un pedido de cambio — y aportando lo que faltaba. Repro verificado contra **v10.9.1** (más nueva que la v10.8.1 del reporte original, así que el comportamiento sigue vigente), más dos controles que aíslan el defecto: con el count subiendo de 1 a 3 reporta las tres violaciones y sale con código 1; con el count bajando de 2 a 1, `--prune-suppressions` reescribe el archivo correctamente; con el count igual y el conjunto intercambiado, no pasa nada en ninguno de los dos comandos. El mecanismo funciona en ambas direcciones del cambio de conteo y falla solo en el swap — eso lo vuelve un hueco puntual y no el diseño previsto.

— Caso de uso declarado: un equipo adopta supresiones en masa sobre un archivo heredado para destrabar CI, con intención de ir bajando el bucket. Alguien arregla una violación y escribe otra de la misma regla en el mismo archivo. CI queda verde, el count no se mueve, `--prune-suppressions` no reporta nada, y la señal de que la deuda baja nunca se dispara. El equipo no recibe crédito por el arreglo ni aviso por la regresión.

— Pedido acotado y compatible hacia atrás: dejar `count` como está —ninguna corrida existente cambia de comportamiento— y guardar junto a él un digest derivado del contenido por bucket `(archivo, regla)`, por ejemplo un hash sobre los mensajes de violación ordenados, para que `--prune-suppressions` avise cuando el digest cambia y el conteo no. No es por número de línea, así que ediciones en otra parte del archivo siguen sin romper el matching. Versión mínima alternativa ofrecida: un flag que solo reporte los buckets que cambiaron de identidad, sin hacer fallar la corrida.

— Deliberadamente no cité ningún texto propio en la respuesta. La objeción de fasttime sobre la autorreferencia era correcta.

**1-sep-2026**: fasttime objetó que los mensajes de violación no son identidad (muchas reglas repiten el mismo mensaje) y que cambian entre versiones, y preguntó cómo manejan otras herramientas las supresiones obsoletas.

**11-sep-2026**: respondí concediendo las dos objeciones y descartando el digest sobre mensajes. Aporté cinco herramientas (jscpd, SwiftLint, gitleaks, bandit, dependency-cruiser) y la convergencia: hashear el contenido suprimido, nunca su descripción. Propuesta: digest sobre el texto normalizado del rango suprimido, que reporta sin invalidar.

**21-sep-2026**: fasttime resumió la propuesta (hash del texto normalizado del rango reportado), dijo que el cambio requiere un RFC, pidió actualizar la descripción con la propuesta concreta y remitió a #16755.

**21-oct-2026**: el bot marcó el issue como Stale (auto-cierre a los 7 días sin actualización).

**28-oct-2026**: reescribí la descripción con la propuesta concreta (digest sobre el texto normalizado del rango, count sin cambios como gate, reporta sin invalidar, compatible hacia atrás), con prior art, #16755, DOI y ledger. Comenté que está lista para el RFC o la PR.

**28-oct-2026**: fasttime sacó los labels `needs info` y `Stale` y movió el issue a Feedback Needed. Resumió la propuesta (avisar cuando una violación suprimida se arregla en un lugar y aparece en otro con el conteo igual), la vio útil para el escenario y marcó dos costos: complejidad de mantenimiento y la dificultad en reglas que reportan seguido el mismo texto (no-console). Repitió que hace falta un RFC y pidió opinión a @eslint/eslint-team.

Un tercero (charlesnpx) referenció el issue desde bigbizze/lintai#13 ("bulk suppressions compatible with ESLint, with per-entity counts").

**27-nov-2026**: respondí las dos objeciones. El digest es sobre el multiconjunto de textos normalizados del bucket: si el arreglado y el nuevo tienen texto idéntico, no se mueve y no reporta nada, igual que hoy; solo reporta cuando el contenido suprimido cambió. Al ser textos y no posiciones, los corrimientos y las ediciones en otra parte del archivo no lo mueven. El estado extra es un hash por bucket; matching, conteo y gate no cambian. Ofrecí escribir el RFC.

Pendiente: opinión del equipo sobre el RFC.

---

## 11 · realm/SwiftLint #6871 — la respuesta más fuerte de toda la sesión

**Link**: https://github.com/realm/SwiftLint/issues/6871
**Estado**: Open. **Confirmado por un colaborador, con PR de fix ya abierta.**

Qué planteé: el baseline de SwiftLint matchea primero por identidad exacta (rule, file, line, character, reason, texto de línea), y lo que queda se agrupa por rule + (texto de línea + reason), sin ubicación. Reproducido reimplementando el algoritmo desde la fuente: dos violaciones idénticas de `todo` en líneas distintas, arreglé una, aparece una nueva con texto y reason idénticos en otra línea — el conteo por bucket coincide y la nueva violación desaparece. Afecta reglas con reason genérico y líneas cortas repetidas (todo, mark, orphaned_doc_comment).

Qué pasó — historia real, la más fuerte de los casos:
— **LizunovSergey** reprodujo el bug de forma independiente con un test de regresión propio: "keeping one duplicate violation and replacing the other with a same-text/same-reason violation leaves the filter result empty."

— Identificó el trade-off de diseño correctamente: simplemente agregar ubicación al fallback key atrapa el reemplazo, pero rompe el comportamiento intencional que ignora violaciones uniformemente desplazadas (shifted). Una entrada de baseline consciente del contexto distinguiría más casos, pero necesita una decisión de formato/compatibilidad.

— Abrió **PR #6872** ("Fix baseline duplicate replacements") con el fix, y está pidiendo confirmación de un mantenedor sobre la precedencia correcta antes de avanzar con la implementación.

— Le respondí en la PR el 17-ago-2026: validé el mecanismo de ancla —una violación duplicada sin cambios es la evidencia de que el grupo no se desplazó, que es justo la distinción que el fallback viejo no podía hacer— y declaré el residuo real: si todas las duplicadas de un grupo se reemplazan en la misma corrida, no sobrevive ancla, el grupo cae al camino tolerante al desplazamiento y el swap sigue invisible. Es más angosto que lo reportado en el issue y está acotado por lo genérico que sean reason y texto de línea.

— **16-sep-2026**: LizunovSergey coincidió con el residuo (el grupo que se da vuelta entero no deja ancla y necesita una clave más fuerte que reason + texto de línea, un cambio distinto de este PR). Le respondí confirmando que la línea que trazó es la correcta y que ese residuo va a su propio issue, no montado en este PR. La PR #6872 sigue abierta esperando aprobación del mantenedor.

**6-oct-2026**: Akhrameev señaló en la PR #6872 un falso positivo de la heurística de anclas: si un corrimiento mueve solo algunos de los duplicados, el que queda en su línea pasa a ancla y el otro se reporta como nuevo aunque no se agregó nada (en main ese caso queda en silencio). Agregó que un corrimiento uniforme produce la misma entrada que el test de reemplazo con igual conteo, así que con regla, texto de línea y razón como clave los dos casos no se distinguen. Adjuntó repro con los helpers de la PR.

**2-nov-2026**: LizunovSergey cerró su PR #6872. Explicó que el caso del issue ({10, 20} pasa a {20, 30}) es la misma entrada del filtro que un corrimiento uniforme de 10 líneas: con regla, razón y texto de línea como clave no se distinguen, así que cualquier fix que reporte este caso también reporta un corrimiento. Es el límite que documenta #5475. Cerrarlo bien requiere más contexto en la entrada de baseline (por ejemplo un hash de líneas vecinas) y un fallback para baselines existentes, decisión de formato que deja a los mantenedores.

**3-nov-2026**: respondí que esa es la formulación exacta del límite: la clave no puede separar reemplazo de corrimiento, y la única salida es poner identidad en la entrada misma; el hash de líneas vecinas es eso. Dejo la decisión de formato a los mantenedores.

Pendiente: decisión de los mantenedores sobre el formato de baseline.

---

## 12 · golangci/golangci-lint #6714 — CERRADO (declined)

**Link**: https://github.com/golangci/golangci-lint/issues/6714
**Estado**: **Closed** (declined).

Qué planteé: una regla de exclusión por path (`linters.exclusions.rules`) permite cualquier finding de ese linter bajo ese path, no uno específico. `warn-unused` solo chequea si la regla matcheó algo, no si es lo mismo que matcheaba antes. Reproducido con golangci-lint 2.12.2: arreglé una violación real de `errcheck`, introduje otra distinta bajo el mismo path excluido, `warn-unused` se mantiene silencioso porque la regla "sigue en uso" — aunque cubre algo distinto de lo que la justificó originalmente.

Qué pasó — con historia real:
— **ldez** (mantenedor) marcó como `declined` y cerró, argumentando que "técnicamente el linter se usa igual aunque lo suprimas", señalando el modo verbose (`Skipped 1 issues by rules...`) como evidencia de que "todo está correcto".

— Respondí señalando que el conteo verbose es idéntico en ambos estados (antes y después del swap) — 1 issue skipped en los dos casos — por lo que no distingue "misma violación" de "violación distinta, misma regla", que es justo lo que `warn-unused` debería atrapar y no atrapa. Cerré con tono llano, sin pedir reapertura ("Not asking to reopen if that's not useful to you, just wanted to make sure the actual claim landed").

— Sin respuesta posterior. Cerrado, sin reapertura.

---

## 13 · stylelint/stylelint #9438

**Link**: https://github.com/stylelint/stylelint/issues/9438
**Estado**: Open, retitulado y etiquetado por el mantenedor. Con historia.

Qué planteé: `stylelint-suppressions.json` (Bulk Suppressions, modelado explícitamente sobre el RFC de ESLint, PR #8564) tiene el mismo defecto que #21226: count por `(file, rule)`, no por violación. Verificado con stylelint 17.14.1 empíricamente en un entorno de test local. A diferencia de ESLint, stylelint ni siquiera tiene un equivalente a `--prune-suppressions` — no hay ningún camino de auditoría.

Qué pasó — verificado en vivo el 18-ago-2026: **jeddy3** (mantenedor) retituló el issue, de *"Bulk suppressions bucket by (file, rule) count, not identity: a same-count swap is invisible"* a *"Add support for auditing to bulk suppressions"*, le puso `status: needs discussion` y `triage needs further discussion`, y respondió: *"Thanks for the report. Let's wait to see what ESLint does."* El retítulo es la aceptación: pasó de reporte de bug a pedido de función. Queda enganchado a eslint #21226, que es el issue origen.

---

## 14 · oxc-project/oxc — comentario en Discussion #22198 (no es issue propio)

**Link**: https://github.com/oxc-project/oxc/discussions/22198
**Estado**: 2 comentarios publicados en la discussion #22198, sin respuesta. El hilo sigue vivo.

Qué planteé: revisando el código fuente mergeado (`crates/oxc_linter/src/suppression/mod.rs`, PR #19328), `DiagnosticCounts` es el mismo bucket de count plano que ESLint y stylelint — mismo blindspot. La diferencia: **todavía no está liberado en npm** (1.78.0 no tiene `--suppress-all`), así que sigue siendo cambiable antes del release. Recomendé construir el audit de prune-time desde el diseño inicial, citando eslint#21226 y stylelint#9438 como precedente ya verificado.

Qué pasó: sin respuesta de los mantenedores de oxc todavía. Es distinto de los demás casos porque llegó antes del release — ventana de oportunidad real si lo leen a tiempo.

**28-oct-2026**: el hilo sigue vivo con 21 participantes. El mantenedor camchenry publicó una hoja de decisiones con diseño por conteo. Mis 2 comentarios (citando Closure Trivialization §10) siguen sin respuesta y el punto no fue adoptado. Sin historia aplica a mis comentarios, no al hilo.

---

## 15 · microsoft/agent-governance-toolkit — MSRC caso 136137 (VULN-211868)

**Link**: https://github.com/microsoft/agent-governance-toolkit
**Estado**: **Cerrado por MSRC el 24-ago-2026 como Low severity, sin CVE. El comportamiento fue reconocido y el fix quedó planificado para una release futura.** Reserva de disclosure cumplida; detalle publicado el 6-sep-2026.

Qué planteé: `PolicyRule._eval_expression`, en `agentmesh.governance.policy` — el módulo detrás del quick-start `govern()` del README — parsea las condiciones de las reglas contra seis formas fijas por regex: `==`, `!=`, `in [...]`, comparación numérica, atributo booleano suelto, y partido plano por `and`/`or`. Una condición sintácticamente natural pero fuera de esa gramática (`not`, paréntesis, `contains`, wildcards) cae a un `return False` final: sin excepción, sin log, sin marca de auditoría. `PolicyRule.evaluate()` solo falla cerrado cuando hay una excepción real de Python; una condición no soportada no la produce, así que evalúa como "no matchea". Para una regla `deny`, "no matchea" significa que la regla no dispara nunca, y `PolicyEngine.evaluate()` cae al `default_action` de la política — que el propio ejemplo del README pone en `allow`.

— Reproducción, con el engine sin modificar (commit `7d0cef5` del 12-ago-2026): una política con `default_action: allow` y una única regla `deny` con la condición `"action.type in ['drop', 'delete', 'truncate'] and not action.approved"`. Un `drop` sin aprobación sobre la tabla `users` devuelve `decision.allowed = True`, con razón `"No matching rules, using default"`. La operación destructiva no aprobada pasa, sin ninguna señal de que algo esté mal. El `not` de esa condición es la sintaxis no soportada. `validate_policy_schema()` tampoco lo agarra: verifica que `condition` no esté vacío pero nunca parsea la expresión, así que la política pasa la validación limpia y solo falla — en silencio — en tiempo de evaluación.

— Por qué lo reporté como seguridad y no como bug: el ADR-0013 del propio repo declara que el motor "fails closed on all evaluation errors", que no existen flags para comportamiento fail-open, y lo justifica porque los errores fail-open "are silent and may go undetected". Exactamente el caso que el ADR declara imposible ocurre por control de flujo completamente normal, sin que ninguna excepción se levante jamás. Sugerí severidad High según la tabla del SECURITY.md del propio proyecto (policy bypass bajo condiciones específicas), y como dirección de fix, que `_eval_expression` levante excepción ante una condición que no matchea ninguna forma conocida — con eso el fail-closed existente la atraparía — e idealmente validar la gramática en tiempo de carga. Alcance declarado en el reporte: `agent_os.policies`, el otro modelo de condiciones del mismo repo, no está afectado — es un switch cerrado sobre un enum, sin caso de sintaxis no soportada.

Qué pasó: lo reporté el 14-ago-2026 por el MSRC Researcher Portal (`secure@microsoft.com` rebota los reportes con un redirect automático al portal; dejé asentada esa fricción en el propio reporte). MSRC abrió el caso 136137 el mismo día y pidió confidencialidad durante la investigación. El 24-ago-2026 cerró la revisión: **reconocen el comportamiento descripto** ("we acknowledge the behavior described in your report"), lo evalúan **Low severity** — dicen que no representa un salto de frontera de seguridad —, no emiten CVE, no lo trackean más, y el feedback pasó al equipo de producto con el fix "planned to be addressed in a future release". La ficha del mismo caso, sin embargo, clasifica el impacto como **Security Feature Bypass**.

— Lo que queda expuesto hoy, a la fecha de esta publicación y hasta esa release futura: cualquier despliegue que use `agentmesh.governance.policy` con reglas `deny` escritas fuera de las seis formas soportadas tiene esas reglas inertes sin saberlo — pasan la validación de esquema, no dispara ninguna excepción, y con el `default_action: allow` del ejemplo oficial las operaciones que la regla debía bloquear se permiten todas. El autor de la política no tiene forma de enterarse desde la herramienta: ni al cargar, ni al evaluar, ni en el registro de auditoría.

— La lectura: es el patrón de toda esta línea de trabajo, un nivel más arriba. Un motor de gobernanza cuyo documento de arquitectura promete que los errores de evaluación nunca fallan abiertos, falla abierto en silencio; el vendor lo reconoce, lo va a arreglar, y la corrección va a viajar sin CVE, sin advisory y sin tracking — un fail-open reconocido que se corrige en silencio. Publico el detalle con el caso ya cerrado y la reserva cumplida: si para el vendor no amerita servicing de seguridad, tampoco amerita reserva.

---

## 16 · PyCQA/bandit #1467

**Link**: https://github.com/PyCQA/bandit/issues/1467
**Estado**: Open. **Reproducido por un tercero, que además escribió el fix. El 20-dic otro tercero probó ese fix y el 22-dic un tercero más publicó un segundo fix; respondí el 22-dic.**

Qué planteé: baseline por `Issue.__eq__` sin `lineno`, matching por pertenencia y no por multiplicidad, absorbe N hallazgos sin límite.

Qué pasó: **MGpromax** lo reprodujo sobre `main` el 25-ago-2026 con los pasos exactos del reporte: un baseline B105 de una sola entrada, ya viejo, absorbió dos violaciones B105 nuevas — salida `"No issues identified."` y código 0, mientras el pie de métricas seguía contando `Medium: 2`. La contradicción entre el veredicto y el propio contador de la herramienta quedó a la vista.

Escribió además un fix y lo dejó en una rama pública, porque **el repositorio no permite abrir pull requests a no colaboradores** (`CreatePullRequest` rechazado). Su enfoque deja `Issue.__eq__` intacto —los baselines siguen tolerando desplazamientos de línea— y corrige solo la comparación, para que sea sensible a multiplicidad.

**20-dic-2026**: **AndreGpx** probó el fix de MGpromax (commit `f396dcd`) en macOS arm64 con Python 3.14.7, con un caso de dos archivos donde el total se mantiene en tres: el código compartido por 1.9.4 y `main` no reporta nada y sale con 0; el fix reporta un hallazgo en `b.py` y sale con 1. Señaló que el fix cuenta la ocurrencia de más pero no puede decir cuál de las aserciones idénticas es la nueva, y propuso sumar ese caso a los tests de CLI. Declaró que el comentario lo preparó un sistema de automatización de IA que él diseñó y supervisa.

**22-dic-2026**: **sivashankarav** publicó un segundo fix en su fork (rama `fix-baseline-count-matching`), con el mismo enfoque: una entrada de baseline suprime exactamente un resultado idéntico y la igualdad no cambia. Tampoco puede abrir la PR.

**22-dic-2026**: respondí que la comparación sensible a multiplicidad cubre el caso que reporté, y que no poder decir cuál ocurrencia es la nueva es el límite esperado del enfoque: con `lineno` fuera de `Issue.__eq__` los hallazgos idénticos en un archivo son intercambiables, así que lo que se puede certificar es el conteo y no la ocurrencia. Apoyé sumar el caso de dos archivos a los tests de CLI y declaré que no corrí ninguna de las dos ramas.

Sin respuesta de mantenedores todavía. Sin pregunta pendiente de mi lado.

---

## 17 · bridgecrewio/checkov #7647

**Link**: https://github.com/bridgecrewio/checkov/issues/7647
**Estado**: Open. Recién posteado, sin respuesta todavía.

Qué planteé: baseline matchea por resource+check_id ignorando el archivo, colapso cross-file.

Qué pasó: nada aún.

---

## 18 · Bachmann1234/diff_cover #619

**Link**: https://github.com/Bachmann1234/diff_cover/issues/619
**Estado**: Closed (completed) el 16-ago por el mantenedor. **Sin evidencia de fix: estado real incierto.**

Qué planteé: `total_percent_covered()` agrega todo el diff, bug real diluido por líneas triviales.

Qué pasó: cerrado por **Bachmann1234** sin comentario ni PR/commit vinculado — no queda claro si lo consideró resuelto o simplemente lo cerró. Sin reapertura.

**28-oct-2026**: reverificado. El cierre como completed no tiene comentario, PR ni commit vinculado. No hay evidencia de que el defecto se haya corregido, así que se registra como incierto y no como resultado a favor.

---

## 19 · pa11y/pa11y-ci #352

**Link**: https://github.com/pa11y/pa11y-ci/issues/352
**Estado**: Open. Recién posteado, sin respuesta todavía.

Qué planteé: threshold por página entera, todas las reglas mezcladas.

Qué pasó: nada aún.

---

## 20 · GoogleChrome/lighthouse-ci #1145

**Link**: https://github.com/GoogleChrome/lighthouse-ci/issues/1145
**Estado**: **Closed (completed)** el 29-oct por connorjclark: funciona según lo documentado.

Qué planteé: `maxLength` cuenta items del audit sin comparar selector.

Qué pasó:

**29-oct-2026**: connorjclark respondió que es el comportamiento esperado y documentado: `maxLength` es una aserción numérica sin estado sobre `details.items.length`, y `lhci assert` evalúa solo las corridas actuales, sin baseline ni snapshot de items o selectores previos. El texto dice "Closing as not planned", pero GitHub registra el cierre como completed.

**27-nov-2026**: respondí aceptando el cierre y dejé registrado que, como maxLength solo cuenta items, un arreglo y una regresión del mismo tamaño se cancelan y la aserción sigue verde; si alguna vez se quiere identidad por item, la clave natural es el selector o la URL comparados contra el LHR de la corrida anterior.

Sin pendientes.

---

## 21 · justjake/eslint-seatbelt #30

**Link**: https://github.com/justjake/eslint-seatbelt/issues/30
**Estado**: Open. Recién posteado, sin respuesta todavía.

Qué planteé: solo código (declarado explícitamente en el issue) — hereda el patrón de ESLint bulk suppressions a grano más fino.

Qué pasó: nada aún.

---

## 22 · codecov/umbrella #1989

**Link**: https://github.com/codecov/umbrella/issues/1989
**Estado**: Open. Recién posteado, sin respuesta todavía.

Qué planteé: solo código (SaaS, declarado explícitamente) — mismo patrón que diff_cover, target "auto" lo hace explotable sin configuración especial.

Qué pasó: nada aún.

---

## 23 · gitleaks/gitleaks #2239

**Link**: https://github.com/gitleaks/gitleaks/issues/2239
**Estado**: Open, label `bug`. Reproducido de forma independiente por un tercero contra master. **Un tercero trabaja en el fix desde el 28-sep.**

Qué planteé: en vivo — el fingerprint de `.gitleaksignore` es `file:rule:line` y no incorpora el contenido del secreto, así que la línea queda suprimida sin importar qué secreto tenga.

Qué pasó: **CAOShurong** lo reprodujo de punta a punta el 25-ago-2026 contra el master vigente (`b58d3f1`), compilando el binario localmente y en modo sin git. Confirmó los tres pasos: detección inicial con fingerprint `config.py:generic-api-key:1`; supresión correcta al agregarlo a `.gitleaksignore`; y —el punto del reporte— reemplazo del secreto por otro completamente distinto en la misma línea, con el resultado `no leaks found` y código de salida 0. Un secreto real y no relacionado queda permanentemente invisible sobre una línea ya ignorada.

Sin respuesta de mantenedores todavía. Sin pregunta pendiente de mi lado.

**28-sep-2026**: breken-ai informó que trabaja los dos casos. La comparación de baseline redactada ya tiene camino red/green con un token V2 previo a la redacción. En archivos de ignore, los tokens V2 distinguen un secreto reemplazado, pero una entrada existente `file:rule:line` no tiene identidad del secreto viejo y sigue suprimiendo cualquier secreto en esa posición. Retiene la PR hasta acordar la semántica de migración y preguntó a los mantenedores si prefieren un modo V2 que rechace o avise sobre entradas legacy solo por posición.

Pendiente: decisión de los mantenedores sobre la migración.

---

## — · orsinium-labs/mypy-baseline — bloqueado, sin issue

**Estado**: **Bloqueado, sin issue.** El repo tiene "Issue creation is restricted in this repository" y no tiene Discussions habilitadas — sin canal público para reportarlo.

Qué planteé: vulnerable confirmado con repro en vivo — `preserve_position=False` por default permite swap de mismo mensaje en otra línea del mismo archivo, invisible.

Qué pasó: queda documentado acá sin issue.

---

## 24 · jendrikseipp/vulture #430

**Link**: https://github.com/jendrikseipp/vulture/issues/430
**Estado**: Open. Recién posteado, sin respuesta todavía.

Qué planteé: whitelist matchea por nombre de símbolo puro, sin archivo/línea.

Qué pasó: nada aún.

---

## 25 · webpro-nl/knip #1949

**Link**: https://github.com/webpro-nl/knip/issues/1949
**Estado**: **Closed. Aceptado por el mantenedor y absorbido en un issue existente.**

Qué planteé: `--max-issues` gatea por count agregado, así que arreglar un export muerto e introducir otro distinto en otro lado deja CI en verde.

Qué pasó: **webpro** (mantenedor) respondió el 31-ago-2026: *"Good point. This is what #1532 will fix properly."* Cerró este issue derivándolo a `#1532`, que ya estaba abierto y aborda el problema de raíz. Aceptación sin discusión y sin trabajo pendiente de mi lado.

---

## 26 · osprey-oss/deptry (ex fpgmaas/deptry) #1654

**Link**: https://github.com/fpgmaas/deptry/issues/1654
**Estado**: **Closed (not planned)**.

Qué planteé: `--per-rule-ignores` matchea por nombre de módulo puro (DEP001/003/004).

Qué pasó — con historia real:

— **mkniewallner** cerró con: *"Yeah this is AI slop, closing."*

— Respondí con tono neutro, señalando que el repro y el gap siguen ahí independientemente del registro usado para plantearlo.

— Sin respuesta posterior. Cerrado, sin reapertura.

---

## 27 · kucherenko/jscpd #938

**Link**: https://github.com/kucherenko/jscpd/issues/938
**Estado**: **Closed — implementado y publicado en la release v5.1.0 el 30-ago-2026.**

**Resultado**: kucherenko cerró el issue anunciando que quedó resuelto en [v5.1.0](https://github.com/kucherenko/jscpd/releases/tag/v5.1.0) mediante el baseline de clones: los fingerprints son hashes de contenido de cada par de clones, así que el gate pasó a ser sensible a identidad en vez de porcentaje agregado. Sobre el repro original, el swap de instancias ya no es silencioso — con `--baseline .jscpd-baseline.json --fail-on-new-clones`, arreglar el par fileA/fileB e introducir otro par distinto hace fallar la corrida porque el fingerprint nuevo no está en el baseline, sin importar que el porcentaje total siga bajo el `--threshold`. Y `--update-baseline` imprime los fingerprints agregados y quitados.

Los dos puntos que había levantado quedaron cubiertos: identidad en lugar de agregado, y regeneración no silenciosa.

Qué planteé: `ThresholdReporter` solo mira % agregado.

Qué pasó: **kucherenko** (mantenedor) aceptó el planteo — publicó un diseño completo de modo baseline opt-in (`.jscpd-baseline.json`, fingerprint por hash de contenido del fragmento duplicado más rutas, no por número de línea; los clones ausentes del baseline hacen fallar la corrida aunque el total quede bajo `--threshold`; los removidos no molestan; y un flag regenera el baseline). A implementar en el motor Rust v5.

Le respondí el 17-ago-2026 confirmando que las dos decisiones que importan son correctas, y levanté dos puntos. **Multiplicidad del fingerprint**: dos instancias distintas del mismo par de archivos con contenido duplicado idéntico producen el mismo fingerprint, así que quitar una e introducir otra igual en el mismo par deja el conjunto sin cambios — el mismo defecto de este issue un nivel más abajo, un conjunto que registra presencia pero no multiplicidad; se cierra con un count por fingerprint o un índice de ocurrencia. **Regeneración no silenciosa**: el flag de regeneración es el mecanismo de absorción, y es ahí donde este tipo de gate degrada; imprimir qué se agregó y qué se quitó, con números, hace visible el crecimiento sin que la herramienta tenga que recordar nada entre corridas.

Pendiente: respuesta del owner a esos dos puntos, e implementación.

---

## 28 · quandarypeak/simian #23

**Link**: https://github.com/quandarypeak/simian/issues/23
**Estado**: **Closed (completed)** el 14-dic por Raystudioqp. **Fix del flag de CLI (commit c4c126d); persistencia de fingerprints entre corridas rechazada por diseño.**

Qué planteé: `Checker.check()` gatea por count/% agregado sin ubicación.

Qué pasó: nada aún.

**2-nov-2026**: Raystudioqp (colaborador) se autoasignó el issue, lo reprodujo y arregló `-failOnDuplication=N%` en el parser del CLI (commit 9863e54, PR #28 vinculada para cerrar el issue). Rechazó persistir fingerprints entre corridas: considera que el historial es un asunto aparte, para un script o un paso de CI. Mostró que los formatters XML/YAML ya emiten un fingerprint por set con archivo y rango de líneas, y propuso comparar esos fingerprints entre corridas.

**3-nov-2026**: respondí aceptando el diseño y dejé registrado que la identidad ya existe del lado de Simian (fingerprint por set) pero el gate de failOnDuplication sigue decidiendo por agregado.

**14-dic-2026**: Raystudioqp cerró el issue como completed con el commit c4c126d, que lleva el fix de `-failOnDuplication=N%` al CLI. La persistencia de fingerprints entre corridas queda fuera por diseño.

Sin pendientes.

---

## 29 · IBM/audit-ci #356

**Link**: https://github.com/IBM/audit-ci/issues/356
**Estado**: **Closed (completed)** el 4-dic por quinnturner: funciona según lo documentado.

Qué planteé: allowlist por GHSA-ID bare, sin scoping de paquete/versión por default.

Qué pasó:

**4-dic-2026**: quinnturner (colaborador) agradeció el reporte y cerró el issue como completed sin cambio de código. Un GHSA-ID sin ruta allowlistea el advisory en todos los paths a propósito; para una ocurrencia revisada, el README recomienda una entrada con ruta (`GHSA-…|dependency>path`), que audit-ci imprime al fallar para copiarla al allowlist.

**4-dic-2026**: respondí aceptando el cierre y dejé registrado que el riesgo está en el default: la entrada sin ruta es la más corta de escribir y desde ahí una ocurrencia nueva en otro path pasa sin que nadie lo elija; un aviso cuando un ID sin ruta matchea más de un path cerraría la mayor parte del hueco.

Sin pendientes.

---

## 30 · pypa/pip-audit #1113

**Link**: https://github.com/pypa/pip-audit/issues/1113
**Estado**: **Closed (not planned)**.

Qué planteé: `--ignore-vuln` global sin scoping de paquete/versión.

Qué pasó: cerrado por **William Woodruff** sin ningún comentario. Sin reapertura.

---

## 31 · pyupio/safety #907

**Link**: https://github.com/pyupio/safety/issues/907
**Estado**: Open. Sin respuesta humana — 1 comentario, bot de bienvenida de github-actions (15-ago-2026).

Qué planteé: `ignore-vulnerabilities` por ID puro, sin binding a paquete/versión, sin expiry por default.

Qué pasó: nada aún.

---

## 32 · apache/maven-pmd-plugin #724

**Link**: https://github.com/apache/maven-pmd-plugin/issues/724
**Estado**: **Closed (not planned)** el 11-oct por elharo: los dos gaps funcionan según lo diseñado y documentado.

Qué planteé: `excludeFromFailureFile` excluye por par-de-archivos completo, `maxAllowedViolations` es count puro.

Qué pasó: nada aún.

**11-oct-2026**: elharo cerró como not planned. Considera que el gap 1 (`maxAllowedViolations`) y el gap 2 (`excludeFromFailureFile` por par de archivos) funcionan según lo previsto y documentado, y que el pedido es un cambio de comportamiento, no un bug.

**28-oct-2026**: respondí aceptando el cierre y dejé registrado que ambos gates identifican la duplicación tolerada por conteo o por par de archivos, nunca por el bloque, y que un hash del bloque duplicado sería la clave natural si alguna vez se quiere exclusión por identidad.

Sin pendientes.

---

## 33 · dependency-check/DependencyCheck #8751

**Link**: https://github.com/dependency-check/DependencyCheck/issues/8751
**Estado**: **Closed (not planned)**. Solo código (declarado explícitamente — build+NVD feed inviable).

Qué planteé: regla `<cve>` sin cpe/gav/purl/sha1 matchea cualquier dependencia con ese CVE. Nota: el repo original `jeremylong/DependencyCheck` está archivado desde sep-2025; filed en el fork activo `dependency-check/DependencyCheck`.

Qué pasó: cerrado por **chadlwilson** sin ningún comentario. Sin reapertura.

---

## Segunda línea — gobierno determinista de contexto

Los 33 casos anteriores salen de un mismo resultado formal: un criterio de separación que absorbe lo observado en lo tolerado hasta vaciarse. Los que siguen salen de otro lado — de RICK Runtime v9 (10.5281/zenodo.22591393), el runtime de gobierno de contexto que corro en producción. No son baselines que se vacían: son sistemas que arman el contexto de un modelo de lenguaje y pierden, en el camino, la capacidad de decir qué entró y qué se descartó.

Criterio de selección, declarado: entro donde el proyecto ya va en esa dirección. Un proyecto que eligió que decida el modelo no es un caso a asistir, es otra tesis. Cuando entro igual, lo declaro y digo por qué.

---

## 34 · huggingface/transformers #29279

**Link**: https://github.com/huggingface/transformers/issues/29279
**Estado**: **Closed (completed)** el 20-oct por ArthurZucker. **La PR #47386 del mantenedor se mergeó el 13-oct (d0deac8): el punto entró al código.**

Qué planteé: `apply_chat_template` renderiza el contenido de los mensajes tal cual, así que un `<|im_start|>system` dentro del contenido de usuario se convierte en un límite de rol real. Repro autocontenido —sin descargar modelo, sin red, sin torch— verificado en transformers 5.16.1: dos mensajes entran, cuatro límites de rol salen, y los forjados resuelven al mismo control id que los que emitió la plantilla, porque los matchea el matcher de added tokens al tokenizar. Verifiqué también que no existe `escape_content` ni sanitización alguna en esa ruta; lo único que hay es `add_special_tokens=False`, que evita un BOS duplicado y no toca los marcadores que llegan dentro del contenido.

De las tres opciones del post original descarté la documentación —convierte una propiedad estructural en una convención que cada autor de plantilla tiene que redescubrir— y la estandarización del formato de mensajes, cambio mayor al defecto. Queda el filtro, con un ajuste: opt-in deja el default inseguro, y el default es lo que viaja en miles de plantillas. La regla que lo cierra va en el ensamblado y no en la plantilla: **solo la plantilla puede emitir los marcadores que delimitan roles; el contenido que llega de afuera no puede.** No es detección de inyección — nada tiene que reconocerse como malicioso, y no hay falsos positivos sobre texto benigno.

Qué pasó — verificado en vivo el 16-sep-2026:

— **Rocketknight1** (Member, a cargo de los chat templates) respondió apuntando al fix abierto, **PR #47386** ("Add chat input sanitization"). La discusión evolucionó del borrado simple de tokens especiales hacia el eje de este caso: bbrowning, samuelstevens y ArthurZucker convergen en tokenizar el contenido no confiable aparte, para que no pueda producir los ids estructurales del modelo, y en desacoplar la estructura de la plantilla del contenido. ArthurZucker pidió cambios; hay una PR competidora, #48052, token-level. La regla que planteé (solo la plantilla emite los marcadores de rol) está representada en el hilo por varias manos; no volví a comentar para no meter ruido.

**13-oct-2026**: se mergeó la PR #47386 (commit d0deac8). Agrega `sanitize_control_tokens`, cubre todos los control tokens (no solo los special) y un guard que rechaza si el contenido produce el id de un control token. La PR cierra #47217, no #29279.

**20-oct-2026**: ArthurZucker cerró #29279 como completed. El último intercambio, el 21-oct, es entre pavelai y Rocketknight1, sin pedido hacia mí.

Sin pendientes.

---

## 35 · google-gemini/gemini-cli #28859

**Link**: https://github.com/google-gemini/gemini-cli/issues/28859
**Estado**: **Closed (completed)**, `priority/p1`. Tres reproducciones independientes de terceros. 14 reacciones +1.

Qué planteé: llegué al hilo cuando ya tenía repros de Gerry9000 y harrisonaedwards en 0.58.0 —uno con auth de API key, o sea que no es específico de Vertex— y una PR de sylvesterkaczmarek, la #28893, **cerrada por el bot de política porque el issue no tiene label `help wanted`, no por mérito técnico**. Así que no agregué otro repro.

Lo que aporté: que el fix estrecho y el borrado de nombres del nightly son los dos por-incidente, y que lo que sobrevive a la próxima rotación de alias es una comparación permanente entre pedido y servido, chequeada antes de contar el resultado — barata, porque el id servido ya está a mano: es con lo que los tres confirmaron el bug. Y que para el impacto que el propio issue declara —benchmarking y atribución de costo, las dos mediciones— **avisar no alcanza**: un warning en stderr dentro de una corrida por lotes se absorbe, el número se produce igual y se atribuye igual al modelo pedido. Si el motor servido no es el pedido, toda medición de conducta bajo esa llamada es inválida, y la conducta que corresponde es rechazar la llamada, no etiquetarla — con una salida que sea un acto deliberado y no un flag que se pone una vez y se olvida.

Qué pasó: el 8-sep, veintiuna horas después del comentario, SandyTao520 abrió la PR #29252, `fix(core): preserve explicit versioned Flash model IDs`, la mergeó a las 22:54:39Z y cerró el issue como completado dos segundos después. Tres archivos, +54/-6: cinco líneas en `packages/core/src/config/models.ts` y cuarenta y nueve de test. Entró la mitad estrecha, la que preserva los ids explícitos. Verificado contra el parche: no hay `throw`, ni `warn`, ni `console`, ni `exit`, ni reconocimiento del operador. Corrigieron el nombre. No pusieron la compuerta.

---

## 36 · googleapis/python-genai #2271

**Link**: https://github.com/googleapis/python-genai/issues/2271
**Estado**: Open, `priority: p2`, asignado. El mantenedor abrió un bug interno.

Qué planteé: es la otra mitad del caso 35, una capa más abajo. En Vertex AI, `client.models.get()` devuelve el alias con `version: "default"` y `GenerateContentResponse.model_version` devuelve el alias otra vez — no hay campo que exponga la versión resuelta. El reportante lo probó con siete prompts deterministas: `gemini-flash-latest` coincide 5/7 con `gemini-2.5-flash` y 4/7 con `gemini-3-flash-preview`, o sea que no es ninguno de los dos y no hay forma de saber cuál es.

Lo que aporté: el cruce que cambia la prioridad. El fix que se pide en gemini-cli #28859 —comparar pedido contra servido— es posible en la ruta de la API de Gemini porque el stats block trae el id servido, e imposible en la ruta de Vertex exactamente por este issue. Un p2 bloqueando un p1. Y sobre la forma: exponer `resolved_model` es necesario pero solo paga si algo lo compara contra una expectativa declarada. Las tres necesidades que enumera el reportante colapsan en una sola operación — comparar lo declarado contra lo servido y hacer algo cuando difieren. Sin expectativa declarada, un campo resuelto es un valor más en un log que nadie lee hasta el postmortem.

Qué pasó: nada aún.

---

## 37 · ollama/ollama #14259

**Link**: https://github.com/ollama/ollama/issues/14259
**Estado**: Open, label `documentation`. Dos PRs vinculadas (#14262, #17145).

Qué planteé: el hilo ya tenía la mejor evidencia ajena del lote. Linutesto mandó un prompt de 160.689 tokens con `num_ctx=32768`, el servidor leyó 16k y no dijo nada, y —el dato que vale— **con un marcador explícito de "esto fue removido, no adivines", el modelo confabuló igual 3 de 3 hechos enterrados**. El issue original ya señala que no hay campo en la respuesta de la API que indique el truncado, y que `truncate` viene en `true` por default.

Lo que aporté: ordenar las tres opciones por a quién va dirigido el aviso. Al modelo — medido, no funciona. Al log del servidor — es lo que propone el issue, mejor, pero un log tampoco es el llamador: en un deploy containerizado nadie lo lee y un cliente de API no puede ramificar sobre eso. Al campo de respuesta — el único sobre el que el llamador puede actuar. Y el fondo: **la ausencia se declara como dato al llamador, y nunca se le entrega al modelo para que la resuelva.** Si el truncado es fatal, warning o aceptable lo decide el llamador; un agente que pierde su system prompt y sus tools por el frente no es lo mismo que un chat que pierde el turno tres. Cuestioné el label `documentation` con esa razón: la medición de Linutesto muestra que no es un hueco de documentación.

Qué pasó — verificado en vivo el 16-sep-2026: **YauhenBichel** sumó mediciones propias en 0.34.0 (un prompt de ~120k tokens cortado a 32770 con respuesta 200 y sin señal; con gpt-oss:20b la respuesta vuelve vacía), alineadas con el punto de que el aviso tiene que ir al llamador y no solo al log del servidor. Abrió una propuesta hermana, #18399. Sin respuesta de mantenedores todavía.

---

## 38 · mem0ai/mem0 #5439

**Link**: https://github.com/mem0ai/mem0/issues/5439
**Estado**: Open, clasificado **P1** por riesgo de fuga entre usuarios. El triage confirmó el bug leyendo el código. PR #6882 abierta; dos intentos previos (#5441, #5496) cerrados.

Qué planteé: en el store de entidades el filtro de scope se aplica al *buscar* una entidad para fusionar, pero no se valida que los `linked_memory_ids` del registro pertenezcan al mismo scope. Con similitud ≥ 0.95 se fusiona, y una memoria de `user_id="B"` termina enlazada en una entidad de `user_id="A"`.

Lo que aporté, tres cosas. Primero, por qué la entidad es el punto de fuga: es el único objeto del store que legítimamente quiere ser transversal, y por eso es el único donde la partición se relaja en silencio. Segundo, el mecanismo: **dos decisiones distintas montadas sobre un solo número.** Un 0.95 decide "son la misma entidad" y, de arrastre, "una memoria de este scope puede entrar en aquel". Identidad y permiso no son la misma pregunta y un float no puede cargar la segunda; cuando la carga, el cruce queda inferido en vez de declarado.

Tercero, y es lo que nadie había dicho: **la compuerta no limpia lo que ya está cruzado.** Un registro cuyos `linked_memory_ids` ya abarcan dos scopes queda igual después de que la #6882 mergee, y por el propio texto del issue `_compute_entity_boosts` sigue contando esos ids en el peso. El fix mira hacia adelante y los registros contaminados quedan silenciosos — la misma forma del bug original, un paso después. Eso separa las opciones A y B, que no son alternativas: B impide que el cruce se cree, A impide que un cruce ya creado se lea.

Qué pasó:

**17-nov-2026**: fsy2020 aportó un repro nuevo: el cruce también ocurre dentro de un mismo usuario, entre un scope de usuario y uno de run. B (solo user_id) se mergea en la fila de entidad de A (user_id y run_id); al cerrar la sesión, `AsyncMemory.delete_all` borra en bloque las filas de entidad del scope y B queda sin su link a la entidad, mientras que `Memory` sincrónico lo conserva. Señaló que la compuerta de scope exacto de #6882 lo evitaría, propuso sumar un caso usuario contra run a sus tests y aclaró que #7715 no lo cubre. El defecto pasa de un problema de scoring a pérdida de links en un setup común.

Pendiente: merge de la PR #6882 (abierta, sin actividad desde el 12-oct).

---

## 39 · openai/codex #9505 — el caso donde el proyecto va para el otro lado

**Link**: https://github.com/openai/codex/issues/9505
**Estado**: Open, label `agent`. Con intercambio del mantenedor.

Qué planteé: la compactación desaloja el ítem más viejo sin mirar qué es, y se lleva instrucciones del usuario que gobiernan toda la tarea. **etraut-openai** (mantenedor) descartó la propuesta de heurísticas del reportante con una postura declarada, textual: *"We prefer not to use heuristics. They tend to be fragile and fail in ways that are unpredictable and difficult to debug. We'd prefer to leverage model intelligence for problems like this. This allows us to 'ride the wave' as model reasoning continues to improve."*

Por el criterio de esta línea, un proyecto que declara esa preferencia no es un caso a asistir. Entré igual, y lo declaro, por dos razones: el mantenedor había invitado explícitamente a proponer ideas, y el eje que rechazó no es el mío. *Qué se conserva* es la decisión que le dieron al modelo. *Qué se le dice al llamador que se descartó* es un registro, y nada de su postura argumenta en contra — no lo rechazaron porque nadie se lo propuso.

El argumento quedó puesto en sus propios términos: **"ride the wave" exige poder ver la ola.** Si el modelo decide qué descartar y nada registra qué descartó, cuando el modelo mejore no se puede separar una mejora de una regresión — cambió el que decide y no hay traza independiente de lo que eligió el anterior. Un registro de compactación no es una heurística y no decide nada. Cerré declarando por qué construyo al revés: la regla no es que el código determinista elija mejor que un modelo, es que ninguna decisión de gobierno puede depender de aquello que gobierna — con el costo declarado, selección léxica peor que una búsqueda por embeddings, y lo que se compra: poder saber si la falla fue del modelo o del gobierno, porque no son el mismo componente.

Qué pasó: nada aún.

---

## 40 · github/copilot-cli #3945

**Link**: https://github.com/github/copilot-cli/issues/3945
**Estado**: Open, label `Bug`.

Qué planteé: laeubi creó un repo nuevo y vacío, y Copilot le habló de "hechos guardados en la memoria" que pertenecían a otro repo de nombre parecido. El detalle que identifica el mecanismo está en su seguimiento y nadie lo había levantado: la memoria filtrada **contenía una ruta local de otra computadora**. Eso dice que la clave de scope es derivada, no declarada, y derivada de algo que no es una identidad — un nombre de repo no es único y una ruta no es portable. Cualquier clave calculada del entorno colisiona tarde o temprano en uno de esos dos ejes, y la colisión es silenciosa porque nada compara la clave contra una declaración.

Aporté además dos síntomas de segundo orden que salen de la misma causa y son arreglables por separado. **La superficie de remediación tiene otro scope que el almacenamiento**: le dijeron que lo borrara en Settings → Copilot → Memory y ahí no había nada para ese repo, porque no está guardado bajo ese repo — si el operador no puede enumerar qué hay en un scope, el scope no es real del lado del operador. Y **la respuesta "deprioritised"**: el agente afirmó una acción de gobierno que no puede ejecutar ni verificar. Que una memoria influya en una sesión futura es propiedad de la capa de recuperación, no de la conversación; un modelo diciendo que no lo hará es una afirmación sobre algo que está fuera de él. Sonó a resolución y cerró la pregunta, y no lo era.

Qué pasó: nada aún.

---

## 41 · anthropics/claude-code #16600

**Link**: https://github.com/anthropics/claude-code/issues/16600
**Estado**: Open. Hilo largo, once comentarios, vigente en v2.1.37 y con tres issues derivadas (#20880, #23565, #23569).

Qué planteé: la travesía de memoria sube desde el directorio actual hasta `/` y carga todos los `CLAUDE.md` que encuentra, así que en un worktree entra también el del repo padre. El hilo ya tenía consenso sobre la opción 1 —detectar `.git` como archivo y frenar ahí—, así que aporté dos cosas que sobreviven a cualquiera de las tres opciones.

**El warning es correcto, y por eso se ignora.** El mensaje dice que el proyecto importa archivos fuera del directorio de trabajo y que nunca hay que permitirlo en repos de terceros. En un worktree esa afirmación es verdadera, y el primer workaround que lista el issue es ignorarla. O sea que el caso normal de un flujo común entrena a descartar la única señal que existe para el caso anormal, y deja de ser señal justo para el repo de terceros para el que se escribió. Es un argumento a favor de frenar la travesía que no depende del presupuesto de contexto ni de la ergonomía: el límite no está aplicado, y la alerta que hace de sustituto se está gastando en el caso equivocado.

**Y la carga duplicada puede no arreglarse con un límite.** atournayre reporta los mismos 35 archivos cargados dos veces, por ruta absoluta y por ruta relativa. Si es un archivo alcanzable bajo dos formas de ruta, frenar la subida no lo deduplica: llega dos veces desde adentro del límite igual. Lo que sí lo deduplica es la admisión por ruta canónica resuelta, comparada antes de agregar el archivo. Vale confirmar cuál de los dos casos es, porque la #23565 está fileada sobre eso y quedaría tapada por ésta.

Sobre la forma general dejé una observación que no empujé, por ser un cambio mayor al que pide el issue: las tres opciones eligen un lugar mejor donde dejar de caminar, y todos los workarounds del hilo son trucos de layout, porque el scope se deriva de dónde está parado el proceso. La versión que no necesita workaround es un scope declarado — el proyecto dice qué archivos de memoria carga y el cargador no los descubre caminando.

Qué pasó: nada aún.

---
## 42 · continuedev/continue #11671

**Link**: https://github.com/continuedev/continue/issues/11671
**Estado**: Open. Abierto en mar-2026, nueve comentarios y ningún mantenedor participó nunca. El bot de stale casi lo cierra en jul-2026. Sin PR vinculada.

Qué planteé: el hilo coincide en el diagnóstico y se traba entre dejarlo o refactorizar a fondo. El prompt de sistema se arma concatenando pedazos de varios archivos, sin jerarquía, y con las herramientas desactivadas el modelo igual recibe las reglas de herramientas que no existen. Aporté el paso intermedio que nadie nombró: lo que vuelve el ensamblado no auditable no es que esté repartido, es que el resultado no se puede leer antes de mandarlo. Una función que devuelva el prompt final como lista ordenada de secciones, cada una con nombre, origen, conteo de caracteres y porcentaje del presupuesto, más una vista de la última corrida. Ningún sitio de ensamblado tiene que cambiar para que eso exista. Con esa vista, el hallazgo del autor se ve de un vistazo en cualquier configuración, una sección ausente queda declarada en vez de omitida, y el problema de tamaño pasa de argumento a umbral.

Qué pasó — verificado en vivo el 16-sep-2026: **shanevcantwell** (autor) me invitó a operacionalizarlo y **chernistry** lo endosó, pidiendo además metadata por sección (qué ruta de código la escribió). Respondí con la firma concreta de la función: prompt final como lista ordenada de secciones con nombre, origen, conteo de caracteres, share del presupuesto y `present` explícito. Ningún mantenedor de Continue participó todavía; entré porque el autor invitó y el eje es el mío, declarado.

---
## 43 · BerriAI/litellm #36917

**Link**: https://github.com/BerriAI/litellm/issues/36917
**Estado**: **Closed (completed)** el 5-nov por mateo-berri. **Fix en v1.98.0 (#34290): las entradas system dentro de messages[] llegan al modelo.**

Qué planteé: un mensaje con rol de sistema puesto dentro del arreglo de mensajes se descarta en la traducción y la llamada devuelve 200 igual. Lo caro es el 200: quien llama no puede separar una instrucción de sistema aplicada de una descartada, así que el defecto solo aparece cuando alguien compara salidas a mano. La forma no es de ese campo: cuando la capa de traducción matchea contra las claves que reconoce, lo que no reconoce cae a nada y la respuesta sigue pareciendo normal, así que ensanchar un extractor cierra la instancia y deja la clase abierta. Propuse un chequeo que no depende del campo: antes de despachar, comparar los elementos presentes en la request entrante contra los que el traductor emitió, y reportar la diferencia. Lo no mapeado es un error o un descarte declarado, y eso no obliga a decidir el mapeo de cada campo.

Qué pasó: publicado el 8-sep-2026. Esperando.

**28-oct-2026**: AAbiAbi aportó un repro real en el provider github_copilot: la integración de Claude Code en VS Code manda las líneas seleccionadas como entrada system dentro de messages[], la request da 200 y el modelo responde que no ve el código.

**5-nov-2026**: mateo-berri cerró el issue: el fix está en v1.98.0 (#34290), las entradas system en messages[] llegan al modelo y Claude Code invoca skills. El caso de Copilot quedó en #48568.

Sin pendientes.

---
## 44 · astral-sh/ruff #1149

**Link**: https://github.com/astral-sh/ruff/issues/1149
**Estado**: Open. Primera línea. **Comenté el 14-oct-2026.** 40+ comentarios, labels `core` y `suppression`.

Qué planteé: el hilo discute cómo implementar el baseline para adoptar Ruff de forma incremental. Hay dos diseños sobre la mesa. El modelo elm-review/ESLint cuenta problemas por archivo y por regla; el swap del mismo conteo ya está señalado en el hilo (xmo-odoo, Avasam), así que no lo repetí. El modelo golangci-lint `new-from-rev` filtra por git diff, y MichaReiser (Member) se inclina por ahí. Mi punto, que no estaba dicho: la elección no es por comodidad, es qué certifica el gate. El conteo certifica "el número no subió". El git-diff certifica "nada nuevo en las líneas que tocaste", por eso tocar una línea la reporta como nueva y no ve una violación suprimida reescrita en una línea que nadie editó. Ninguno certifica "estos problemas puntuales son los que quedan grandfathered"; para eso el baseline tiene que ir atado al contenido de cada violación, no a su conteo ni a su línea. Cité Closure Trivialization (10.5281/zenodo.21908527).

Qué pasó: posteado, esperando respuesta. Primer caso nuevo de primera línea desde el censo del 9-sep.

---
## Circulación Engine Provenance — 16-sep-2026

El paper Engine Provenance (10.5281/zenodo.22722524) llevó el caso de sustitución silenciosa de modelo a más runtimes. Son intervenciones sobre hilos de terceros más un issue propio, no casos nuevos del índice de 43; se registran acá para no perder la traza. Verificado en vivo el 16-sep.

— **anthropics/claude-code #81562** — **Closed (not planned) el 18-nov por inactividad.** Sustitución silenciosa (pidieron Fable 5, contestó Sonnet 5). Aporté: certificar lo que respondió y no lo seleccionado, familia vs identificador, motor innombrable = violación. bcherny (mantenedor) etiquetó `area:agents`. Sin respuesta directa.

— **maximhq/bifrost #6742** — Open. Sustitución silenciosa de DeepSeek en el endpoint Anthropic. Aporté los dos ejes que no hay que colapsar: identidad (served vs requested, familia vs identificador) y completitud de declaración (usage colapsado, campo ausente distinguible de cero). Sin respuesta aún.

— **can1357/oh-my-pi #10294** — **Closed (not planned) el 25-nov por stale.** Atribución de modelo por turno en la TUI. roboomp (colaborador) aceptó mis dos puntos (familia vs identificador; render "unknown" en replay, no el modelo actual) y los sumó a las decisiones abiertas; declinó depender del DOI, con la razón de trabajar contra los hechos de identidad del propio repo.

— **aaif-goose/goose #11041** — En Verification. La disclosure ignora requested cuando falta resolved. jbg (mantenedor) aceptó y TheSeydiCharyyev abrió la **PR #12914** que lo implementa de punta a punta (server, adapter, Desktop). Mi punto quedó como requisito del mantenedor y en el código: el fallback al modelo pedido se muestra como `gpt-4o (requested)`, y un test verifica que un modelo resuelto se rinde sin esa etiqueta y uno no reportado con ella. La invariante —lo no confirmado distinguible de lo confirmado— quedó candada con test. La PR cierra el issue al mergear. Verificado el 17-oct-2026.

— **musistudio/claude-code-router #1787** — Closed. Cost en $0 por registrar el alias, no el modelo ruteado. Mergearon el fix de costo (PR #1790); mi punto de fondo (persistir el modelo servido como columna propia) no lo recogieron, pero el hilo quedó cerrado.

— **simonw/llm #1681** — Open (issue propio). El plugin OpenAI por default no puebla `resolved_model` desde el campo `.model` de la respuesta. adity982 abrió la PR #1682 que lo cierra.

---

## Limpias / no aplican / no fileadas por baja confianza

Verificadas y descartadas en el rastrillaje, sin issue abierto:

**Primer rastrillaje** (24 herramientas en SAST, IaC, coverage gates, test flake quarantine, policy engines, accesibilidad): CodeQL, Snyk, Trivy, Grype, tfsec, KICS, terrascan, nyc, coverage.py, pytest, Jest, Buildkite, CircleCI, axe-core, eslint-plugin-jsx-a11y — limpias o no aplican. OPA/Rego y Cedar limpios por documentación honesta, Kyverno con bugs ya parcheados, Gatekeeper con fail-open documentado por el propio proyecto.

**Segundo rastrillaje** (secret scanning, type-checker baselines, dead-code baselines, duplicate-code detectors, dependency-vuln suppression, quality gates de código nuevo): detect-secrets, git-secrets, trufflehog, pyright, Pyre, typescript-strict-plugin, ts-prune, PMD CPD (núcleo), Code Climate (discontinuado, absorbido por Qlty) — limpias o no aplican. Vulnerables solo-documentación, no fileadas por baja confianza: SonarQube (coverage/duplicación de "new code", no los issues discretos — esos sí trackean identidad), Codacy (Diff Coverage), Qlty (Diff Coverage) — los tres SaaS o motor de gate cerrado.

Metodología del rastrillaje: búsquedas en paralelo por categoría, código fuente real leído en cada caso, repro en vivo priorizado sobre code-only. 9 de 10 candidatos con repro en vivo se llegaron a filear — el décimo, mypy-baseline, documentado arriba sin issue por falta de canal público.

---

## Índice — estado e historia, caso por caso

Caso 1 — ArchUnit #1700 — Open — **el mantenedor (schulzjo-tng) se asignó el issue y preguntó el 14-dic; respondí el mismo día con el problema y una línea de reporte por regla congelada**

Caso 2 — dependency-cruiser #1078 — **Closed (completed)** — **v18.3.0 (delta + shrink-only) y v18.4.0 (stale en reporters, exit no-cero); cerrado por el owner el 22-sep; clave confirmada sin severidad**

Caso 3 — import-linter #375 — **Closed (completed)** — PR #376 mergeada el 24-ago; la feature entra al proyecto

Caso 4 — openrewrite/rewrite #8498 — Open — sin historia

Caso 5 — Hypothesis #4854 — **Closed** — cerrado por política AI, respondí, sin reapertura

Caso 6 — spec-kit #4106 — **Closed (not planned)** — **preset mergeado al catálogo de la comunidad (PR #4201) el 16-sep, #4192 cerrado; dejé las dos advertencias (coverage, unidad) en la PR de core #4160; #4106 y #4160 marcados stale el 17-nov y cerrados por el bot el 20-dic, la PR sin merge; el mantenedor había diferido el core hasta tener corridas de agente antes y después**

Caso 7 — eslint #21223 — **Closed (not planned)** — **gap confirmado por el equipo el 26-oct; el TSC rechazó la propuesta el 29-oct**; PR #21288 de lyh7c00 cerrada sin merge el 1-sep

Caso 8 — phpstan #15078 — **Closed (completed)** — respuesta hostil, respondí, mantenedor volvió con respuesta técnica sustantiva y cerró

Caso 9 — rubocop #15570 — **Closed (completed)** — **PR #15705 de un tercero mergeada el 11-nov (3c84b02): los globs se expanden antes del audit; el fix entró al código**

Caso 10 — eslint #21226 — Open — **descripción reescrita el 28-oct; fasttime sacó needs info y Stale y pidió opinión del equipo; respondí sus objeciones (no-console, mantenimiento) el 27-nov**

Caso 11 — SwiftLint #6871 — Open — **confirmado + PR de fix (#6872) por un colaborador; le respondí en la PR con el residuo del grupo completo; reconfirmado 16-sep; 6-oct Akhrameev marcó un falso positivo en la heurística de anclas; PR cerrada por su autor el 2-nov: el límite requiere identidad en la entrada (hash de líneas vecinas), decisión de formato de los mantenedores**

Caso 12 — golangci-lint #6714 — **Closed (declined)** — declined, respondí, sin reapertura

Caso 13 — stylelint #9438 — Open — **retitulado y aceptado por el mantenedor como pedido de función**, esperando a ESLint

Caso 14 — oxc discussion #22198 — 2 comentarios publicados — **hilo vivo (21 participantes), diseño del mantenedor por conteo; mis comentarios sin respuesta, punto no adoptado**

Caso 15 — microsoft/agent-governance-toolkit (MSRC 136137) — **cerrado por MSRC como Low, sin CVE, fix planificado** — comportamiento reconocido; detalle completo publicado tras cumplirse la reserva

Caso 16 — bandit #1467 — Open — **reproducido por un tercero, que además escribió el fix**; bloqueado porque el repo no acepta PRs externas; **el 20-dic otro tercero probó el fix y el 22-dic apareció un segundo fix en otro fork; respondí el 22-dic**; sin mantenedores todavía

Caso 17 — checkov #7647 — Open — sin historia

Caso 18 — diff_cover #619 — **Closed (completed)** — cerrado sin comentario ni PR/commit vinculado; **sin evidencia de fix, estado incierto (reverificado 28-oct)**

Caso 19 — pa11y-ci #352 — Open — sin historia

Caso 20 — lighthouse-ci #1145 — **Closed** — connorjclark (29-oct): funciona según lo documentado, assert sin estado; "not planned" en el texto, completed en GitHub; respondí aceptando el cierre el 27-nov

Caso 21 — eslint-seatbelt #30 — Open — sin historia

Caso 22 — codecov/umbrella #1989 — Open — sin historia

Caso 23 — gitleaks #2239 — Open — **reproducido contra master por un tercero; desde el 28-sep un tercero (breken-ai) trabaja el fix y espera definición de migración de los mantenedores**

— mypy-baseline — **bloqueado, sin issue** — vulnerable confirmado en vivo, repo no acepta issues públicas

Caso 24 — vulture #430 — Open — sin historia

Caso 25 — knip #1949 — **Closed** — aceptado por el mantenedor y derivado a `#1532`, que al 9-sep sigue abierto

Caso 26 — deptry #1654 — **Closed (not planned)** — "AI slop", respondí con tono neutro, sin reapertura

Caso 27 — jscpd #938 — **Closed (implementado)** — el mantenedor publicó **v5.1.0** con el baseline de clones; los dos puntos que levanté quedaron dentro

Caso 28 — simian #23 — **Closed (completed)** — **reproducido por el colaborador (2-nov); fix del flag de CLI cerrado con el commit c4c126d el 14-dic; persistencia entre corridas rechazada por diseño; respondí el 3-nov**

Caso 29 — audit-ci #356 — **Closed (completed)** — quinnturner (4-dic): funciona según lo documentado, la entrada con ruta es la vía para una ocurrencia revisada; respondí aceptando el cierre el 4-dic

Caso 30 — pip-audit #1113 — **Closed (not planned)** — cerrado sin comentario

Caso 31 — safety #907 — Open — sin historia (1 comentario, solo bot de bienvenida)

Caso 32 — maven-pmd-plugin #724 — **Closed (not planned)** — elharo (11-oct): funciona según lo documentado, no es bug; respondí aceptando el cierre el 28-oct

Caso 33 — dependency-check #8751 — **Closed (not planned)** — cerrado sin comentario (code-only)

Caso 34 — transformers #29279 — **Closed (completed)** — **PR #47386 mergeada el 13-oct (d0deac8), el punto entró al código; issue cerrado el 20-oct**

Caso 35 — gemini-cli #28859 — **Closed (completed)** — la PR #29252 del mantenedor, mergeada el 8-sep; entra el fix estrecho, no la comparación permanente

Caso 36 — python-genai #2271 — Open, p2 — la otra mitad del 35 una capa abajo; un p2 bloqueando un p1

Caso 37 — ollama #14259 — Open — Linutesto midió que avisarle al modelo no alcanza: confabuló 3 de 3; **YauhenBichel sumó mediciones (16-sep)**

Caso 38 — mem0 #5439 — Open, **P1** — triage confirmó en código; la compuerta de la PR #6882 no limpia lo ya cruzado; 17-nov un tercero (fsy2020) reprodujo el cruce dentro de un mismo usuario, con pérdida de links en AsyncMemory.delete_all

Caso 39 — codex #9505 — Open — **el proyecto declaró preferir inteligencia del modelo; entré igual, declarado**

Caso 40 — copilot-cli #3945 — Open — la memoria filtrada traía una ruta local de otra máquina; el agente afirmó una acción de gobierno que no puede hacer

Caso 41 — claude-code #16600 — Open — el warning es correcto y por eso se ignora; la carga duplicada no la arregla un límite
Caso 42 — continue #11671 — Open — nueve comentarios y ningún mantenedor; el ensamblado no se puede leer antes de mandarlo; **invitado a operacionalizar, respondí con la firma de la función (16-sep)**

Caso 43 — litellm #36917 — **Closed (completed)** — fix en v1.98.0 (#34290), cerrado el 5-nov; el caso Copilot sigue en #48568

Caso 44 — ruff #1149 — Open — **primera línea; comenté el 14-oct encuadrando count vs git-diff vs identidad; cité Closure Trivialization; esperando respuesta**
