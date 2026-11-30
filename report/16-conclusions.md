# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

1. **Sobre el Problem Statement:** El needfinding (2.2.3) respalda el problema planteado: los entrevistados gestionan su información con Excel (100% en Producción y 67% en QA/QC), Word, papel y WhatsApp (100% en ambos segmentos). En la validación (5.3.2), los seis entrevistados ejecutaron los flujos que se les asignaron —consulta de documentos, desviaciones, CAPA y liberación de lotes en QA/QC; órdenes, lotes, materias primas e IoT en Producción—, lo que respalda que la plataforma reúne en un solo lugar lo que hoy está disperso. El criterio de éxito del 80% de consultas resueltas en la plataforma solo puede medirse en los seis meses posteriores al lanzamiento, por lo que aún no se comprueba.
2. **Assumptions frente al comportamiento real:** De usuario, se confirmó que QA/QC es usuario principal (Julia, Mariana y Domingo ejecutaron los flujos QA-2 y QA-3, y los tres consideraron que la plataforma puede ser una buena opción para su área) y que Producción valora la comunicación rápida con el área de calidad (Alberto y Mariela destacaron el chat integrado). Se confirmó parcialmente que Producción necesita una vista consolidada del lote: el entrevistado la usó, pero indicó que el detalle del lote carece de información clave. De negocio (precio de US$ 199 a 599, urgencia por DIGEMID, decisión de compra del jefe de QA, ThingsBoard), las sesiones no incluyeron preguntas para contrastarlos; solo Jorge manifestó intención de adoptar la plataforma.
3. **Hypothesis Statements:** Ninguna hipótesis puede darse por confirmada con seis sesiones sin medición de tiempos ni de uso real.
    - H1 (−50% de búsqueda): parcial. Julia, Mariana y Domingo recorrieron el repositorio de documentos y sus versiones vigentes, y Julia, el flujo de aprobación; no se midió el tiempo.
    - H2 (−40% de liberación y trazabilidad): parcial. Los tres entrevistados de Producción consultaron lotes; uno señaló que su detalle es insuficiente (problema #5). En QA/QC, Mariana y Domingo revisaron la trazabilidad de un lote y su liberación con firma electrónica (QA-6), y pidieron más orientación para ese proceso (#11) y un PDF con el historial completo del lote (#14); no se midió el tiempo.
    - H3 (90% de desviaciones cerradas con causa raíz y CAPA): parcial. Julia, Mariana y Domingo revisaron una desviación y el seguimiento de sus acciones CAPA; se pidió un formulario guiado para registrar acciones preventivas (#10); el cierre a tiempo no es medible aún.
    - H4 (−80% del tiempo de auditoría): no comprobada; ninguna sesión generó paquetes de evidencia. Solo hay indicios: se pidió especificar los límites al reportar o generar documentos (#7) y exportar en un solo PDF el historial de un lote para las auditorías (#14).
    - H5 (uso diario ≥ 70%): no medible aún; Jorge la consideró muy útil para su trabajo diario.
    - H6 (cero errores de transcripción con IoT): no medible aún; Mariela y Jorge revisaron el resumen IoT, los equipos y las incidencias.
    - H7 (−40% de espera en aprobaciones): no comprobada; el chat valorado mejora la comunicación, pero las solicitudes de aprobación no se probaron, y Domingo pidió avisos por correo para las firmas urgentes (#13).
    - H8 (100% de auditorías sin observaciones críticas): no comprobable hasta contar con auditorías reales; solo se observó el flujo de aprobación con firma en QA-2.
4. **Criterios de éxito (Lean UX) y heurísticas:** Los seis entrevistados ejecutaron los flujos asignados. En 5.3.3 se registraron catorce problemas: uno de severidad 3 (la primera petición al API puede tardar cerca de un minuto por el plan gratuito de Render), trece de severidad 2 y ninguno de severidad 4. El problema #3 (Scalar con `http://` y versión 1.0.0) ya se corrigió en la TB2. Los criterios numéricos del Problem Statement (80%, 50%, 80% y 10 laboratorios) corresponden a los seis meses posteriores al lanzamiento y no se midieron. La muestra de seis sesiones es pequeña, así que estos resultados son formativos.
5. **Producto final:** Se entregó el Website (GitHub Pages) y la Web Application (Firebase Hosting), conectada a los RESTful Web Services desplegados en Render, con seis bounded contexts.

### Recomendaciones

1. **Roadmap · corto plazo:** Corregir el problema de severidad 3 (mostrar Conectando con DoofPlus y usar un plan que no suspenda el servicio) y los de severidad 2 (idioma según el navegador, saturación en Producción, detalle del lote, agrupación de resultados, límites en formularios, proveedores registrados, guías para usuarios nuevos, avisos de firmas urgentes y exportación del historial del lote).
2. **Roadmap · mediano plazo:** Validar con usuarios las tareas que ninguna sesión ejecutó (invitar usuarios y gestionar la suscripción) y ampliar las sesiones QA/QC. Medir tiempos en esas pruebas para poder contrastar H1, H2, H4 y H7. Dado que WhatsApp es el canal de comunicación del 100% de los entrevistados, evaluar el envío de avisos por ese canal además del correo.
3. **Modelo de negocio:** Contrastar con laboratorios reales el rango de precios (US$ 199 a 599) y quién decide la compra, y hacer pilotos con 2 o 3 laboratorios para medir los criterios de éxito de seis meses.

## Video About-The-Team

### Resumen del video

El video About-The-Team presenta una síntesis del proceso de trabajo desarrollado por el equipo a lo largo del proyecto. Combina imágenes y video de sesiones reales de trabajo con una narración en voz en off que guía al espectador por las etapas principales: la organización del equipo, la distribución de roles, el desarrollo de las actividades y los resultados obtenidos. De este modo muestra la dinámica colaborativa y la manera en que se abordaron los desafíos del proyecto.

Además, el video incluye el testimonio ante cámara de cada participante, quien describe las actividades que realizó, el logro de los outcomes planteados y las competencias que desarrolló durante la experiencia. Estos testimonios aportan una mirada personal y complementan la visión global del trabajo en equipo, y muestran el aprendizaje alcanzado de forma individual y colectiva.

**Duración total:** 00:11:36

### Cuadro de video representativo

[![About-The-Team](../assets/img/chapter5/screenshots/about-the-team-sprint-4.jpg)](https://youtu.be/HmIA9O-sa2c)

*Cuadro representativo del video About-The-Team.*

### Pauta de secuencias de contenido

| N.º | Sección / Secuencia                        | Tiempo de inicio (hh:mm:ss) | Descripción breve                                                                                                                                                                                                      |
|:---:|--------------------------------------------|:---------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Introducción / Presentación del equipo     | 00:00:00 | Startup IngesCompanyCC, desarrolladora de Doofplus, empezamos escuchando a los usuarios, haciendo entrevistas, oyendo sus problemas, gracias a esto se pudo hacer el needfinding, para luego pasar a DDD               |
| 2 | Proceso de trabajo del equipo (voz en off) | 00:00:20 | Narración del trabajo del equipo a lo largo del curso, centrada en lo desarrollado en el Sprint 4 y en las correcciones aplicadas después de la revisión del AV2. |
| 3 | Testimonio de Marcelo Angulo               | 00:06:21 | Trabajó en las entrevistas con los segmentos objetivos. Además, se encargó de la programación del bounded context Monitoring. <br> Para el outcome: trabajó comunicandose de forma clara tanto en oral como en escrito |
| 4 | Testimonio de Yhoshua Cobades              | 00:07:15 | Trabajó en los aspectos de Domain Driven Design (Lenguaje Ubicuo), se encargó de los bounded context Quality y Manufacturing. <br> Para el outcome: expuso en el diseño del dominio                                    |
| 5 | Testimonio de Daniel Rojas                    | 00:08:00 | Diseñó la arquitectura C4, diagramas c4, se encargó del bounded context Subscriptions. <br> Para el outcome: se encargó de explicar a sus compañeros sobre el código que implementaba.                                 |
| 6 | Testimonio de Cristina Yarleque            | 00:08:52 | Lideró las especializaciones de los requisitos, se encargó del bounded context Organizations. <br> Para el outcome: contribuyó las metas y tareas de cada sprint.                                                      |
| 7 | Testimonio de Rodolfo Zavaleta             | 00:09:52 | Presentó al equipo, trabajó en la arquitectura del código de la Web Application, se encargó del bounded context Manufacturing y Shared. <br> Para el outcome: expuso el proyecto a un público de negocio.              |
| 8 | Cierre | 00:11:24 | Imagen de despedida con el logo de DoofPlus y la URL del Website (ingescompanycc.github.io/doofplus-website). |

### Enlaces del video

| Plataforma | URL                                                                                                                                                                                                                                                                                                                      | Uso |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----|
| Microsoft Stream | https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241f397_upc_edu_pe/IQB_1iXV6UTVTosKrQUDUKAtATgXyXE7ipCN4pO-MqNxP8A?e=c1qzNF  | Versión publicada |
| YouTube | https://youtu.be/HmIA9O-sa2c |
