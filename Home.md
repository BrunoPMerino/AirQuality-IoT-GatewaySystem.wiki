# Sistema IoT de Monitoreo de Calidad del Aire con Gateway, MQTT e Inteligencia Artificial

## Introducción

La calidad del aire en la región de Sabana Centro, Cundinamarca, representa un problema relevante de salud pública debido a la exposición a contaminantes atmosféricos como material particulado fino, gases irritantes y condiciones ambientales que pueden favorecer la acumulación de contaminantes.

Este proyecto propone un sistema IoT de bajo costo para monitorear variables ambientales en tiempo real, generar alertas tempranas in situ y permitir la visualización de los datos tanto de forma local como global. Para ello, se integró un ESP32 como nodo sensor, una Raspberry Pi como Gateway IoT, comunicación MQTT, almacenamiento local en SQLite, visualización en Ubidots e Inteligencia Artificial mediante Gemini API para generar recomendaciones ambientales.

El sistema busca apoyar la toma de decisiones de autoridades locales mediante una solución funcional, escalable y alineada con los principios de Internet de las Cosas.

---

## Video Demostrativo

El funcionamiento completo del sistema puede observarse en el siguiente video:

[Ver video demostrativo del proyecto](https://youtu.be/7Rk_wSKeCNo)

---

## Vista General del Sistema

![Vista general del sistema físico](https://raw.githubusercontent.com/BrunoPMerino/AirQuality-IoT-GatewaySystem/main/images/General.jpg)

Vista general del prototipo físico, donde se observa el nodo sensor, la Raspberry Pi como Gateway IoT y el dashboard de visualización del sistema.

---

## Problema

Las estaciones oficiales de monitoreo ambiental pueden presentar limitaciones para detectar eventos críticos en zonas específicas, especialmente en microentornos urbanos o periurbanos donde las condiciones cambian rápidamente.

En estos contextos, la falta de monitoreo distribuido, la ausencia de alertas inmediatas y el acceso limitado a información en tiempo real dificultan la detección temprana de situaciones de riesgo. Además, cuando los datos no se almacenan ni se analizan históricamente, se pierde la posibilidad de identificar tendencias o patrones útiles para la toma de decisiones.

Por esta razón, se plantea la necesidad de un sistema IoT que permita medir, analizar, almacenar y visualizar datos ambientales de forma continua, incorporando alertas físicas y recomendaciones inteligentes para apoyar la gestión preventiva de la calidad del aire.

---

## Solución Propuesta

La solución propuesta consiste en un sistema IoT distribuido compuesto por tres niveles principales. El primer nivel corresponde al ESP32, encargado de leer los sensores ambientales, calcular la lógica de fusión, activar alertas físicas y alojar un servidor web embebido para visualización local. El segundo nivel corresponde a la Raspberry Pi, que funciona como Gateway IoT y se encarga de recibir los datos por MQTT, almacenarlos en SQLite, procesarlos localmente, consultar Gemini API y reenviarlos a la nube. El tercer nivel corresponde a Ubidots, donde se visualizan las variables ambientales, el histórico reciente, el índice de riesgo y las recomendaciones generadas por IA.

Esta arquitectura permite separar responsabilidades. El ESP32 se concentra en la adquisición y respuesta inmediata en campo, mientras que la Raspberry Pi asume funciones de gateway, almacenamiento, procesamiento y conexión con servicios externos. Finalmente, Ubidots permite que las autoridades consulten la información desde un tablero global.

El flujo general del sistema inicia con la captura de datos por parte de los sensores ambientales. Luego, el ESP32 procesa las lecturas, calcula el `fusion_score`, activa alertas físicas cuando corresponde y publica los datos mediante MQTT hacia la Raspberry Pi. Posteriormente, la Raspberry almacena los registros en SQLite, consulta Gemini API con la medición actual y el histórico reciente, y reenvía los datos procesados hacia Ubidots mediante MQTT.

---

## Arquitectura General

![Arquitectura general del sistema](https://raw.githubusercontent.com/BrunoPMerino/AirQuality-IoT-GatewaySystem/main/images/arquitectura.jpg)

La arquitectura general muestra la interacción entre el nodo sensor ESP32, la red local MQTT, la Raspberry Pi como Gateway IoT, el módulo de Inteligencia Artificial con Gemini API y la plataforma global Ubidots.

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

### Inicio del tercer corte: 14 de mayo

---

### Acta 1 – Integración inicial del Gateway IoT

**Fecha:** 14/05/2026

**Participantes:** Bruno Pérez y Brainer Jiménez.

**Objetivo de la sesión:** definir e iniciar la implementación de la nueva arquitectura del tercer corte, incorporando la Raspberry Pi como Gateway IoT entre el ESP32 y la plataforma global.

**Objetivos completados de sesiones anteriores:** al iniciar esta etapa, el sistema ya contaba con sensores ambientales funcionales, lógica de fusión en el ESP32, alertas físicas mediante LED, buzzer y LCD, y un servidor web embebido para visualización local. Estos avances sirvieron como base para ampliar el proyecto hacia una arquitectura IoT con Gateway, almacenamiento y nube.

**Actividades realizadas:**

- Se revisó el alcance del Challenge #3 y se identificaron los nuevos requisitos técnicos.
- Se definió que el ESP32 mantendría la lectura de sensores, la lógica de fusión, las alertas físicas y el servidor web local.
- Se decidió incorporar la Raspberry Pi como Gateway IoT para recibir datos, almacenarlos y reenviarlos a una plataforma global.
- Se seleccionaron Mosquitto, SQLite, Ubidots y Gemini API como tecnologías principales para el tercer corte.
- Se inició la configuración de la Raspberry Pi y se habilitó el acceso remoto mediante SSH.

**Responsabilidades asignadas:** Bruno Pérez quedó encargado de configurar la Raspberry Pi, instalar Mosquitto y preparar el entorno de Python para el Gateway. Brainer Jiménez quedó encargado de revisar la integración del ESP32 con los sensores, validar las alertas físicas y preparar el código para publicar datos mediante MQTT.

**Objetivos para la próxima sesión:** para la siguiente reunión se estableció como prioridad validar la comunicación MQTT local entre el ESP32 y la Raspberry Pi, crear la base de datos SQLite y desarrollar el primer script del Gateway encargado de recibir y almacenar datos.

**Observaciones:** se concluyó que el tercer corte no reemplaza el trabajo anterior, sino que lo amplía. La arquitectura final debía conservar el servidor web local del ESP32, pero agregar una capa Gateway para cumplir con almacenamiento, procesamiento y comunicación global.

---

### Acta 2 – Implementación de MQTT, SQLite y Ubidots

**Fecha:** 19/05/2026

**Participantes:** Bruno Pérez y Brainer Jiménez.

**Objetivo de la sesión:** validar la comunicación MQTT local, implementar almacenamiento en SQLite y conectar la Raspberry Pi con Ubidots mediante MQTT.

**Objetivos completados de sesiones anteriores:** se completó la configuración inicial de la Raspberry Pi, se habilitó el acceso por SSH y se instaló Mosquitto como broker MQTT local. También se mantuvo funcional el sistema base del ESP32 con sensores, lógica de fusión y alertas físicas.

**Actividades realizadas:**

- Se probaron mensajes MQTT locales usando `mosquitto_pub` y `mosquitto_sub`.
- Se definió el tópico principal `airquality/esp32/data` para recibir los datos ambientales.
- Se creó la base de datos local `airquality.db` usando SQLite.
- Se desarrolló el script `gateway_subscriber.py` para recibir mensajes MQTT y guardar los datos en SQLite.
- Se creó el dispositivo `air-quality-gateway` en Ubidots.
- Se validó el envío de datos desde la Raspberry Pi hacia Ubidots mediante MQTT.
- Se configuraron widgets para visualizar PM2.5, PM10, gas, temperatura, humedad, presión y `fusion_score`.

**Responsabilidades asignadas:** Bruno Pérez quedó encargado de finalizar el script Gateway, corregir la autenticación con Ubidots y dejar funcionando el reenvío automático de datos. Brainer Jiménez quedó encargado de validar que el ESP32 enviara el JSON con los nombres correctos de variables y que la lógica de fusión siguiera generando el `fusion_score`.

**Objetivos para la próxima sesión:** se definió que para la siguiente reunión se debía integrar Gemini API, enviar a Ubidots las variables de IA, probar la visualización de recomendaciones y validar el flujo completo desde el ESP32 hasta el dashboard global.

**Observaciones:** durante esta sesión se identificó que Ubidots trabaja principalmente con variables numéricas. Por esta razón, se decidió enviar los códigos de IA como valores numéricos y el texto de la recomendación mediante el campo `context`.

---

### Acta 3 – Integración de Gemini API y validación final

**Fecha:** 21/05/2026

**Participantes:** Bruno Pérez y Brainer Jiménez.

**Objetivo de la sesión:** integrar el módulo de Inteligencia Artificial con Gemini API, validar el envío de recomendaciones a Ubidots y consolidar el flujo completo del sistema.

**Objetivos completados de sesiones anteriores:** la Raspberry Pi ya funcionaba como Gateway IoT, Mosquitto recibía mensajes MQTT, SQLite almacenaba los datos y Ubidots mostraba las variables ambientales en widgets. También se había validado el reenvío automático de datos desde la Raspberry hacia la plataforma global.

**Actividades realizadas:**

- Se instaló la librería `google-genai` en el entorno virtual de Python.
- Se configuró la API Key de Gemini como variable de entorno.
- Se actualizó el script Gateway para consultar Gemini API usando la medición actual y el histórico reciente almacenado en SQLite.
- Se generaron recomendaciones ambientales y códigos de tendencia mediante IA.
- Se enviaron a Ubidots las variables `ai_recommendation_code` y `ai_trend_code`.
- Se configuró el envío del texto de recomendación mediante `context` para visualizarlo desde el dashboard.
- Se realizaron pruebas con datos simulados de condición normal, advertencia y peligro.
- Se verificó que el dashboard global actualizara tanto las variables ambientales como los resultados de IA.

**Responsabilidades asignadas:** Bruno Pérez quedó encargado de dejar documentada la arquitectura, el script Gateway, la integración con Ubidots y el uso de Gemini API. Brainer Jiménez quedó encargado de apoyar la validación del comportamiento del ESP32, las alertas físicas y la coherencia entre el `fusion_score` y los estados de riesgo mostrados.

**Objetivos para la próxima sesión:** como cierre del desarrollo, se asignó a Bruno Pérez la finalización de la Wiki técnica y a Brainer Jiménez la recopilación de evidencias visuales del hardware, las alertas y el funcionamiento del sistema. Ambos integrantes quedaron encargados de preparar el video demostrativo y la sustentación oral.

**Observaciones:** se agregó un mecanismo de respaldo local en caso de que Gemini API no responda. Esto permite que el sistema siga generando recomendaciones básicas aunque el servicio externo falle. Al finalizar la sesión, el sistema ya contaba con monitoreo local, Gateway IoT, almacenamiento local, dashboard global e IA integrada.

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