---
name: indice
description: "Índice de los 32 formularios de Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos II: índice de formularios

> Plugin `formularios-contratos-mercantiles-contratos-2` · 32 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre empresas del día a día: compraventa mercantil e internacional, suministro, transporte terrestre, marítimo y aéreo, logística, obra y servicios profesionales, consultoría, publicidad, eventos y turismo, condiciones generales de venta y cláusulas especiales.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-mercantiles-contratos-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-mercantiles`: Escritos de trámite y Comunicaciones y cartas
- `formularios-contratos-mercantiles-contratos-1`: Contratos y pactos I
- `formularios-contratos-mercantiles-contratos-3`: Contratos y pactos III

### Contratos, pactos y cláusulas (32)

| Código | Formulario | Skill |
|---|---|---|
| MER-0513 | Contrato de gestión de un hotel por operador hotelero | `contrato-gestion-hotel-operador-hotelero-mer-0513` |
| MER-0516 | Contrato de reserva de alojamiento turístico | `contrato-reserva-alojamiento-turistico-mer-0516` |
| MER-0517 | Contrato de dirección integrada de proyecto (project management) en construcción | `contrato-direccion-integrada-proyecto-project-mer-0517` |
| MER-0521 | Contrato de ingeniería (engineering) para la puesta en marcha de un establecimiento u obra | `contrato-ingenieria-engineering-puesta-marcha-mer-0521` |
| MER-0522 | Contrato de servicios de consultoría empresarial | `contrato-servicios-consultoria-empresarial-mer-0522` |
| MER-0526 | Contrato de mudanza de viviendas, locales u oficinas | `contrato-mudanza-viviendas-locales-u-oficinas-mer-0526` |
| MER-0527 | Contrato de ejecución de obra entre empresarios | `contrato-ejecucion-obra-entre-empresarios-mer-0527` |
| MER-0530 | Contrato de servicio de catering o restauración | `contrato-servicio-catering-restauracion-mer-0530` |
| MER-0531 | Contrato de reserva de alojamiento en agroturismo | `contrato-reserva-alojamiento-agroturismo-mer-0531` |
| MER-0532 | Contrato de servicios de handling | `contrato-servicios-handling-mer-0532` |
| MER-0535 | Contrato de servicio de banquetes | `contrato-servicio-banquetes-mer-0535` |
| MER-0537 | Contrato de fletamento parcial de aeronave no regular (split charter) | `contrato-fletamento-parcial-aeronave-no-regular-split-mer-0537` |
| MER-0543 | Contrato de prestación de servicios de formación | `contrato-prestacion-servicios-formacion-mer-0543` |
| MER-0546 | Contrato de ingeniería operativa entre cliente y empresa ejecutante | `contrato-ingenieria-operativa-entre-cliente-empresa-mer-0546` |
| MER-0552 | Contrato de realización de campañas publicitarias | `contrato-realizacion-campanas-publicitarias-mer-0552` |
| MER-0553 | Contrato de servicios profesionales de arquitectura | `contrato-servicios-profesionales-arquitectura-mer-0553` |
| MER-0555 | Contrato de servicios de asesoría fiscal y contable | `contrato-servicios-asesoria-fiscal-contable-mer-0555` |
| MER-0558 | Contrato de servicios de limpieza | `contrato-servicios-limpieza-mer-0558` |
| MER-0561 | Contrato de servicios de asesoría laboral | `contrato-servicios-asesoria-laboral-mer-0561` |
| MER-0562 | Contrato de enseñanza de conducción con autoescuela | `contrato-ensenanza-conduccion-autoescuela-mer-0562` |
| MER-0564 | Contrato de servicios de jardinería | `contrato-servicios-jardineria-mer-0564` |
| MER-0567 | Contrato de servicios de intermediación en adopción internacional | `contrato-servicios-intermediacion-adopcion-mer-0567` |
| MER-0568 | Contrato de restauración o reparación de una obra de arte | `contrato-restauracion-reparacion-obra-arte-mer-0568` |
| MER-0585 | Contrato de fletamento de buque | `contrato-fletamento-buque-mer-0585` |
| MER-0589 | Contrato de encargo de una campaña publicitaria a una agencia creativa | `contrato-encargo-campana-publicitaria-agencia-creativa-mer-0589` |
| MER-0593 | Contrato de emplazamiento de un soporte publicitario audiovisual | `contrato-emplazamiento-soporte-publicitario-audiovisual-mer-0593` |
| MER-0599 | Contrato de servicios de asesoría jurídica para una empresa | `contrato-servicios-asesoria-juridica-empresa-mer-0599` |
| MER-0600 | Contrato de externalización de procesos de negocio entre empresas | `contrato-externalizacion-procesos-negocio-entre-mer-0600` |
| MER-0601 | Contrato de prestación de servicios entre empresas | `contrato-prestacion-servicios-entre-empresas-mer-0601` |
| MER-0612 | Contrato de organización de un concierto | `contrato-organizacion-concierto-mer-0612` |
| MER-0615 | Contrato de subcontratación de obras | `contrato-subcontratacion-obras-mer-0615` |
| MER-0617 | Contrato de permuta mercantil de bienes muebles | `contrato-permuta-mercantil-bienes-muebles-mer-0617` |
