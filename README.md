# Casos de defectos estructurales

Registro publico de defectos estructurales reportados en herramientas y
runtimes de codigo abierto. 44 casos, cada uno con su issue en el upstream,
su reproduccion y su estado.

No es una lista de bugs. Es el mismo defecto encontrado 44 veces en 44
proyectos distintos, en dos formas.

## Primera linea: contar en vez de identificar

Casos 1 a 33 y 44. Linters, baselines de type-checking, detectores de codigo
duplicado, scanners de secretos, gates de vulnerabilidades de dependencias.

El mecanismo de baseline, supresion o exclusion trackea un agregado por
bucket: un numero, un porcentaje, un ID pelado, un nombre pelado. No la
identidad completa de la instancia, que seria archivo + linea + hash del
contenido, o ID + paquete + version + ruta.

La consecuencia: un swap del mismo tamano pasa invisible. Se arregla un
defecto real, entra una regresion real, el conteo no se mueve y el gate da
verde. La herramienta informa que nada cambio. Cambiaron dos cosas.

## Segunda linea: no poder decir que entro

Casos 34 a 43. Runtimes que arman el contexto de un modelo de lenguaje:
frameworks de agentes, proxies entre proveedores, capas de memoria, CLIs.

El sistema ensambla lo que le manda al modelo y despues no puede declarar
que entro y que quedo afuera. Trunca sin avisar. Descarta un campo que no
reconoce y devuelve 200. Sirve un modelo distinto del pedido y atribuye el
resultado al pedido. Una seccion ausente y una seccion vacia se ven igual.

Es la misma falla que la primera linea, un nivel mas arriba: el sistema
reporta un agregado y no puede reconstruir la identidad de lo que hizo.

## Que hay en cada caso

Reproduccion, declarada como en vivo o solo por lectura de codigo. El issue
filed en el upstream, con link. El estado y la historia: que respondio el
proyecto, que se corrigio, que se rechazo y por que.

El indice del final tiene los 44, caso por caso.

## Estado al 28 de octubre de 2026

Recuento completo, verificado en vivo contra cada hilo el 28-oct. Reemplaza
como recuento vigente al censo del 9 de septiembre, que queda abajo como
historia.

44 casos indexados, 34 en la primera linea y 10 en la segunda. 42 son
issues: 21 cerrados y 21 abiertos. Los otros dos son un comentario en una
discussion (oxc #22198) y un reporte de disclosure coordinada (MSRC), que no
tienen estado de issue. 35 casos con respuesta registrada del proyecto
(comentario, accion o cierre); 9 sin respuesta. Cifras actualizadas al 22 de
diciembre (movimientos abajo).

El proyecto escribio y publico el cambio:

- kucherenko/jscpd #938. Baseline de clones publicado en la v5.1.0.
- google-gemini/gemini-cli #28859. PR #29252 del mantenedor, mergeada.
- sverweij/dependency-cruiser #1078. v18.3.0 con delta y modo shrink-only,
  v18.4.0 con entradas stale en los reporters y exit no-cero. Cerrado por el
  owner el 22-sep.
- huggingface/transformers #29279. PR #47386 del mantenedor, mergeada el
  13-oct: sanitize_control_tokens, cobertura de todos los control tokens y
  un guard que rechaza si el contenido produce el id de un control token.
  Issue cerrado el 20-oct.
- BerriAI/litellm #36917. Fix en v1.98.0 (#34290), cerrado el 5-nov.

El proyecto mergeo mi parche:

- seddonym/import-linter #375. PR #376, mergeada por el mantenedor el
  24-ago.

Un tercero escribio o esta escribiendo el fix:

- PyCQA/bandit #1467. Un tercero reprodujo el caso y escribio el fix. El
  repo no acepta PRs externas. El 20-dic otro tercero probo ese fix y el
  22-dic aparecio un segundo fix en otro fork; respondi el 22-dic.
- realm/SwiftLint #6871. LizunovSergey cerro su PR #6872 el 2-nov: el fix
  necesita identidad en la entrada de baseline, decision de formato de los
  mantenedores.
- rubocop/rubocop #15570. PR #15705 de aprylewu, mergeada por bbatsov el
  11-nov: los globs de exclusion se expanden antes del audit.
- gitleaks/gitleaks #2239. breken-ai trabaja el fix desde el 28-sep y espera
  que los mantenedores definan la migracion de las entradas por posicion.

Aceptado o en decision, todavia sin construir:

- eslint/eslint #21226. El equipo pidio un RFC; descripcion reescrita con la
  propuesta concreta el 28-oct, objeciones respondidas el 27-nov.
- webpro-nl/knip #1949. Aceptado y derivado a #1532, que sigue abierto.
- stylelint/stylelint #9438. Retitulado y aceptado como pedido de funcion.

Los cierres sin cambio tambien estan en el indice, con el motivo. Los mas
recientes: github/spec-kit #4106, cerrado el 20-dic por el bot de stale como
not planned, con el preset en el catalogo de la comunidad (PR #4201) y el PR
de un tercero al core, #4160, cerrado sin merge el mismo dia;
quandarypeak/simian #23, cerrado el 14-dic con el fix del flag
de CLI y la persistencia entre corridas rechazada por diseno; IBM/audit-ci #356, cerrado el 4-dic como comportamiento
documentado; eslint/eslint #21223, rechazado por el TSC el 29-oct;
GoogleChrome/lighthouse-ci #1145, cerrado el 29-oct como comportamiento
documentado; apache/maven-pmd-plugin #724, not planned el 11-oct.
Bachmann1234/diff_cover #619 figura cerrado como completed, pero sin
comentario, PR ni commit: queda como incierto.

## Estado al 9 de septiembre de 2026

43 casos indexados, 33 en la primera linea y 10 en la segunda.
11 cerrados, 30 abiertos, 28 con respuesta registrada del proyecto.

El proyecto escribio y publico el cambio:

- kucherenko/jscpd #938. El mantenedor publico v5.1.0 con el baseline de
  clones el 30-ago y cerro el issue trece minutos despues.
- google-gemini/gemini-cli #28859. El mantenedor abrio la PR #29252, la
  mergeo y cerro el issue el 8-sep, veintiuna horas despues del comentario.

El proyecto mergeo mi parche:

- seddonym/import-linter #375. PR #376, mergeada por el mantenedor el
  24-ago. La funcion entra al proyecto.

Escrito por un tercero, sin poder entrar:

- PyCQA/bandit #1467. Un tercero reprodujo el caso y escribio el fix. El
  repo no acepta PRs externas.

Aceptado y todavia sin construir:

- webpro-nl/knip #1949. Aceptado y derivado a #1532, que sigue abierto.
- stylelint/stylelint #9438. Retitulado y aceptado como pedido de funcion.
- eslint/eslint #21223. Etiquetado core y feature, con un colaborador
  ofreciendose a implementarlo.
- github/spec-kit #4106. Preset propio publicado, hoy en v1.0.1.

Los cierres sin cambio tambien estan, con el motivo.

## Movimientos al 16 de septiembre de 2026

Desde el censo del 9 de septiembre, verificado en vivo contra cada hilo. El
censo agregado de arriba (43 indexados, 33 y 10) fue el ultimo recuento
completo hasta el del 28 de octubre; lo de aca son los cambios de estado sobre esos casos, mas
la circulacion de segunda linea al final.

El proyecto escribio y publico el cambio:

- sverweij/dependency-cruiser #1078. El owner publico la v18.3.0 con las tres
  piezas: conteo de delta al actualizar la baseline (total, nuevas, existentes,
  removidas), un modo shrink-only que no admite violaciones nuevas, y el flag
  --baseline-shrink-only. PRs #1079, #1085 y #1088.

Aceptado y en el catalogo:

- github/spec-kit #4106. El preset closed-vocabulary quedo mergeado en el
  catalogo de la comunidad (PR #4201). Ademas hay un PR de un tercero, #4160,
  que lleva el mismo chequeo al analyze del core.

Un tercero escribio el fix, en revision:

- realm/SwiftLint #6871. LizunovSergey escribio el PR #6872 con el enfoque de
  ancla; espera aprobacion del mantenedor.

El mantenedor abrio el fix, en progreso:

- huggingface/transformers #29279. Rocketknight1 abrio el PR #47386 de
  sanitizacion del input de chat. La discusion converge en tokenizar el
  contenido no confiable aparte, para que no pueda producir los ids
  estructurales del modelo.

Cerrado con respuesta de fondo:

- phpstan/phpstan #15078. El mantenedor confirmo que la granularidad actual es
  un compromiso deliberado y derivo a sarb para el seguimiento por linea.

Segunda linea, en circulacion:

- El paper Engine Provenance llevo el caso de sustitucion silenciosa de modelo
  a mas runtimes: bifrost #6742, oh-my-pi #10294, goose #11041,
  claude-code-router #1787 y claude-code #81562. El campo de procedencia
  faltante quedo abierto como issue propio en simonw/llm #1681. Cada hilo se
  reduce a lo mismo: un motor respondio y el runtime atribuyo el turno al modelo
  pedido, no al que corrio. Estas son intervenciones sobre hilos de terceros
  mas el issue propio en simonw/llm, no casos nuevos del indice.

## Movimientos al 14 de octubre de 2026

Primera veta nueva de primera linea desde el censo del 9 de septiembre. El
indice pasa a 44; el censo agregado seguia siendo el del 9-sep.

- astral-sh/ruff #1149. El hilo de baseline para adopcion incremental
(abierto desde 2022, 40+ comentarios, labels core y suppression) esta
decidiendo entre un baseline por conteo al estilo elm-review/ESLint y el
git-diff new-from-rev de golangci-lint. Comente encuadrando la eleccion por
lo que certifica cada gate: el conteo certifica que el numero no subio, el
git-diff que no hay nada nuevo en las lineas tocadas, y ninguno certifica
que los problemas grandfathered sigan siendo los mismos. Para eso el baseline
tiene que ir atado al contenido de cada violacion. Cite Closure
Trivialization. Posteado, esperando respuesta.

## Movimientos al 17 de octubre de 2026

Segunda linea, en circulacion:

- aaif-goose/goose #11041. El punto que deje (que el fallback al modelo
pedido no debe leerse como confirmacion de cual sirvio) quedo como requisito
del mantenedor y en el codigo. La PR #12914, que cierra el issue, muestra el
nombre no confirmado como "gpt-4o (requested)" y agrega un test que verifica
que un modelo resuelto se rinde sin esa etiqueta y uno no reportado con ella.
Estado Verification.

## Trabajo relacionado

Closure Trivialization in Typed Separation Systems
https://doi.org/10.5281/zenodo.21908527

Rick App: Fail-Closed Context Governance in the Browser
https://doi.org/10.5281/zenodo.22654842

Engine Provenance: Deterministic admission control over silent model
substitution in LLM runtimes
https://doi.org/10.5281/zenodo.22722523

Diego Gabriel Impieri
https://orcid.org/0009-0003-9082-650X

## Movimientos al 28 de octubre de 2026

Verificado en vivo contra cada hilo. Con esto se reconto el censo completo
(seccion Estado al 28 de octubre, arriba).

- sverweij/dependency-cruiser #1078. v18.4.0 y cierre como completed el
  22-sep. Respondi el 28-oct.
- apache/maven-pmd-plugin #724. Cerrado como not planned el 11-oct: funciona
  segun lo documentado. Respondi aceptando el cierre el 28-oct.
- huggingface/transformers #29279. PR #47386 mergeada el 13-oct, issue
  cerrado el 20-oct.
- eslint/eslint #21223. PR #21288 cerrada sin merge el 1-sep porque el issue
  no estaba aceptado. El 26-oct el equipo confirmo el gap y lo paso al TSC.
- eslint/eslint #21226. Pedido de RFC el 21-sep, label Stale el 21-oct,
  descripcion reescrita con la propuesta concreta el 28-oct.
- realm/SwiftLint #6871. Falso positivo marcado en la PR #6872 el 6-oct.
- gitleaks/gitleaks #2239. Un tercero trabaja el fix desde el 28-sep.
- oxc-project/oxc #22198. Hilo vivo, diseno del mantenedor por conteo; mis
  comentarios siguen sin respuesta.
- Bachmann1234/diff_cover #619. Reverificado: cierre sin evidencia de fix,
  pasa a incierto.

## Movimientos al 3 de noviembre de 2026

- realm/SwiftLint #6871. LizunovSergey cerro su PR #6872 el 2-nov: con regla,
  razon y texto de linea como clave, un reemplazo y un corrimiento uniforme son
  la misma entrada del filtro. Hace falta identidad en la entrada de baseline
  (por ejemplo un hash de lineas vecinas), decision de formato de los
  mantenedores. Respondi el 3-nov.
- quandarypeak/simian #23. El colaborador lo reprodujo y arreglo el flag
  -failOnDuplication=N% del CLI (PR #28). Rechazo persistir fingerprints entre
  corridas por diseno y senalo que el XML ya emite un fingerprint por set.
  Respondi el 3-nov. Pasa de sin respuesta a con respuesta.

## Movimientos al 27 de noviembre de 2026

- eslint/eslint #21223. El TSC rechazo la propuesta el 29-oct y nzakas cerro
  el issue como not planned.
- eslint/eslint #21226. fasttime saco needs info y Stale, resumio la
  propuesta y marco dos costos: mantenimiento y reglas que repiten el mismo
  texto (no-console). Pidio opinion al equipo. Respondi el 27-nov: el digest
  es sobre el multiconjunto de textos, no se mueve ante texto identico ni ante
  corrimientos. Un tercero lo referencio desde bigbizze/lintai#13.
- rubocop/rubocop #15570. PR #15705 de un tercero mergeada el 11-nov
  (3c84b02). El fix entro al codigo.
- GoogleChrome/lighthouse-ci #1145. Cerrado el 29-oct: maxLength es una
  asercion sin estado y lhci assert no guarda baseline entre corridas.
- BerriAI/litellm #36917. Fix en v1.98.0 (#34290), cerrado el 5-nov; el caso
  de Copilot sigue en #48568.
- mem0ai/mem0 #5439. Un tercero reprodujo el 17-nov el cruce de scopes dentro
  de un mismo usuario, con perdida de links en AsyncMemory.delete_all. La PR
  #6882 lo evitaria y sigue abierta.
- github/spec-kit #4106 y PR #4160. Marcados stale el 17-nov.
- anthropics/claude-code #81562 y can1357/oh-my-pi #10294. Cerrados por
  inactividad el 18-nov y el 25-nov.

## Movimientos al 4 de diciembre de 2026

- IBM/audit-ci #356. quinnturner lo cerro el 4-dic sin cambio de codigo: un
  GHSA-ID sin ruta cubre el advisory en todos los paths a proposito, y para una
  ocurrencia revisada el README recomienda la entrada con ruta, que audit-ci
  imprime al fallar. Respondi aceptando el cierre y senalando que el riesgo
  esta en el default. Pasa de sin respuesta a cerrado con respuesta.

## Movimientos al 14 de diciembre de 2026

- TNG/ArchUnit #1700. Primera respuesta del mantenedor: schulzjo-tng se asigno
  el issue y pregunto si allowStoreCreation=false y allowStoreUpdate=false no
  lo resuelven, y que formato de reporte propongo. Respondi el mismo dia: esas
  propiedades cierran el crecimiento silencioso en CI pero no el flujo donde el
  store se actualiza localmente y se commitea; propuse una linea por regla
  congelada con la cantidad almacenada y el delta desde la ultima escritura.
- quandarypeak/simian #23. Cerrado como completed el 14-dic con el commit
  c4c126d, que lleva el fix de -failOnDuplication=N% al CLI.

## Movimientos al 22 de diciembre de 2026

- PyCQA/bandit #1467. El 20-dic un tercero probo el fix de MGpromax con un
  caso de dos archivos y total constante: el fix reporta el hallazgo extra.
  El 22-dic otro tercero publico un segundo fix en su fork, con el mismo
  enfoque. Respondi el 22-dic: la multiplicidad cubre el caso reportado y no
  poder decir cual ocurrencia identica es la nueva es el limite esperado.
  Sin mantenedores en el hilo todavia.
- github/spec-kit #4106 y PR #4160. Cerrados por el bot de stale el 20-dic,
  el issue como not planned y el PR sin merge. El mantenedor habia dejado el
  preset como opt-in y diferido el core hasta tener corridas de agente antes
  y despues.
