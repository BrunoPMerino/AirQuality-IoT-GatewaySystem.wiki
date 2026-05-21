# Sistema IoT de Monitoreo de Calidad del Aire con Gateway, MQTT e Inteligencia Artificial

## Introducción

La calidad del aire en la región de Sabana Centro, Cundinamarca, representa un problema relevante de salud pública debido a la exposición a contaminantes atmosféricos como material particulado fino, gases irritantes y condiciones ambientales que pueden favorecer la acumulación de contaminantes.

Este proyecto propone un sistema IoT de bajo costo para monitorear variables ambientales en tiempo real, generar alertas tempranas in situ y permitir la visualización de los datos tanto de forma local como global. Para ello, se integró un ESP32 como nodo sensor, una Raspberry Pi como Gateway IoT, comunicación MQTT, almacenamiento local en SQLite, visualización en Ubidots e Inteligencia Artificial mediante Gemini API para generar recomendaciones ambientales.

El sistema busca apoyar la toma de decisiones de autoridades locales mediante una solución funcional, escalable y alineada con los principios de Internet de las Cosas.

---

## Problema

Las estaciones oficiales de monitoreo ambiental pueden presentar limitaciones para detectar eventos críticos en zonas específicas, especialmente en microentornos urbanos o periurbanos donde las condiciones cambian rápidamente.

En estos contextos, la falta de monitoreo distribuido, la ausencia de alertas inmediatas y el acceso limitado a información en tiempo real dificultan la detección temprana de situaciones de riesgo. Además, cuando los datos no se almacenan ni se analizan históricamente, se pierde la posibilidad de identificar tendencias o patrones útiles para la toma de decisiones.

Por esta razón, se plantea la necesidad de un sistema IoT que permita medir, analizar, almacenar y visualizar datos ambientales de forma continua, incorporando alertas físicas y recomendaciones inteligentes para apoyar la gestión preventiva de la calidad del aire.

---

## Solución Propuesta

La solución propuesta consiste en un sistema IoT distribuido compuesto por tres niveles principales. El primer nivel corresponde al ESP32, encargado de leer los sensores ambientales, calcular la lógica de fusión, activar alertas físicas y alojar un servidor web embebido para visualización local. El segundo nivel corresponde a la Raspberry Pi, que funciona como Gateway IoT y se encarga de recibir los datos por MQTT, almacenarlos en SQLite, procesarlos localmente, consultar Gemini API y reenviarlos a la nube. El tercer nivel corresponde a Ubidots, donde se visualizan las variables ambientales, el histórico reciente, el índice de riesgo y las recomendaciones generadas por IA.

Esta arquitectura permite separar responsabilidades. El ESP32 se concentra en la adquisición y respuesta inmediata en campo, mientras que la Raspberry Pi asume funciones de gateway, almacenamiento, procesamiento y conexión con servicios externos. Finalmente, Ubidots permite que las autoridades consulten la información desde un tablero global.

El flujo general del sistema es el siguiente: los sensores envían las mediciones al ESP32; el ESP32 calcula el `fusion_score`, activa alertas si es necesario y publica los datos por MQTT hacia la Raspberry Pi; la Raspberry almacena la información en SQLite, consulta Gemini API para generar una recomendación y reenvía los datos procesados hacia Ubidots mediante MQTT.

---

## Evolución del Sistema

### Primer Corte

En la primera fase se desarrolló un sistema embebido orientado al monitoreo ambiental local. El sistema integraba sensores para material particulado, gases, temperatura y humedad, junto con una lógica inicial de fusión de datos y alertas físicas mediante LED, buzzer y LCD.

Esta primera versión permitió validar la lectura de sensores y la activación de alertas locales. Sin embargo, todavía no contaba con conectividad IoT completa, almacenamiento persistente, visualización remota ni integración con una plataforma externa.

---

### Segundo Corte

En el segundo corte, el sistema evolucionó hacia una solución IoT local mediante la incorporación de conectividad WiFi en el ESP32 y un servidor web embebido. Esto permitió visualizar las variables ambientales desde un navegador conectado a la misma red local.

También se incorporó un dashboard local, histórico reciente en memoria, control remoto de alarmas y una organización más clara del software mediante tareas separadas. Esta fase permitió pasar de un sistema embebido aislado a un prototipo IoT funcional dentro de una WLAN.

A pesar de estos avances, el sistema seguía dependiendo principalmente del ESP32. No existía un Gateway IoT independiente, no se almacenaban datos en una base de datos persistente, no había conexión con una plataforma IoT global y todavía no se integraba un módulo de Inteligencia Artificial.

---

### Tercer Corte

En el tercer corte, el sistema se amplió hacia una arquitectura IoT más completa. Se incorporó una Raspberry Pi como Gateway IoT, Mosquitto como broker MQTT local, SQLite como base de datos persistente, Ubidots como plataforma IoT global y Gemini API como módulo de Inteligencia Artificial.

La Raspberry Pi recibe los datos publicados por el ESP32, los guarda en SQLite, consulta el histórico reciente y genera una recomendación mediante Gemini API. Posteriormente, reenvía los datos ambientales, el índice de riesgo y los resultados de IA hacia Ubidots mediante MQTT.

Con esta evolución, el sistema cumple con una arquitectura local-global: mantiene respuesta inmediata en el punto de medición mediante el ESP32 y, al mismo tiempo, permite análisis, almacenamiento y visualización remota mediante la Raspberry Pi y Ubidots.

---

## Calendario de Reuniones y Seguimiento

### Inicio del tercer corte: 6 de mayo

---

### Lunes 6 de mayo – Organización y alcance del tercer corte

**Fecha:** 06/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** definir el alcance del tercer corte y establecer cómo evolucionar el sistema desarrollado en el segundo corte hacia una arquitectura IoT con Gateway, almacenamiento local, plataforma global e Inteligencia Artificial.

**Objetivos completados de sesiones anteriores:** se verificó que el sistema ya contaba con sensores ambientales funcionando, lógica de fusión implementada, servidor web embebido en el ESP32 y alertas físicas mediante LED, buzzer y LCD.

**Actividades realizadas:** el equipo revisó el nuevo enunciado del reto, identificó los requisitos técnicos principales y definió una arquitectura basada en ESP32, Raspberry Pi, Mosquitto, SQLite, Ubidots y Gemini API. También se distribuyeron responsabilidades iniciales por módulo.

**Decisiones tomadas:** se decidió mantener el ESP32 como nodo sensor y servidor local, incorporar la Raspberry Pi como Gateway IoT, usar MQTT como protocolo principal, almacenar datos en SQLite, visualizar la información globalmente en Ubidots e integrar Gemini API para recomendaciones ambientales.

**Objetivos para la próxima sesión:** Bruno Pérez quedó encargado de instalar Raspberry Pi OS, habilitar SSH e instalar Mosquitto. El Integrante 3 quedó encargado de revisar la publicación MQTT desde el ESP32. El Integrante 2 quedó encargado de verificar sensores y actuadores físicos.

**Observaciones:** se concluyó que el tercer corte no reemplaza el trabajo anterior, sino que lo amplía con una capa Gateway, almacenamiento persistente, visualización global e IA.

---

### Miércoles 8 de mayo – Configuración de Raspberry Pi y MQTT local

**Fecha:** 08/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** configurar la Raspberry Pi como Gateway IoT y validar la comunicación MQTT local mediante Mosquitto.

**Objetivos completados de sesiones anteriores:** se completó la instalación de Raspberry Pi OS, se habilitó el acceso por SSH y se verificó que los sensores y actuadores del ESP32 seguían funcionando correctamente. La adaptación del ESP32 para publicación MQTT quedó en proceso.

**Actividades realizadas:** Bruno Pérez instaló Mosquitto en la Raspberry Pi y realizó pruebas con `mosquitto_pub` y `mosquitto_sub`. También se definió el tópico principal `airquality/esp32/data` para el envío de datos ambientales y el tópico `airquality/esp32/control` para comandos hacia el ESP32.

**Decisiones tomadas:** se decidió usar Mosquitto como broker MQTT local y mantener una configuración simple para pruebas académicas. También se acordó documentar que una versión de producción debería incluir autenticación y cifrado.

**Objetivos para la próxima sesión:** Bruno Pérez quedó encargado de crear la base de datos SQLite y el script Python del Gateway. El Integrante 3 quedó encargado de continuar la adaptación del ESP32 para publicar datos en formato JSON. El equipo completo quedó encargado de probar mensajes simulados hacia la Raspberry Pi.

**Observaciones:** la comunicación MQTT local fue validada inicialmente con datos simulados antes de realizar la integración completa con el ESP32.

---

### Viernes 10 de mayo – SQLite y script Gateway

**Fecha:** 10/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** implementar el almacenamiento local en SQLite y desarrollar el script Python encargado de recibir datos MQTT desde el ESP32.

**Objetivos completados de sesiones anteriores:** se validó el acceso SSH a la Raspberry Pi, Mosquitto quedó funcionando como broker local y se confirmó la recepción de mensajes MQTT simulados. La estructura del payload JSON del ESP32 quedó definida.

**Actividades realizadas:** Bruno Pérez creó la carpeta del proyecto en la Raspberry Pi, configuró la base de datos `airquality.db`, creó la tabla `measurements` e instaló un entorno virtual de Python. También se instaló la librería `paho-mqtt` y se desarrolló una primera versión del script `gateway_subscriber.py`.

**Decisiones tomadas:** se decidió usar SQLite como base de datos local persistente, guardar cada medición con fecha y hora, mantener nombres de variables consistentes entre ESP32, SQLite y Ubidots, y usar JSON como formato de intercambio de datos.

**Objetivos para la próxima sesión:** Bruno Pérez quedó encargado de crear la cuenta y dashboard en Ubidots, probar el envío manual por MQTT y validar las variables necesarias para los widgets. El Integrante 3 quedó encargado de continuar con la publicación MQTT desde el ESP32.

**Observaciones:** se identificó que Ubidots trabaja principalmente con variables numéricas, por lo que las recomendaciones textuales de IA se manejarían posteriormente mediante el campo `context`.

---

### Domingo 12 de mayo – Integración con Ubidots

**Fecha:** 12/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** integrar la Raspberry Pi con Ubidots mediante MQTT y crear el dashboard global del sistema.

**Objetivos completados de sesiones anteriores:** la base de datos SQLite quedó creada, el script Gateway recibió y almacenó datos correctamente, y se validó el envío de datos simulados hacia la Raspberry Pi.

**Actividades realizadas:** Bruno Pérez creó el dashboard en Ubidots, configuró el token de autenticación y probó el envío manual de datos mediante `mosquitto_pub`. Posteriormente, se actualizó el script Gateway para reenviar automáticamente los datos recibidos hacia Ubidots. También se crearon widgets para PM2.5, PM10, gas, temperatura, humedad, presión y `fusion_score`.

**Decisiones tomadas:** se decidió usar el dispositivo `air-quality-gateway` en Ubidots, mantener MQTT como protocolo de comunicación entre Raspberry Pi y Ubidots, y evitar que el ESP32 enviara datos directamente a la nube para conservar el rol de la Raspberry como Gateway IoT.

**Objetivos para la próxima sesión:** Bruno Pérez quedó encargado de integrar Gemini API y crear las variables de IA en Ubidots. El equipo completo quedó encargado de probar recomendaciones con datos simulados. El Integrante 4 quedó encargado de revisar la estabilidad visual del dashboard.

**Observaciones:** el principal problema encontrado fue la autenticación MQTT con Ubidots. Se corrigió usando correctamente el token de Ubidots como usuario MQTT.

---

### Martes 14 de mayo – Integración de Gemini API

**Fecha:** 14/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** implementar el módulo de Inteligencia Artificial con Gemini API para generar recomendaciones ambientales y tendencia del riesgo.

**Objetivos completados de sesiones anteriores:** Ubidots quedó integrado correctamente, los widgets principales se actualizaron con datos enviados desde la Raspberry Pi y el script Gateway logró reenviar datos automáticamente hacia la plataforma global.

**Actividades realizadas:** Bruno Pérez instaló la librería `google-genai`, configuró la API Key de Gemini y modificó el script Gateway para consultar la IA con los datos actuales y el histórico reciente almacenado en SQLite. También se configuró el envío de `ai_recommendation_code`, `ai_trend_code` y el texto de recomendación mediante `context` en Ubidots.

**Decisiones tomadas:** se decidió usar Gemini API para generar recomendaciones textuales, guardar esas recomendaciones en SQLite, enviarlas a Ubidots mediante `context` y mantener códigos numéricos para facilitar la visualización en widgets. También se incluyó un mecanismo de respaldo local en caso de que Gemini API no responda.

**Objetivos para la próxima sesión:** el equipo completo quedó encargado de probar el flujo completo con el ESP32 real. El Integrante 3 quedó encargado de verificar el control de alarma por MQTT. El Integrante 4 quedó encargado de recopilar evidencias para la Wiki. Bruno Pérez quedó encargado de ajustar la documentación técnica.

**Observaciones:** se comprobó que la IA puede generar recomendaciones útiles a partir de datos simulados de riesgo normal, advertencia y peligro.

---

### Jueves 16 de mayo – Validación final del sistema

**Fecha:** 16/05/2026

**Participantes:** Bruno Pérez, Integrante 2, Integrante 3 e Integrante 4.

**Objetivo de la sesión:** validar el flujo completo del sistema y reunir evidencias para la documentación y sustentación.

**Objetivos completados de sesiones anteriores:** Gemini API quedó integrada, las variables de IA fueron creadas en Ubidots y las recomendaciones se generaron correctamente con datos simulados. La documentación técnica quedó en proceso de actualización.

**Actividades realizadas:** el equipo probó el flujo ESP32 hacia Raspberry Pi, Raspberry hacia SQLite, Raspberry hacia Gemini API y Raspberry hacia Ubidots. También se revisaron las alertas físicas y se organizaron evidencias del dashboard, base de datos y terminales de prueba.

**Decisiones tomadas:** se decidió mantener la arquitectura actual sin cambios mayores y enfocar la etapa final en estabilidad, documentación, video demostrativo y preparación de la sustentación.

**Objetivos para la próxima sesión:** el equipo completo quedó encargado de grabar el video demostrativo y verificar los anexos del repositorio. Bruno Pérez quedó encargado de finalizar la Wiki. El Integrante 4 quedó encargado de preparar el pitch de 3 minutos.

**Observaciones:** el sistema ya cumple funcionalmente con la arquitectura solicitada. Los últimos esfuerzos se concentran en evidencias, documentación y presentación oral.

---

## Variables Monitoreadas

El sistema mide material particulado PM2.5 y PM10, gases contaminantes estimados mediante MQ135, temperatura, humedad y presión atmosférica. A partir de estas variables, el ESP32 calcula un `fusion_score`, que representa el nivel general de riesgo ambiental.

Además de las variables medidas, el sistema genera información procesada. El `risk_level` clasifica el estado ambiental calculado por la lógica de fusión. La Raspberry Pi agrega dos variables producidas por IA: `ai_recommendation_code`, que representa el nivel de recomendación generado por Gemini, y `ai_trend_code`, que indica si el riesgo tiende a subir, bajar o mantenerse estable. El texto de recomendación generado por Gemini se guarda en SQLite y se envía a Ubidots mediante el campo `context`.

---

## Criterios de Evaluación de la Calidad del Aire

La evaluación de la calidad del aire se basa en la combinación de varias señales ambientales. Para PM2.5 se toman como referencia rangos generales donde valores bajos representan condiciones aceptables, valores intermedios indican monitoreo preventivo y valores altos representan una condición riesgosa.

La lógica de fusión no depende de una única variable, sino que combina material particulado, gases y condiciones ambientales para calcular un `fusion_score` entre 0 y 100. En términos generales, valores entre 0 y 39 representan condición normal; entre 40 y 59, monitoreo preventivo; entre 60 y 79, advertencia; y entre 80 y 100, peligro.

La Inteligencia Artificial complementa esta clasificación. Gemini API analiza los datos actuales y el histórico reciente para generar una recomendación breve dirigida a autoridades locales. El sistema codifica la recomendación entre 0 y 3, donde 0 corresponde a condición normal, 1 a monitoreo preventivo, 2 a alerta moderada y 3 a alerta crítica. También genera una tendencia con valores -1, 0 y 1, que representan riesgo bajando, estable o subiendo.

---

## Estándares de Ingeniería Aplicados

Durante el diseño del sistema se aplicaron principios de arquitectura en capas, diseño modular, comunicación publish/subscribe mediante MQTT, procesamiento en el borde, almacenamiento local persistente y visualización local-global.

La arquitectura en capas permitió separar la adquisición de datos, el procesamiento inicial, la comunicación, el almacenamiento, la visualización y la Inteligencia Artificial. El diseño modular facilitó dividir el sistema entre ESP32, Raspberry Pi y Ubidots. El uso de MQTT permitió una comunicación ligera y adecuada para IoT, mientras que SQLite permitió almacenar datos localmente en el Gateway.

También se aplicó una estrategia de validación incremental, probando primero cada módulo por separado antes de integrar el flujo completo. Esto permitió identificar problemas de conectividad, autenticación, nombres de variables y formato de datos antes de la validación final.

---

## Alcance del Sistema

El sistema permite monitoreo local en tiempo real, visualización mediante servidor web embebido en el ESP32, generación de alertas físicas, publicación de datos por MQTT, recepción y almacenamiento en Raspberry Pi, visualización global en Ubidots y generación de recomendaciones ambientales mediante Gemini API.

El alcance del prototipo se concentra en demostrar una arquitectura IoT funcional y de bajo costo. Por esta razón, no incluye calibración certificada de sensores, despliegue industrial, autenticación avanzada en todos los servicios locales ni un modelo predictivo entrenado con grandes volúmenes de datos históricos. Sin embargo, la arquitectura permite futuras mejoras, como agregar más nodos ESP32, fortalecer la seguridad MQTT, entrenar modelos propios o ampliar el dashboard global.

---

## Estructura de la Documentación

La Wiki se organiza en secciones que documentan el diseño, implementación y validación del sistema. En primer lugar, se presenta la arquitectura general, el diseño de hardware y el diseño de software. Luego se explica la lógica de fusión, la función de la Raspberry Pi como Gateway IoT, la comunicación MQTT, la base de datos SQLite, el dashboard de Ubidots y la integración con Gemini API.

Posteriormente, se incluyen la configuración experimental, los resultados obtenidos, el análisis de pruebas, la autoevaluación del protocolo de validación, las restricciones de diseño, el uso de Inteligencia Artificial, los roles y contribuciones del equipo, las actas de reunión, las mejoras futuras y los anexos del proyecto.

---

## Conclusión

Este proyecto representa la evolución de un sistema embebido de monitoreo ambiental hacia una solución IoT distribuida con almacenamiento, visualización global e Inteligencia Artificial.

El ESP32 funciona como nodo sensor y sistema de respuesta inmediata, integrando sensores ambientales, lógica de fusión, servidor web embebido y alertas físicas. La Raspberry Pi actúa como Gateway IoT, ejecutando Mosquitto, almacenando datos en SQLite, procesando información localmente, consultando Gemini API y reenviando datos hacia Ubidots mediante MQTT.

La plataforma Ubidots permite visualizar las variables ambientales, el histórico reciente, el índice de riesgo y las recomendaciones generadas por IA desde un tablero global. Con esta solución, el sistema ofrece monitoreo en tiempo real, alertas in situ, almacenamiento histórico, visualización local y global, y apoyo inteligente a la toma de decisiones ambientales.