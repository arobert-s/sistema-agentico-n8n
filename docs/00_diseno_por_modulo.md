# Diseño por módulo: sistema agéntico de Contribuciones en n8n

> Estado: **propuesto, no acordado** con la jefatura del área de datos. Fecha: 2026-12-10.
> Fuentes: programa del curso AI Automation Avanzado (11 módulos), dominio de contribuciones de
> repositorio interno (`dominios/control_gestion/contribuciones/`) y el proyecto `contribuciones-rag`.

## La pregunta del sistema

> Antes de cada cuota: ¿qué pagos indebidos estamos por hacer y cuánto suman?

**Foco decidido el 2026-12-10: riesgo de pago evitado, no horas ahorradas.** Por horas, el caso no se
sostiene solo (`docs/02_roi.md`). El sistema se mide por el **monto en riesgo detectado antes del pago** y
por el **monto confirmado evitado**, que firma el responsable del proceso.

| Riesgo | Ejemplo | Prioridad | Módulo |
|---|---|---|---|
| Pago doble | Rol duplicado entre sociedades; pago a la TGR y re-cobro del financista por el mismo rol  | 1 | M1, M2, M4 |
| Pago improcedente | Sobretasa 7 bis en un rol en leasing cuyo contrato no permite el re-cobro  | 1 | M1, M2, M4, M7 |
| Intereses por atraso | Cuota vencida e impaga | 1 | M1, M2 |
| Desvío de presupuesto | Tasa mal registrada por destino; reavalúo desde el 2027-01-01 | 2 | M1, M5, M10 |
| Falta de respaldo | Cuota pagada sin comprobante | 3 | M1 |

Cuánto suman hoy esos riesgos: **No se puede confirmar**. Llenar el registro de riesgos de
`roi/supuestos.json` es la primera medición que necesita el business case de M8 a M11.

## Reglas que no cambian en ningún módulo

1. **El modelo no calcula cifras.** Las cifras salen de herramientas deterministas: Excel hoy, SQL o la
   API de `contribuciones-rag` mañana. Viene de ADR-004 de `contribuciones-rag` y de CLAUDE.md.
2. **Herramientas de solo lectura** salvo las que el módulo exige (memoria, CRM, borradores). Ningún
   agente paga, registra en SAP, reclama ni contacta al SII o a la TGR.
3. **Toda alerta es HIPÓTESIS** hasta que el responsable del proceso la confirme con evidencia.
4. **Máximo de iteraciones entre 5 y 10** en cada agente.
5. **Dos repositorios:** el privado guarda lo productivo; el público recibe una copia enmascarada para la
   evaluación (`docs/01_publicacion_enmascarada.md`).

## Stack: Microsoft donde se pueda

| Pieza | Elección | Lo que pide el curso | Riesgo de nota |
|---|---|---|---|
| Orquestador | n8n self-hosted en Docker | n8n community o nube freemium | Ninguno |
| Modelo | OpenAI Chat Model: gpt-4o-mini, y gpt-4o en el juez o en el A/B | GPT-4o o Claude | Ninguno |
| Datos de roles | Excel 365 (OneDrive/SharePoint) → SQL Server de solo lectura | Google Sheets | Bajo: es el rol de "herramienta" |
| Log de supervisión | **Outlook** | "un canal externo, como Slack o Gmail" | **Medio**: en M1, dos criterios que suman 70% nombran Slack o Gmail. Confirmar con el tutor |
| Memoria (M3) | Lista de SharePoint o Excel 365, por `Session_ID` | Airtable o Google Sheets | Bajo: el curso dice "simuladores de base de datos" |
| CRM (M4) | Lista de SharePoint "Contrapartes" (financistas, asesores, municipios) | HubSpot o Salesforce | **Medio**: la rúbrica exige 3 integraciones OAuth2 reales |
| Correo de entrada y borradores (M4) | Outlook: Trigger + Create Draft | Gmail | Bajo: misma operación |
| Canal del equipo (M4) | Teams | Slack | Bajo |
| Base documental (M5) | **LlamaCloud** con normativa pública | LlamaCloud con credencial de la academia | Ninguno. Microsoft no tiene un equivalente dentro del curso |
| Voz (M6) | Bot de Telegram + Whisper + ElevenLabs | WhatsApp o Telegram | Ninguno. Teams no expone notas de voz a n8n sin un Azure Bot |
| Logs estructurados (M8 y M9) | Lista de SharePoint o Excel con `traceId` | Airtable o Google Sheets | Bajo |

**Choque con M11:** la entrega final pide "exclusivamente capas gratuitas o freemium". Microsoft 365
corporativo no es freemium. Hay que plantearlo con el tutor antes de M4. Si no se acepta, el plan B es
cambiar solo los nodos marcados como "Medio" a Gmail, Slack y HubSpot free en la copia pública.

## Evolución por módulo

### M1 · Agente base (JSON en repo público) — **hecho**

`Chat Trigger → Asesor de Contribuciones (Tools Agent, máx. 8) + Excel 365 Tool → Outlook (log) → Set`

Archivo: `workflows/m1_asesor_contribuciones.json`. Datos: `datos_sinteticos/maestro_contribuciones_ficticio.xlsx` (hojas Roles y Pagos; generado con `scripts/generar_maestro.py`).

### M2 · Multiagente (PDF)

Manager con enrutamiento por taxonomía cerrada y tres workers como sub-workflows.

| Intención | Worker | Qué hace | Herramienta |
|---|---|---|---|
| `ESTADO_ROL` | W1 Datos de rol | Rol, centro o sociedad: avalúo, tasa, destino y alertas | Excel → SQL |
| `PAGOS_CUOTAS` | W2 **Control previo al pago** (worker principal) | Devuelve los roles con `monto_riesgo_pago` > 0, ya ordenados por `prioridad_riesgo`, y el total calculado por un nodo Code, nunca por el modelo | Excel → SQL |
| `NORMATIVA` | W3 Normativa | En M2 responde desde un texto fijo; en M5 pasa a RAG | → LlamaCloud |
| `FUERA_DE_AMBITO` / dudosa | Escape humano | Correo a supervisión, sin respuesta automática | Outlook |

- Router: AI Agent con salida JSON `{intencion, confianza, entidad}`. Si la confianza es menor que 0,7, va al
  escape humano.
- Antes de cada `Execute Workflow`: un nodo `Set` que pasa solo `{traceId, intencion, entidad, pregunta}`.
- Contrato de salida de cada worker: `{"status": "success"|"error", "data": {...}, "error": null|"..."}`.
- **Wait for child to finish** activado; cada worker con *Error Workflow* y una rama que devuelve
  `status: error`, para que el manager responda "no pude consultar X" en vez de romperse.
- El `traceId` nace aquí (`$execution.id`) y viaja a todos los workers: sirve en M9.
- **Los workers filtran antes de entregar filas al modelo.** Leer los 903 roles cuesta ~113.000 tokens por
  consulta (`docs/02_roi.md`).

### M3 · Memoria (PDF)

- Tabla `Sesiones` (Lista de SharePoint): `Session_ID`, `cargo_usuario`, `ultimo_rol_consultado`, `status`,
  `asunto_principal`, `puntos_clave`, `accion_requerida`, `n_intercambios`, `actualizado`.
- Lectura por `Session_ID` → IF "¿existe?" → si no, crear el registro sin mostrar variables vacías.
- Se inyecta en el system prompt entre `[INICIO DE CONTEXTO COMPARTIDO]` y `[FIN DEL CONTEXTO COMPARTIDO]`.
- Más de 5 intercambios → gpt-4o-mini resume en JSON `{asunto_principal, puntos_clave, accion_requerida}` y
  sobrescribe el registro (idempotente).
- Prohibido guardar transcripciones completas, montos por rol o el contenido de la hoja.

### M4 · Integraciones (JSON en repo público)

Caso: **la casilla de contribuciones como punto de control del pago doble**. Hoy llegan por correo cobros
de contribuciones y sobretasa de financistas, avisos de asesores y consultas internas. Un re-cobro de un
financista por un rol que ya se pagó a la TGR es exactamente el pago doble que se quiere evitar. El agente
clasifica el correo y, si es `COBRO_FINANCISTA`, consulta el maestro: si el rol ya figura pagado a la TGR
o el contrato excluye la sobretasa, el borrador sale marcado **[RIESGO DE PAGO DOBLE]** para revisión
humana.

```
Outlook Trigger (casilla de contribuciones)
 → ① IF anti auto-reply (Auto-reply, Out of office, Undeliverable, no-reply@)
 → AI Agent: clasifica COBRO_FINANCISTA | AVISO_ASESOR | CONSULTA_INTERNA | OTRO y redacta la respuesta
 → ④ Set: deja solo remitente, asunto, cuerpo en texto y clasificación; valida que el remitente no venga vacío (400)
 → ② Lookup en la lista "Contrapartes" → existe: Update / no existe: Create (409)
 → ③ Outlook Create Draft (nunca envía: lo aprueba una persona)
 → Teams: aviso al equipo con la clasificación y un enlace al borrador
```

Integraciones OAuth2 (3): Outlook, SharePoint (lista Contrapartes) y Teams, con alcances mínimos de
Microsoft Graph: `Mail.ReadWrite` para leer y crear borradores (no `Mail.Send` en este flujo),
`Sites.Selected` y `ChannelMessage.Send`.

### M5 · RAG (PDF)

- Corpus **público**, sin datos de la empresa: Ley 17.235 (texto refundido en el DFL 1 de 1998), Ley 21.806
  art. 72 (reavalúo 2027), guías del SII sobre contribuciones y sobretasas, y el DS 102 de 2024. Se
  descargan de sii.cl, bcn.cl y diariooficial.
- LlamaCloud Data Source → `Vector Store Retrieve Tool` dentro de W3 Normativa.
- Top-K y Minimum Score justificados: textos legales con artículos cortos → Top-K bajo (3 a 4) y score
  alto para no mezclar sobretasas distintas.
- Regla del prompt: responder al 100% con los fragmentos, citar artículo y fuente, y si no está, "No sé".
- 5 preguntas ciegas informales, por ejemplo "¿cuándo cambia el avalúo de las bodegas?" o "¿me cobran
  más si el terreno está pelado?" (sitio no edificado).
- Gobernanza: revisión semestral (marzo y agosto, cuando se publica el avalúo), más una revisión
  extraordinaria ante una ley o resolución nueva. Responsable por cargo.

### M6 · Voz (PDF)

Bot de Telegram para una consulta rápida en terreno ("¿qué cuotas vencen este mes en el centro X?"):
Telegram Trigger → IF audio válido → Whisper (`es`) → manager de M2 → respuesta de hasta 200
caracteres, sin URL, viñetas ni emojis → ElevenLabs Multilingual → Telegram Send Audio. El binario no se
guarda (ejecuciones con `saveDataSuccessExecution: none`). El valor de negocio es bajo y se dice así en
el PDF: es el módulo que menos aporta a este caso.

### M7 · Vertical de industria (PDF de consultoría)

Vertical **Finanzas y legal**. Material que ya existe en repositorio interno:

- Diagnóstico: planilla maestra con más de 40 hojas, tasa escrita a mano por rol y copiar y pegar por
  sociedad (`contribuciones_planilla_maestra.md`, hallazgos 1 a 10).
- Coreografía: manager + W1, W2 y W3, más el agente de casilla de M4.
- Permisos: tabla de lectura y escritura por conector.
- Semáforo HITL: verde (log, consulta, alerta), amarillo (borrador de respuesta, registro de
  contraparte), rojo (pagar, reclamar, rectificar, cambiar el maestro). El rojo siempre es humano.
- Scorecard: las secciones 6 y 7 de `agente_asesor_contribuciones.md` (diagnóstico por rol y fichas de
  oportunidad).

### M8 · Evaluación (PDF)

- Sub-workflow **Juez** (gpt-4o) con salida JSON
  `{exactitud_factual, montos_iguales_a_fuente, uso_de_fuente, cumplimiento_reglas, claridad, veredicto, motivo}`
  (1 a 5). `montos_iguales_a_fuente` compara cada monto de la respuesta con el de la herramienta: un monto
  inventado o mal copiado es 1, y la respuesta se escala.
- Switch: Aceptar (todo ≥ 4) / Corregir y reintentar una vez (algún 3) / Escalar a una persona
  (`exactitud_factual` < 4 o cualquier 1 o 2).
- A/B, 5 corridas por brazo: **A** = gpt-4o-mini con el prompt actual; **B** = gpt-4o-mini con
  pocos ejemplos (*few-shot*), o gpt-4o. Se mide precisión contra el set dorado y costo por corrida.
- Set dorado: se reutiliza la idea de B1 de `contribuciones-rag` (respuesta esperada calculada por
  fórmula o SQL, no por el modelo).

### M9 · Gobernanza (PDF)

- Esquema de log JSON: `traceId, timestamp, workflow, nodeName, intencion, toolName, toolOutputHash,
  systemPromptVersion, confidenceScore, juezVeredicto, costoEstimado`.
- Llave de OpenAI de desarrollo con tope mensual; otra para producción.
- Mapa de riesgos: inyección de instrucciones dentro de correos (M4) y documentos (M5), alucinación de
  montos y fuga de datos por correo.
- Gobierno de datos: la decisión A3 de `contribuciones-rag` (qué datos se pueden enviar a OpenAI) aplica
  igual aquí.

### M10 · Propuesta de valor (PDF)

Brochure para la jefatura de Control de Gestión. Roadmap de 4 fases que calza con el patrón del área:
modo sombra → piloto de solo lectura → escritura controlada con HITL (borradores, registros) →
autonomía supervisada. Para el pricing híbrido se plantea como consultoría hipotética, porque es
exigencia del curso: internamente no se factura. El componente de rendimiento (*success fee*) se fija sobre
el **monto confirmado evitado**, con acta del responsable del proceso: es atribuible y auditable, que es lo
que pide la rúbrica.

### M11 · Proyecto final (PDF DMSA)

Webhook asincrónico (responde 202 de inmediato) → manager → workers → **Juez obligatorio** → si
`exactitud_factual` < 4, va a la cola humana; si no, notificación por Outlook o Teams. Se documenta con
3 ejemplos reales del juez y el ROI.

## Brechas que hay que cerrar antes de M8

| Brecha | Por qué importa | Cómo se cierra |
|---|---|---|
| Línea base de horas (preparar el pago por cuota, revisar la provisión) | M8, M10 y M11 piden ROI sobre una línea base explícita | Cronometrar la cuota de abril de 2027 con el responsable del proceso, sin estimar |
| Monto en riesgo y su frecuencia (pago doble, sobretasa, atraso) | **Es el business case.** Sin esto, el ROI queda en "No se puede confirmar" | Auditoría piloto de 3 a 5 roles (`agente_asesor_contribuciones.md` §17), historial de la cuenta puente y modo sombra en la cuota de abril de 2027 |
| Decisión A3: datos reales hacia OpenAI | El repo privado es "productivo" pero hoy no está aprobado enviar datos de roles a OpenAI | jefatura del área de datos, con TI y Legal |
| Visto bueno del tutor a Outlook en vez de Slack/Gmail y a Microsoft 365 frente a "solo freemium" | Dos criterios de M1 (70%) nombran Slack o Gmail; riesgo también en M4 y M11 | Preguntarlo antes de M4 |

## Riesgos aceptados y mitigación

Se eligió contribuciones sabiendo que encaja sólo en parte con el curso. Decisión registrada el
2026-12-10, con un vigía de renovaciones de Unit Price como alternativa descartada.

| Riesgo aceptado | Efecto si se materializa | Mitigación |
|---|---|---|
| **M4: la bandeja de entrada y el CRM quedan forzados.** Hoy no se sabe si existe un buzón donde lleguen comprobantes o avisos de financistas, ni con qué volumen. | Un M4 que se ve artificial a ojos del evaluador. | Confirmar el buzón y su volumen antes de M4. Si no existe, la bandeja será la de re-cobros de leasing y comprobantes, y el borrador [RIESGO DE PAGO DOBLE] se mantiene como HITL. |
| **Frecuencia baja: 4 cuotas al año.** | Pocos casos reales para M8 (A/B con 5+5 corridas) y para medir adopción. | M8 se corre sobre datos sintéticos y preguntas ciegas. En producción, el uso se cuenta por cuota, no por mes. |
| **Duplica `contribuciones-rag`.** | Dos fuentes de respuesta sobre la misma norma. | n8n es la capa de orquestación y HITL. Más adelante llama a la API de `contribuciones-rag` como herramienta determinista, sin reimplementar el cálculo. |
| **ROI no medido.** | El business case de M10 y M11 queda en "No se puede confirmar". | Ver la brecha "Monto en riesgo y su frecuencia". Hacer una auditoría piloto y un modo sombra en la cuota de abril de 2027 (`docs/02_roi.md`). |
| **Datos sensibles y decisión A3 pendiente.** | No se pueden enviar roles reales a OpenAI. | El curso se hace sólo con datos sintéticos y el repo público pasa por `publicar.py`. Los datos reales esperan la decisión de la jefatura del área de datos. |
| **Stack Microsoft frente a la rúbrica (Slack, Gmail y solo freemium).** | Pérdida de puntaje en M1 (70%), M4 y M11. | Preguntar al tutor antes de M4. El plan B es un nodo de log paralelo en Gmail o Slack sólo para la entrega. |
