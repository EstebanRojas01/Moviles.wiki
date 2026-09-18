# MS7. Propuesta de valor Smart/CAS y prototipo nativo UI/UX

**Proyecto:** UniEat<br>
**Curso:** ISIS-3510<br>
**Tamaño del equipo:** 5 integrantes<br>
**Vistas requeridas:** 2 × 5 = **10 vistas**<br>
**Nivel del prototipo:** alta fidelidad, orientado a una aplicación móvil nativa

## Contenido

1. [Propuesta de valor complementada](#1-propuesta-de-valor-complementada)
2. [¿Cómo generan valor las características Smart?](#2-cómo-generan-valor-las-características-smart)
3. [¿Cómo generan valor las características CAS?](#3-cómo-generan-valor-las-características-cas)
4. [Sistema UI/UX aplicado](#4-sistema-uiux-aplicado)
5. [Prototipo nativo y navegación](#5-prototipo-nativo-y-navegación)
6. [Diez vistas requeridas](#6-diez-vistas-requeridas)
7. [Trazabilidad entre vistas, PAS y valor](#7-trazabilidad-entre-vistas-pas-y-valor)
8. [Lista de verificación y referencias](#8-lista-de-verificación-y-referencias)

---

## 1. Propuesta de valor complementada

UniEat es un *daily menu feed* para la comunidad de la Universidad de los Andes. Permite encontrar, comparar y decidir dónde almorzar usando información vigente sobre menú, precio, restricciones alimentarias, ubicación y tiempo de espera.

### Valor para estudiantes

UniEat reduce el costo de buscar información dispersa y el riesgo de caminar hasta un establecimiento que ya no tiene el menú esperado. En una sola experiencia el estudiante puede:

- comparar únicamente opciones compatibles con su presupuesto, tiempo disponible y dieta;
- conocer qué información es exacta, cuál es estimada y cuál todavía no tiene evidencia suficiente;
- ver la distancia aproximada y el contexto del establecimiento antes de desplazarse;
- recibir una recomendación cuando no quiere revisar todas las alternativas;
- conservar información útil y claramente fechada cuando pierde la conexión.

### Valor para establecimientos

UniEat ofrece a los negocios un canal directo y liviano para publicar el menú del día, informar disponibilidad y recibir señales de interés de los estudiantes. El establecimiento puede:

- publicar precio, platos, horario y métodos de pago en un único formulario;
- actualizar o cerrar una publicación sin rehacerla desde cero;
- detectar cambios reportados por la comunidad y revisar la información;
- observar métricas de interacción y demanda potencial, identificadas expresamente como métricas de la plataforma y no como ventas confirmadas.

### Diferenciación

La propuesta no consiste únicamente en listar restaurantes. UniEat combina:

1. **Vigencia:** cada menú tiene fecha, horario y estado de disponibilidad.
2. **Información estructurada:** precio, dieta, pago, distancia y fila se presentan con el mismo lenguaje visual.
3. **Apoyo a la decisión:** el sistema filtra, ordena y recomienda según restricciones explícitas.
4. **Estimaciones transparentes:** se muestra la evidencia y el nivel de confianza; no se inventan valores cuando faltan datos.
5. **Contexto:** la interfaz cambia según hora, ubicación aproximada, conectividad y rol.
6. **Ciclo de retroalimentación:** estudiantes reportan cambios y los establecimientos observan interés y rendimiento.

Esta formulación complementa la [propuesta de valor y el sistema UI/UX definidos en MS6](../wiki/MS6), y materializa las decisiones del [Sprint 1](../wiki/Sprint-1).

---

## 2. ¿Cómo generan valor las características Smart?

Una característica Smart no se limita a mostrar datos: los procesa y produce un juicio útil para decidir. En UniEat ese valor se expresa así:

| Característica Smart | Datos que procesa | Juicio producido | Valor concreto |
|---|---|---|---|
| Feed compatible y ordenado | Presupuesto, dieta, tiempo disponible, método de pago, distancia y vigencia | Qué opciones cumplen las restricciones y cuál conviene mostrar primero | Reduce opciones irrelevantes y acelera la decisión de almuerzo |
| Estimación de fila | Reportes recientes, cantidad de observaciones, antigüedad y tendencia | Tiempo aproximado de espera y nivel de evidencia | Permite saber si alcanzar a comprar y regresar a clase |
| Indicador de exactitud | Coincidencia entre publicación, reportes y confirmaciones recientes | Porcentaje o estado de confiabilidad | Evita tratar toda la información como igualmente segura |
| Vigencia automática | Hora de publicación, horario de servicio y estado reportado | Menú activo, próximo a vencer o vencido | Evita decidir con información del día o periodo equivocado |
| **Elige por mí** | Filtros activos y conjunto de opciones válidas | Recomendación explicable dentro de las restricciones | Reduce la carga cognitiva sin ignorar preferencias del usuario |
| Resumen de rendimiento | Vistas, guardados, aperturas de ubicación, reportes y periodo | Señales de interés y comportamiento, no ventas | Ayuda al establecimiento a mejorar oferta y horario sin presentar inferencias como hechos |

### Reglas de transparencia Smart

- La recomendación conserva visibles los filtros que la originaron.
- Cada estimación de fila indica su antigüedad y no se presenta como tiempo exacto.
- Con menos de tres reportes recientes, la aplicación muestra **“Sin evidencia suficiente”** en lugar de una cifra.
- Las métricas del negocio explican su definición y periodo.
- Un reporte comunitario queda pendiente de verificación; no cambia silenciosamente la publicación oficial.

---

## 3. ¿Cómo generan valor las características CAS?

CAS (*Context-Aware System*) significa que la aplicación adapta su comportamiento al contexto disponible sin exigir que el usuario vuelva a introducirlo en cada pantalla.

| Contexto detectado o conservado | Adaptación de la experiencia | Valor generado |
|---|---|---|
| Hora actual | Destaca menús vigentes, calcula el tiempo restante y desactiva publicaciones vencidas | Reduce falsos positivos y decisiones tardías |
| Ubicación aproximada en el campus | Ordena por cercanía y presenta referencias de recorrido | Disminuye tiempo y esfuerzo de desplazamiento |
| Estado de conectividad | Activa una vista fuera de línea con datos guardados y hora de caché | Mantiene utilidad con conectividad inestable sin ocultar la antigüedad de la información |
| Actividad comunitaria reciente | Ajusta el estado de fila o solicita más evidencia | Hace que la información operativa responda a la situación actual |
| Restricciones activas | Mantiene presupuesto, dieta, tiempo y pago al volver al feed | Evita configuración repetitiva y conserva la intención del usuario |
| Rol del usuario | Muestra navegación y acciones de estudiante o establecimiento | Reduce ruido y ofrece herramientas relevantes para cada actor |

Las funciones Smart y CAS se necesitan mutuamente: el contexto aporta señales actuales y el componente Smart las combina para producir una decisión explicable. Sin CAS, la recomendación sería genérica; sin procesamiento Smart, el contexto sería solo una colección de datos sin criterio.

---

## 4. Sistema UI/UX aplicado

### 4.1 Dirección visual

Se aplicó un estilo **Flat Design / Bold Pop**: superficies planas, alto contraste, bordes negros sólidos y etiquetas tipo *sticker*. La estética es energética y universitaria, pero mantiene jerarquía, legibilidad y consistencia.

### 4.2 Paleta de color

| Color | Hex | Uso | Razón |
|---|---|---|---|
| Amarillo principal | `#FFE500` | Marca, acciones principales, navegación activa | Alta visibilidad y asociación con energía y rapidez |
| Cian | `#19D3E8` | Información, resultados Smart y estados neutrales | Diferencia recomendaciones e información contextual |
| Verde | `#8BE000` | Disponible, compatible, abierto y confirmaciones | Comunica éxito y disponibilidad de forma inmediata |
| Coral | `#FF5A36` | Alertas, vencimiento y acciones críticas | Llama la atención sin depender únicamente de texto |
| Negro carbón | `#121212` | Texto, iconos y bordes | Maximiza contraste y define el lenguaje gráfico |
| Crema | `#F5F0E6` | Fondo general | Reduce fatiga frente a un blanco puro y da calidez |
| Blanco | `#FFFFFF` | Tarjetas y campos | Separa contenido y mejora el escaneo |

El color nunca es el único indicador de estado: se acompaña con texto, icono o etiqueta.

### 4.3 Tipografía

- **Familia:** Quicksand, por su construcción geométrica, legible y cercana.
- **Títulos:** peso 700, usados para nombres de pantalla y establecimiento.
- **Cuerpo:** peso 500, usado en descripciones y ayudas.
- **Etiquetas y botones:** peso 700, texto breve y de alto contraste.
- La jerarquía evita bloques largos y prioriza precio, distancia, fila y disponibilidad.

### 4.4 Iconografía, imágenes e ilustraciones

- Iconos de contorno consistente para ubicación, tiempo, pago, filtros, reportes y navegación.
- Fotografías de comida como evidencia y reconocimiento del menú, no como decoración aislada.
- Mini mapa en el detalle para relacionar el establecimiento con el campus.
- Ilustraciones simples en estados vacíos, sin conexión y falta de evidencia.
- Los iconos críticos incluyen una etiqueta textual para evitar ambigüedad.

### 4.5 Componentes y accesibilidad

- Marcos Android y navegación inferior persistente en las rutas principales.
- Retícula base de 8 px, bordes de 2 px y radios entre 12 y 16 px.
- Objetivos táctiles mínimos de 44 × 44 px.
- Tarjetas repetibles para restaurantes, platos, métricas y estados.
- Contraste alto entre fondo, texto y acciones.
- Estados de foco, seleccionado, deshabilitado, éxito, alerta y error identificables.
- Lenguaje explícito para distinguir dato exacto, estimación y ausencia de evidencia.

---

## 5. Prototipo nativo y navegación

- **Prototipo editable en Figma:** [UniEat — Mockups MS7](https://www.figma.com/design/0VsQS1ANMi4KKSgjtwQ1pU/UniEat---Mockups-MS7)
- **Proyecto fuente en Stitch:** [UniEat — MS7](https://stitch.withgoogle.com/projects/3845580341774457331)

### Patrones de navegación

- **Barra inferior:** acceso estable a *Hoy*, *Elige por mí* y *Publicar*.
- **Filtros:** pantalla dedicada; al aplicar, vuelve al feed y conserva los criterios.
- **Detalle:** navegación de avance desde una tarjeta y retorno predecible al feed.
- **Reporte:** hoja inferior contextual para no abandonar el detalle del menú.
- **Retroalimentación:** mensajes breves de confirmación después de publicar o reportar.
- **Variantes de estado:** sin conexión, sin publicación y sin evidencia usan la misma estructura visual para conservar orientación.

```mermaid
flowchart TD
    A[01 Hoy - Menús] --> B[02 Filtros]
    B -->|Aplicar filtros| A
    A --> C[03 Detalle de menú]
    C --> D[06 Reportar un cambio]
    A --> E[04 Elige por mí]
    E --> C
    A --> F[08 Sin menú publicado]
    C --> G[09 Espera sin evidencia]
    A --> H[07 Sin conexión]
    I[05 Publicar menú] --> J[10 Rendimiento del negocio]
```

---

## 6. Diez vistas requeridas

### Juan Esteban Rojas Castañeda

#### Vista 1 — Hoy: feed de menús

<img src="assets/ms7/01-hoy-menus.png" width="360" alt="Feed Hoy de UniEat con presupuesto, filtros y tarjetas de restaurantes">

**Aspectos aplicados:** jerarquía visual, presupuesto visible, filtros rápidos, tarjetas comparables, estados de fila, etiquetas de campus y navegación inferior.<br>
**Valor demostrado:** concentra las alternativas vigentes y permite compararlas sin abrir cada establecimiento.

#### Vista 2 — Filtros de búsqueda

<img src="assets/ms7/02-filtros.png" width="360" alt="Pantalla de filtros por presupuesto, tiempo, dieta y forma de pago">

**Aspectos aplicados:** controles agrupados, selección persistente, valores directos, llamada a la acción con número de resultados y opción de restablecer.<br>
**Valor demostrado:** convierte restricciones personales en un conjunto de opciones compatibles.

### Camilo Andres Molina Plata

#### Vista 3 — Detalle del menú

<img src="assets/ms7/03-detalle-menu.png" width="360" alt="Detalle de establecimiento con mapa, platos, precio, fila y exactitud">

**Aspectos aplicados:** mini mapa, resumen de contexto, precio, platos, horario, métodos de pago, exactitud y acción de reporte.<br>
**Valor demostrado:** reúne la evidencia necesaria antes de desplazarse o comprar.

#### Vista 4 — Elige por mí

<img src="assets/ms7/04-elige-por-mi.png" width="360" alt="Recomendación Elige por mí basada en filtros activos">

**Aspectos aplicados:** recomendación destacada, filtros visibles, explicación breve, acceso al detalle y acción para volver a elegir.<br>
**Valor demostrado:** reduce la carga cognitiva sin romper las restricciones del estudiante.

### Kevin David Alvarez Romero

#### Vista 5 — Publicar menú

<img src="assets/ms7/05-publicar-menu.png" width="360" alt="Formulario para que un establecimiento publique el menú del día">

**Aspectos aplicados:** formulario en una sola vista, campos estructurados, jerarquía clara, retroalimentación y acción primaria inequívoca.<br>
**Valor demostrado:** disminuye el esfuerzo para mantener la oferta del día actualizada.

#### Vista 6 — Reportar un cambio

<img src="assets/ms7/06-reportar-cambio.png" width="360" alt="Hoja inferior para reportar cambios en disponibilidad, precio o fila">

**Aspectos aplicados:** hoja inferior contextual, opciones mutuamente comprensibles, comentario opcional, cierre seguro y confirmación.<br>
**Valor demostrado:** captura evidencia comunitaria sin reemplazar automáticamente la publicación oficial.

### Juan Jose Murillo Aristizabal

#### Vista 7 — Sin conexión

<img src="assets/ms7/07-sin-conexion.png" width="360" alt="Feed fuera de línea con datos guardados y antigüedad visible">

**Aspectos aplicados:** aviso persistente, fecha de caché, tarjetas atenuadas, reintento y navegación conservada.<br>
**Valor demostrado:** mantiene utilidad durante fallas de red y comunica con honestidad la antigüedad de los datos.

#### Vista 8 — Sin menú publicado

<img src="assets/ms7/08-sin-menu.png" width="360" alt="Estado vacío cuando un establecimiento no publicó menú">

**Aspectos aplicados:** ilustración útil, mensaje específico, explicación, alternativas cercanas y regreso al feed.<br>
**Valor demostrado:** evita un callejón sin salida y diferencia un negocio abierto de un menú no publicado.

### Samuel David Rozen Mogollon

#### Vista 9 — Espera sin evidencia suficiente

<img src="assets/ms7/09-espera-sin-evidencia.png" width="360" alt="Estado de tiempo de espera sin evidencia comunitaria suficiente">

**Aspectos aplicados:** estado desconocido explícito, umbral de reportes, acción para aportar evidencia y contexto del menú.<br>
**Valor demostrado:** evita presentar precisión falsa cuando todavía no existen suficientes datos.

#### Vista 10 — Rendimiento del negocio

<img src="assets/ms7/10-rendimiento.png" width="360" alt="Panel de rendimiento para el establecimiento con métricas de interacción">

**Aspectos aplicados:** periodo visible, tarjetas de métricas, gráfico simple, definiciones y acceso a publicación.<br>
**Valor demostrado:** ofrece señales de interés accionables sin confundir interacciones con ventas reales.

---

## 7. Trazabilidad entre vistas, PAS y valor

| Vista | PAS relacionados | Aporte Smart | Aporte CAS |
|---|---|---|---|
| 01. Hoy | PAS-05, PAS-06, PAS-07 | Filtrado, orden y estimación de fila | Hora, ubicación y restricciones activas |
| 02. Filtros | PAS-05, PAS-07, PAS-10 | Calcula el conjunto compatible | Conserva presupuesto, dieta, tiempo y pago |
| 03. Detalle | PAS-01, PAS-03, PAS-06, PAS-08 | Exactitud y espera estimada | Ubicación, vigencia y frescura |
| 04. Elige por mí | PAS-05 | Recomienda entre opciones válidas | Usa filtros y candidatos disponibles en el momento |
| 05. Publicar | PAS-02, PAS-07 | Estructura y valida los campos | Se adapta al rol del establecimiento y periodo actual |
| 06. Reportar | PAS-01 | Agrega señales para posteriores estimaciones | Asocia reporte con publicación y hora actuales |
| 07. Sin conexión | PAS-09 | Selecciona contenido guardado seguro | Responde al estado de red y muestra edad de caché |
| 08. Sin menú | PAS-02 | Propone alternativas en vez de inventar oferta | Distingue apertura del negocio y publicación del día |
| 09. Sin evidencia | PAS-06, PAS-08 | Rechaza una estimación no sustentada | Considera cantidad y frescura de reportes |
| 10. Rendimiento | PAS-04 | Resume señales de interacción y demanda | Usa rol y ventana temporal seleccionada |

---

## 8. Lista de verificación y referencias

### Lista de verificación del entregable

- [x] La propuesta de valor fue complementada.
- [x] Se explica cómo las características Smart generan valor.
- [x] Se explica cómo las características CAS generan valor.
- [x] Se define y justifica la paleta de color.
- [x] Se documentan tipografía, iconos, imágenes e ilustraciones.
- [x] Se describen los patrones de navegación.
- [x] El prototipo corresponde a una aplicación móvil nativa de alta fidelidad.
- [x] Se incluyen exactamente 10 vistas: dos por cada uno de los cinco integrantes.
- [x] Las vistas se publican como imágenes estáticas visibles directamente en la wiki.
- [x] Se incluye trazabilidad entre el diseño, los PAS y la generación de valor.

### Referencias internas

- [MS2 — Entrevistas, situaciones y journey maps](../wiki/MS2)
- [MS3 — Brainstorming, personas y mapas de empatía](../wiki/MS3)
- [MS4 — PAS, Context Canvas, business questions y VD Map](../wiki/MS4)
- [MS6 — Propuesta de valor y sistema UI/UX](../wiki/MS6)
- [Sprint 1 — Contexto, solución y escenarios](../wiki/Sprint-1)
- [WCAG 2.2 — Contrast and target size](https://www.w3.org/TR/WCAG22/)
