---
source: secondary
method: mixed
date: 2026-12-03
question: Cómo resuelven la colaboración en vivo dentro de la reunión Zoom, Google Meet y Slack, y en qué plan la ponen; qué integraciones de Miro, Mural, FigJam y Loop existen y qué fricción tienen los invitados; cuánto cobra el mercado frente a los USD 8 de Max y si IT consolida herramientas; qué dicen los estudios sobre la participación cuando el trabajo sale a otra herramienta.
opportunity: colaboracion-en-vivo-reuniones
---

# Research: colaboración en vivo durante las reuniones

**Resumen.** Hay tres hallazgos que cambian decisiones:

1. **La coedición en vivo es un básico de los planes base, y lo que el mercado cobra aparte es la IA.** Meet, Zoom y Slack la incluyen desde su primer plan pago, y Microsoft ya incluye Whiteboard y Loop sin costo extra. Los upsells actuales se venden con IA y seguridad (Copilot, Teams Premium, el tier avanzado de Zoom). No encontramos ninguna fuente que cite la colaboración en vivo como motivo para subir de tier en M365. Esto pone en riesgo la creencia #2: la solución podría tener que ir en los planes base como palanca de retención, o el upsell podría ser la capa de IA y no la colaboración.
2. **El hueco está en los participantes externos y en la fricción de acceso, no en la pizarra en sí.** Las notas Loop y Facilitator dejan afuera a los externos. Las pizarras externas permiten editar sin cuenta, pero piden aprobación de IT, a veces doble, e instalar apps. Nadie integra de forma nativa una pizarra de nivel Miro dentro de la reunión.
3. **La IA de recap ya resuelve parte de "el conductor pasa a mano lo decidido"** (Facilitator con Copilot). La segunda mitad de la creencia #4 puede estar parcialmente resuelta para quien paga Copilot.

**Límite.** Esto es evidencia sobre el mercado, no sobre los usuarios de Teams. No verifica ninguna creencia, solo cambia su prioridad. La mayoría de los estudios citados los patrocinan proveedores, Microsoft incluido.

**Notas de método.** Usamos búsqueda web con 4 agentes en paralelo, uno por pregunta. Algunas páginas oficiales (microsoft.com/teams/premium, help.miro.com, AppSource) no respondieron a la lectura directa. Lo que viene solo del fragmento del buscador lleva `[verificado (extracto de buscador): …]`: conviene abrir la página antes de citarla afuera.

**Aclaración sobre el caso.** "Business Max" no existe como plan de Microsoft. Los planes comerciales reales son Business Basic USD 7, Business Standard USD 14 y Business Premium USD 22 por usuario/mes, desde el 1/7/2026 [verificado: https://www.microsoft.com/en-us/licensing/news/2026-m365-packaging-pricing-updates — 2026-12-03]. El análogo real más cercano a "Premium + USD 8 por funciones avanzadas de reunión" es el add-on Teams Premium, a USD 10 [verificado (extracto de buscador): https://www.microsoft.com/en-us/microsoft-teams/premium — 2026-12-03]. Los datos del caso se mantienen como `unverified`.

## Competidores directos: la colaboración dentro de la reunión

| Producto | Qué hay dentro de la reunión | Plan donde está | Precio (USD/usuario/mes) |
|---|---|---|---|
| **Microsoft Teams (línea base)** | Whiteboard y anotaciones; notas colaborativas Loop; Facilitator (notas con IA en vivo, que todos editan) | Whiteboard desde Teams Essentials [verificado (extracto de buscador): https://www.microsoft.com/en-za/microsoft-teams/compare-microsoft-teams-business-options — 2026-12-03]; Loop requiere OneDrive/SharePoint [verificado: https://learn.microsoft.com/en-us/microsoft-365/loop/loop-requirements — 2026-12-03]; Facilitator requiere Copilot [verificado: https://techcommunity.microsoft.com/blog/microsoft365insiderblog/keep-meetings-focused-and-productive-with-facilitator-in-teams/4456029 — 2026-12-03] | Teams Premium 10; Copilot Business 21 (hasta 300 usuarios) [verificado: https://www.microsoft.com/en-us/microsoft-365/blog/2025/12/02/microsoft-365-copilot-business-the-future-of-work-for-small-businesses/ — 2026-12-03]; Copilot enterprise ~30 [conocimiento del modelo — verificar] |
| **Zoom Workplace** | Whiteboard que "escucha" la reunión; Docs (Zoom Canvas) en panel lateral; Notes compartidas; AI Companion | Basic y Pro: 3 pizarras sin IA; Business: pizarras ilimitadas con IA [verificado: https://zoom.us/pricing — 2026-12-03] | Pro 14,16; Business 18,33 (anual) [verificado: https://zoom.us/pricing — 2026-12-03]; tier IA avanzado 20 [verificado: https://www.zoom.com/en/compare/zoom-vs-other-ai-tools/ — 2026-12-03] |
| **Google Meet / Workspace** | Coedición de Docs, Sheets y Slides presentados en la llamada; Gemini toma notas; pizarra delegada a socios (FigJam, Lucidspark, Miro) desde el cierre de Jamboard (31/12/2024) | Coedición en todos los planes; Gemini desde Standard [verificado: https://workspace.google.com/pricing — 2026-12-03]; [verificado: https://support.google.com/jamboard/answer/14084927 — 2026-12-03] | Starter 7; Standard 14; Plus 22 |
| **Slack** | Huddles con canvas en paralelo; huddle notes con IA. Sin pizarra nativa [conocimiento del modelo — verificar] | Huddles grupales y canvases desde Pro [verificado: https://slack.com/pricing — 2026-12-03] | Pro 8,75; Business+ 15–18 [verificado: https://slack.com/pricing — 2026-12-03] |

- **Qué prueba que existan:** hay demanda de trabajar sobre un artefacto compartido durante la reunión. Zoom usa la pizarra como palanca para vender Business.
- **Qué no prueba:** que se adopten. No hay métricas públicas de uso en ningún competidor, y la Universidad de Minnesota no habilita Zoom Docs [verificado: https://it.umn.edu/services-technologies/how-tos/zoom-use-zoom-notes — 2026-12-03]. Tampoco prueba que el segmento de Teams se cambiaría.
- **Sentimiento sobre Whiteboard** (señal, no hecho): se lo considera "no comparable a Miro", pero la fuente es Miro [verificado: https://miro.com/compare/miro-vs-microsoft-whiteboard — 2026-12-03]. En Capterra tiene 4,4 sobre 1.685 reseñas [verificado: https://www.capterra.com/compare/128955-203470/Miro-vs-Microsoft-Whiteboard — 2026-12-03].

## Alternativas y no consumo

**Integraciones de pizarras externas dentro de las plataformas de reunión**

| | Teams | Zoom | Google Meet |
|---|---|---|---|
| **Miro** | App de reunión, se comparte al *stage*; el admin del tenant tiene que habilitarla [verificado (extracto de buscador): https://help.miro.com/hc/articles/4411292563602 — 2026-12-03] | Zoom App; al invitado se le pide instalarla y puede necesitar login [verificado (extracto de buscador): https://miro.com/blog/zoom-whiteboard-with-miro/ — 2026-12-03] | Add-on en Activities; solo funciona en Chrome y Edge [verificado (extracto de buscador): https://help.miro.com/hc/articles/6251039904530 — 2026-12-03] |
| **Mural** | Share-to-stage; doble aprobación, del admin de Microsoft y del admin de Mural [verificado: https://mural.co/blog/mural-app-for-microsoft-teams — 2026-12-03] | Zoom App "sin login" para asistentes, en planes Business y Enterprise [verificado (extracto de buscador): https://mural.co/integrations/zoom — 2026-12-03] | unknown |
| **FigJam** | unknown | Hay que tener la app de Figma; sin ella el participante solo ve un *screen share* [verificado: https://help.figma.com/hc/en-us/articles/17720082601751 — 2026-12-03] | Activities → Figma [verificado: https://help.figma.com/hc/en-us/articles/16921722048151 — 2026-12-03] |
| **Loop** | Notas de reunión. "External attendees won't be able to access or edit meeting notes" [verificado: https://support.microsoft.com/topic/3eadf032-0ef8-4d60-9e21-0691d317d103 — 2026-12-03] | no aplica | no aplica |

**Edición sin cuenta.** Los tres proveedores la ofrecen:
- Miro: *Guest Editors* con "Anyone with the link → Can edit" [verificado: https://community.miro.com/ask-the-community-45/easier-way-to-give-people-in-my-ms-team-edit-access-to-a-board-embedded-in-our-ms-team-team-2996 — 2026-12-03].
- Mural: *visitor links* [verificado: https://learning.mural.co/lessons/manage-who-can-share-content — 2026-12-03].
- FigJam: *open sessions* de 24 h, que el admin puede desactivar [verificado: https://help.figma.com/hc/articles/5726756336791 — 2026-12-03].

Si los tenants enterprise suelen tener el acceso anónimo desactivado: unknown.

**Fricciones documentadas**
- Miro exigió login o verificación de email a los visitantes con link del 16 al 30/11/2026. Lo reconoció como *known issue* [verificado: https://community.miro.com/ask-the-community-45/known-issue-visitor-access-to-board-without-creating-an-account-16219 — 2026-12-03].
- Un tablero de Miro en Microsoft Teams Rooms no es interactivo, ni siquiera con pantalla táctil [verificado: https://community.miro.com/ask-the-community-45/interactive-miro-on-microsoft-teams-rooms-mtr-with-touchscreen-front-of-room-display-15608 — 2026-12-03].
- Notas de reunión con externos: un invitado no ve las notas durante la reunión y la comunidad lo llama "a current limitation" [verificado: https://techcommunity.microsoft.com/discussions/microsoftteams/issues-with-meeting-notes-when-externals-in-group/4418569 — 2026-12-03].
- Whiteboard con externos: el *workaround* que se repite es exportar la pizarra a Miro. Hay usuarios que dicen que más del 50% de sus reuniones tiene externos [verificado (extracto de buscador): https://techcommunity.microsoft.com/t5/microsoft-teams/whiteboard-with-external-participants/m-p/3093448 — 2026-12-03]. Es sentimiento, no hecho.

**Qué se hace hoy sin pizarra**
- Lo que recomiendan los practicantes: un spreadsheet o slides compartidos, el chat de la llamada como canal para los que hablan poco, un Google Doc como alternativa a Miro o Mural, y *brainwriting* [verificado (extracto de buscador): https://zapier.com/blog/remote-brainstorming/ — 2026-12-03].
- Patrón típico: una persona comparte pantalla y escribe por todos, y las notas se mandan después [conocimiento del modelo — verificar].

## Pricing y modelos de negocio

| Herramienta | Gratis | Nivel medio | Nivel alto | Fuente |
|---|---|---|---|---|
| Miro | 0 | Starter 8 (anual) | Business 20 (anual) | [verificado: https://miro.com/pricing/ — 2026-12-03] |
| Mural | 0 | Team+ 9,99 (anual) | Business 17,99 (anual) | [verificado: https://www.mural.co/pricing — 2026-12-03] |
| FigJam (asiento Collab) | Starter | Professional 3 | Organization/Enterprise 5 | [verificado: https://www.figma.com/pricing/ — 2026-12-03] |
| Lucidspark | 0 | Individual ~9 | Team ~10 | baja fiabilidad (Capterra); la página oficial no cargó |
| Notion | 0 | Plus 10 | Business 20 | [verificado: https://www.notion.com/pricing — 2026-12-03] (no aclara si es anual o mensual) |
| Microsoft Loop | incluido en M365 | sin costo extra (Business Standard y Premium, E3) | IA solo con Copilot | [verificado: https://support.microsoft.com/office/loop-access-via-microsoft-365-subscriptions-92915461-4b14-49a4-9cd4-d1c259292afa — 2026-12-03] |

**Frente a los USD 8 de Max**
- Es igual a Miro Starter, menos de la mitad de Miro o Mural Business, y más que un asiento de FigJam.
- El modelo es distinto: un upgrade de tier se cobra a toda la base de usuarios, mientras que Miro y FigJam permiten comprar asientos solo para quienes facilitan. Los participantes entran gratis o como invitados. En una cuenta de 1.800 licencias, como la de Martín, el upgrade cuesta ~USD 173.000 al año. Con 50 asientos de Miro Business serían ~USD 12.000.

## Posicionamiento

- **Espacio saturado:** coedición de documentos y notas dentro de la reunión, incluida en el plan base de todos.
- **Upsell actual:** IA durante la reunión. En la nota viva con IA, Microsoft es el más caro (Copilot de 21–30, o Premium de 10 para el recap), frente a Zoom, que la incluye en los planes pagos, y Google, que la incluye desde Standard.
- **Espacio vacío:** una pizarra de nivel Miro, nativa en la reunión y que funcione igual con participantes externos. Google la abandonó y la delegó en socios; la de Microsoft tiene fama de quedarse corta.

## Tendencias y tamaño de mercado

- **Shadow IT:** el gasto en shadow IT se duplicó. Es ~4% del gasto SaaS pero 34% de las aplicaciones. El gasto SaaS crece 8% interanual [verificado: https://zylo.com/news/2026-saas-management-index — 2026-12-03]. Es una fuente de proveedor.
- **Consolidación:** la cantidad de apps por empresa bajó de 130 (2022) a 106 y en 2026 volvió a subir a 118 por la IA. Las organizaciones que consolidan apps redundantes bajaron de 33% a 26% [verificado: https://www.bettercloud.com/monitor/the-2026-state-of-saas-report/ — 2026-12-03]. La consolidación no es una tendencia firme.
- **CIO 2026:** más de 57% debe subir la productividad y 52% debe recortar costos [verificado: https://www.gartner.com/en/chief-information-officer/research/cio-agenda-resource-center — 2026-12-03].
- **Qué impulsa Teams Premium:** webinars, marca, seguridad de reunión, traducción y recap con IA, que se solapa con Copilot [verificado: https://www.techtarget.com/enterprise-software/tip/Comparing-Microsoft-Teams-Premium-vs-Copilot-in-Teams — 2026-12-03]. La colaboración no aparece como motivo.
- **Tamaño de mercado:** las pizarras colaborativas son un mercado de pocos miles de millones de USD que crece entre ~12% y 21% anual. Fiabilidad baja: son informes comerciales con metodología opaca [verificado: https://marketresearch.com/Global-Industry-Analysts-v1039/Collaborative-Whiteboard-Software-40837071 — 2026-12-03]. Lo único que tomamos es la dirección: mercado mediano y en crecimiento.

## Estudios sobre participación y seguimiento

| Estudio | Muestra | Patrocinio | Hallazgo |
|---|---|---|---|
| Microsoft Work Trend Index 2023 | 31.000 en 31 mercados | Microsoft | 58% dice que el brainstorming virtual es difícil; 55% que los próximos pasos no quedan claros; 56% que cuesta resumir [verificado: https://www.microsoft.com/en-us/worklab/work-trend-index/will-ai-fix-work — 2026-12-03] |
| Microsoft Work Trend Index 2022 | ~31.000 | Microsoft | 43% de los remotos no se siente incluido en las reuniones [verificado (extracto de buscador): https://blogs.microsoft.com/blog/2022/03/16/great-expectations-a-roadmap-for-making-hybrid-work-work/ — 2026-12-03] |
| HBR 2022 (Murty et al.) | 137 usuarios, 3 empresas Fortune 500 | independiente | ~1.200 cambios de app por día; ~4 h por semana para reorientarse [verificado (extracto de buscador): https://store.hbr.org/product/how-much-time-and-energy-do-we-waste-toggling-between-applications/H0777V — 2026-12-03] |
| Houtti et al., CSCW 2023 | 22 entrevistas | académico | Las funciones de videollamada concentran el control en quien lidera y pueden agravar sesgos de participación [verificado: https://arxiv.org/abs/2212.00849 — 2026-12-03] |
| Calendly 2024 | 1.244 (EE. UU. y Reino Unido) | Calendly | 40% no recibe notas ni action items [verificado (extracto de buscador): https://calendly.com/resources/guides/2024-state-of-meetings-report.html — 2026-12-03] |
| RCT de Copilot 2024 | 6.317 empleados en 58 clientes | Microsoft | En una empresa, 16% menos tiempo en reuniones; en otra, 12% más de salidas anticipadas, atribuidas a que las notas las da la IA [verificado: https://microsoft.com/en-us/worklab/ai-data-drop-3-key-insights-from-real-world-research-on-ai-usage — 2026-12-03] |

No encontramos ningún estudio que compare la participación dentro de la herramienta de reunión con la de una pizarra externa.

## Impacto en creencias

Las creencias #2 y #4 son las que la agenda del brief asignó a esta corrida; van primero.

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| #2 [opportunity: colaboracion-en-vivo-reuniones] [viability] "Colaboración" en las renovaciones es motivo de compra de Max | contradice (débil) | La coedición está en el plan base de Meet, Zoom y Slack, y Microsoft ya incluye Whiteboard y Loop. Los upgrades de M365 y de Teams Premium se venden con IA y seguridad. Ninguna fuente cita la colaboración como motivo de upgrade [verificado: microsoft.com licensing news, techtarget — 2026-12-03]. Es evidencia de mercado, no de los decisores de IT de Teams: sube la prioridad de las conversaciones con IT. |
| #4 [opportunity: colaboracion-en-vivo-reuniones] [value] Salir a una herramienta externa cuesta participación, y el conductor pasa a mano lo decidido | apoya en parte, con matices | Apoyan: las fricciones de acceso documentadas (aprobación de IT, apps, el muro de registro de Miro), que Loop y Facilitator excluyan a los externos, el 58% de brainstorming difícil y el 56% que cuesta resumir (WTI 2023), y el 40% sin notas (Calendly). Matizan: los proveedores ofrecen edición sin cuenta, el chat ya funciona como canal de baja barrera, la IA de recap ataca la transcripción, y la participación también depende de lo social (CSCW 2023). No hay ningún dato directo de participación. |
| #3 [product] [viability] IT pagaría los USD 8 de Max si viera un dolor visible | no concluyente | A favor: el precedente de Teams Premium a USD 10 por funciones de reunión. En contra: el upgrade se cobra a toda la base, frente a los asientos solo para facilitadores de Miro o FigJam (USD 3–20), y el comprador está acostumbrado a que la colaboración venga incluida. |
| #1 [product] [value] Salen a Miro, Docs o Notion porque Teams no tiene un buen espacio en vivo | apoya (débil) | Whiteboard tiene fama de quedarse corto frente a Miro (fuente sesgada) y el *workaround* con externos es exportar a Miro. Nada explica por qué salen: si por la herramienta o porque el contenido ya vive ahí. |
| #5 [product] [value] "Pagamos por funciones que no usamos" = funciones no descubiertas | no dice nada | — |
| #6 [product] [value] 37% con Slack o Google Chat = insatisfacción | no dice nada | El shadow IT crece (Zylo), pero no dice nada sobre los motivos. |

## Qué sigue necesitando research primario

**Encuesta** (cuánto, con qué frecuencia):
- Qué proporción de las reuniones del segmento tiene participantes externos.
- Cuántos participantes no abren o no editan el enlace externo.
- Cuánto tiempo dedica el conductor a pasar decisiones después de la reunión.
- Cuántos ya usan Copilot o Facilitator. (#4)

**Entrevistas con conductores** (por qué, qué hacen hoy):
- Por qué salen a Miro o Docs: la herramienta, el contenido previo o la norma del equipo. (#1)
- Qué pasa con los externos.
- Si el recap con IA les resuelve el seguimiento. (#4)

**Conversaciones con decisores de IT de cuentas de 100+ licencias:**
- Si la colaboración pesa en la decisión de tier frente a la IA y la seguridad. (#2)
- Cuánto gastan hoy en Miro, Mural o FigJam y si eliminarían ese gasto con colaboración dentro de la suite. (#2, #3)
- Cómo tienen configurado el acceso anónimo y las apps de terceros en reuniones.

**Datos internos del caso:**
- Contar las menciones de "colaboración" en el CRM. (#2)
- Separar la actividad de los participantes en reuniones con y sin externos. (#4)
