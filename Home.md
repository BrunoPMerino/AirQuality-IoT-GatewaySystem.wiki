# Sistema IoT de Monitoreo de Calidad del Aire con Gateway, MQTT e Inteligencia Artificial

## Introducción

La calidad del aire en la región de Sabana Centro, Cundinamarca, representa un problema relevante de salud pública debido a la exposición a contaminantes atmosféricos como el material particulado fino, gases irritantes y condiciones ambientales que pueden favorecer la acumulación de contaminantes.

De acuerdo con el contexto del reto, la exposición prolongada a contaminantes como PM2.5, PM10 y gases contaminantes puede estar asociada con enfermedades respiratorias y cardiovasculares, especialmente en poblaciones vulnerables como niños, adultos mayores y personas con condiciones de salud preexistentes.

En este contexto, se propone el desarrollo de un sistema IoT de bajo costo capaz de monitorear variables ambientales en tiempo real, generar alertas tempranas in situ y ofrecer visualización local y global para apoyar la toma de decisiones de autoridades locales.

El sistema desarrollado integra un ESP32 como nodo sensor, una Raspberry Pi como Gateway IoT, comunicación mediante MQTT, almacenamiento local en SQLite, visualización global en Ubidots e integración con Gemini API como módulo de Inteligencia Artificial para generar recomendaciones ambientales.

---

## Problema

Las estaciones oficiales de monitoreo ambiental presentan limitaciones para detectar eventos críticos en puntos específicos de exposición, especialmente en microentornos urbanos o periurbanos donde las condiciones ambientales pueden variar de manera significativa.

Entre las principales limitaciones se encuentran:

- Baja resolución espacial en algunos puntos críticos.
- Falta de monitoreo continuo en microclimas urbanos.
- Acceso limitado a datos en tiempo real por parte de autoridades o comunidades locales.
- Dificultad para generar alertas inmediatas en el lugar de medición.
- Ausencia de integración entre monitoreo local, almacenamiento histórico y visualización global.
- Falta de herramientas inteligentes que apoyen la interpretación de los datos.

Esto dificulta la detección temprana de eventos de contaminación y retrasa la toma de decisiones preventivas orientadas a proteger la salud pública.

---

## Solución Propuesta

Se propone el desarrollo de un sistema IoT de bajo costo que permita:

- Monitorear en tiempo real variables críticas de calidad del aire.
- Integrar múltiples señales ambientales mediante lógica de fusión de datos.
- Generar alertas tempranas locales mediante actuadores físicos.
- Visualizar las variables actuales desde un servidor web embebido en el ESP32.
- Enviar los datos del ESP32 hacia una Raspberry Pi mediante MQTT.
- Usar la Raspberry Pi como Gateway IoT local.
- Almacenar los datos en una base de datos SQLite.
- Reenviar la información hacia una plataforma IoT global mediante MQTT.
- Visualizar los datos en un dashboard global en Ubidots.
- Integrar Gemini API para generar recomendaciones ambientales y apoyar la toma de decisiones.

La arquitectura general del sistema es:

```text
Sensores ambientales
        ↓
ESP32
- Lectura de sensores
- Lógica de fusión
- Alertas físicas
- Servidor web embebido
        ↓ MQTT local
Raspberry Pi Gateway
- Mosquitto Broker
- SQLite
- Procesamiento local
- Gemini API
        ↓ MQTT global
Ubidots
- Dashboard global
- Histórico
- Recomendaciones IA
```

El sistema mantiene el ESP32 como dispositivo IoT principal para adquisición y respuesta inmediata, mientras que la Raspberry Pi actúa como Gateway IoT para almacenamiento, procesamiento, integración con IA y conexión con la nube.

---

## Evolución del Sistema

### Primer Corte

En la primera fase se desarrolló un sistema embebido con:

- Sensores ambientales.
- Lectura de material particulado.
- Lectura de gases mediante sensor MQ135.
- Medición de temperatura y humedad.
- Lógica inicial de fusión de datos.
- Alertas locales mediante LED, buzzer y LCD.

Limitaciones:

- No había conectividad IoT completa.
- No existía acceso remoto.
- No se almacenaba histórico persistente.
- No había interacción remota con el sistema.
- No existía integración con Gateway IoT ni plataforma global.

---

### Segundo Corte

El sistema evolucionó hacia una solución IoT local incorporando:

- Conectividad WiFi mediante ESP32.
- Servidor web embebido en el ESP32.
- Dashboard local accesible desde navegador.
- Histórico reciente en memoria.
- Control remoto de alarmas desde el servidor web local.
- Arquitectura multitarea.
- Integración entre sensores, lógica de fusión y visualización web.

Limitaciones:

- El sistema seguía dependiendo principalmente del ESP32.
- No existía Gateway IoT independiente.
- No se almacenaban datos en una base de datos persistente.
- No había integración con una plataforma IoT global.
- No existía módulo de Inteligencia Artificial.
- El acceso estaba limitado principalmente a la red local.

---

### Tercer Corte

Para el tercer corte, el sistema fue ampliado hacia una arquitectura IoT más completa, incorporando:

- Raspberry Pi como Gateway IoT.
- Mosquitto como broker MQTT local.
- Comunicación MQTT entre ESP32 y Raspberry Pi.
- Base de datos SQLite para almacenamiento local persistente.
- Reenvío de datos desde Raspberry Pi hacia Ubidots mediante MQTT.
- Dashboard global en Ubidots.
- Gemini API como módulo de Inteligencia Artificial.
- Envío de códigos de recomendación y tendencia hacia Ubidots.
- Envío del texto de recomendación generado por Gemini mediante `context` en Ubidots.
- Validación del flujo completo con datos simulados y datos reales del sistema.

La arquitectura final permite cumplir con los requisitos de monitoreo local, almacenamiento histórico, visualización global, comunicación MQTT e integración de IA para apoyar la toma de decisiones.

---

## Calendario de Reuniones y Seguimiento

### Inicio del tercer corte: 6 de mayo

---

### Lunes 6 de mayo – Organización y alcance del tercer corte

**Fecha:**  
06/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Definir el alcance del tercer corte y establecer cómo evolucionar el sistema desarrollado en el segundo corte hacia una arquitectura IoT con Gateway, almacenamiento local, plataforma global e Inteligencia Artificial.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Implementar sensores ambientales en ESP32 | Equipo de hardware | Completado | Lecturas visibles en el sistema local |
| Implementar lógica de fusión de datos | Equipo de software | Completado | `fusion_score` calculado |
| Crear servidor web embebido en ESP32 | Equipo de software | Completado | Dashboard local funcionando |
| Activar alertas físicas | Equipo de hardware | Completado | LED, buzzer y LCD funcionando |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Revisión del enunciado del tercer corte | Todo el equipo | Se identificaron los nuevos requisitos técnicos |
| Definición de arquitectura general | Bruno Pérez | Se definió ESP32 + Raspberry Pi + Ubidots + IA |
| Selección de tecnologías | Todo el equipo | Mosquitto, SQLite, Ubidots y Gemini API |
| Distribución inicial de tareas | Todo el equipo | Se asignaron responsabilidades por módulo |

**Decisiones tomadas:**

- Mantener el ESP32 como nodo sensor y servidor web local.
- Usar Raspberry Pi como Gateway IoT.
- Usar Mosquitto como broker MQTT local.
- Usar SQLite como base de datos local.
- Usar Ubidots como plataforma IoT global.
- Usar Gemini API como módulo de Inteligencia Artificial.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Instalar Raspberry Pi OS y habilitar SSH | Bruno Pérez | 08/05/2026 |
| Instalar Mosquitto y probar MQTT local | Bruno Pérez | 08/05/2026 |
| Revisar código ESP32 para publicación MQTT | Integrante 3 | 08/05/2026 |
| Verificar funcionamiento de sensores y actuadores | Integrante 2 | 08/05/2026 |

**Observaciones:**

Se concluyó que el tercer corte no reemplaza el trabajo anterior, sino que lo amplía mediante una capa Gateway, almacenamiento persistente, plataforma global e IA.

---

### Miércoles 8 de mayo – Configuración de Raspberry Pi y MQTT local

**Fecha:**  
08/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Configurar la Raspberry Pi como Gateway IoT y validar la comunicación MQTT local mediante Mosquitto.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Instalar Raspberry Pi OS y habilitar SSH | Bruno Pérez | Completado | Acceso SSH exitoso |
| Instalar Mosquitto | Bruno Pérez | Completado | Servicio activo en Raspberry Pi |
| Revisar código ESP32 para publicación MQTT | Integrante 3 | En proceso | Payload JSON definido |
| Verificar sensores y actuadores | Integrante 2 | Completado | Lecturas y alertas funcionales |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Instalación de Mosquitto | Bruno Pérez | Broker MQTT local configurado |
| Prueba con `mosquitto_pub` y `mosquitto_sub` | Bruno Pérez | Mensajes recibidos correctamente |
| Definición de tópico MQTT local | Bruno Pérez e Integrante 3 | Se definió `airquality/esp32/data` |
| Revisión de conectividad WLAN | Todo el equipo | Raspberry Pi y ESP32 en la misma red |

**Decisiones tomadas:**

- Usar el tópico `airquality/esp32/data` para los datos ambientales.
- Usar el tópico `airquality/esp32/control` para comandos hacia el ESP32.
- Mantener una configuración simple de Mosquitto para pruebas locales.
- Documentar que en una versión de producción se debería usar autenticación y cifrado.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Crear base de datos SQLite | Bruno Pérez | 10/05/2026 |
| Crear script Python del Gateway | Bruno Pérez | 10/05/2026 |
| Adaptar ESP32 para publicar JSON por MQTT | Integrante 3 | 10/05/2026 |
| Probar envío de datos simulados hacia la Raspberry | Todo el equipo | 10/05/2026 |

**Observaciones:**

La comunicación MQTT local fue validada inicialmente con mensajes simulados antes de integrar completamente el ESP32.

---

### Viernes 10 de mayo – SQLite y script Gateway

**Fecha:**  
10/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Implementar el almacenamiento local en SQLite y desarrollar el script Python encargado de recibir datos MQTT desde el ESP32.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Crear base de datos SQLite | Bruno Pérez | Completado | Base `airquality.db` creada |
| Crear script Python del Gateway | Bruno Pérez | Completado | Script recibe datos MQTT |
| Adaptar ESP32 para publicar JSON | Integrante 3 | En proceso | Estructura de payload definida |
| Probar datos simulados hacia Raspberry | Todo el equipo | Completado | Mensajes recibidos y procesados |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Creación de carpeta del proyecto en Raspberry Pi | Bruno Pérez | Carpeta `airquality_gateway` creada |
| Creación de base `airquality.db` | Bruno Pérez | Base de datos local funcional |
| Creación de tabla `measurements` | Bruno Pérez | Tabla preparada para almacenar registros |
| Instalación de entorno virtual Python | Bruno Pérez | Dependencias aisladas correctamente |
| Instalación de `paho-mqtt` | Bruno Pérez | Librería MQTT configurada |
| Desarrollo inicial de `gateway_subscriber.py` | Bruno Pérez | Recepción y almacenamiento funcional |

**Decisiones tomadas:**

- Usar un entorno virtual de Python para evitar conflictos con dependencias del sistema.
- Guardar cada medición con fecha y hora.
- Mantener nombres de variables consistentes entre ESP32, SQLite y Ubidots.
- Usar JSON como formato de intercambio de datos.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Crear cuenta y dashboard en Ubidots | Bruno Pérez | 12/05/2026 |
| Probar envío manual a Ubidots por MQTT | Bruno Pérez | 12/05/2026 |
| Validar nombres de variables para widgets | Todo el equipo | 12/05/2026 |
| Finalizar publicación MQTT desde ESP32 | Integrante 3 | 12/05/2026 |

**Observaciones:**

Se identificó que Ubidots trabaja principalmente con variables numéricas, por lo que las recomendaciones textuales de IA se manejarían posteriormente mediante el campo `context`.

---

### Domingo 12 de mayo – Integración con Ubidots

**Fecha:**  
12/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Integrar la Raspberry Pi con Ubidots mediante MQTT y crear el dashboard global del sistema.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Crear cuenta y dashboard en Ubidots | Bruno Pérez | Completado | Dashboard creado |
| Probar envío manual a Ubidots por MQTT | Bruno Pérez | Completado | Variables creadas automáticamente |
| Validar nombres de variables para widgets | Todo el equipo | Completado | Widgets conectados correctamente |
| Finalizar publicación MQTT desde ESP32 | Integrante 3 | En proceso | Pendiente prueba final con hardware |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Configuración de token Ubidots | Bruno Pérez | Autenticación funcional |
| Prueba manual con `mosquitto_pub` hacia Ubidots | Bruno Pérez | Datos recibidos por la plataforma |
| Creación de dispositivo `air-quality-gateway` | Bruno Pérez | Dispositivo creado automáticamente |
| Creación de widgets principales | Bruno Pérez | Dashboard global funcional |
| Actualización del script Gateway | Bruno Pérez | Reenvío automático a Ubidots funcionando |

**Decisiones tomadas:**

- Usar el dispositivo `air-quality-gateway` en Ubidots.
- Crear widgets para PM2.5, PM10, gas, temperatura, humedad, presión y `fusion_score`.
- Usar MQTT para la comunicación Raspberry Pi → Ubidots.
- Evitar el envío directo ESP32 → Ubidots para conservar el rol de la Raspberry Pi como Gateway IoT.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Integrar Gemini API | Bruno Pérez | 14/05/2026 |
| Agregar variables de IA en Ubidots | Bruno Pérez | 14/05/2026 |
| Probar recomendaciones con datos simulados | Todo el equipo | 14/05/2026 |
| Revisar estabilidad del dashboard | Integrante 4 | 14/05/2026 |

**Observaciones:**

El principal problema encontrado fue la autenticación MQTT con Ubidots. Se corrigió usando correctamente el token de Ubidots como usuario MQTT.

---

### Martes 14 de mayo – Integración de Gemini API

**Fecha:**  
14/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Implementar el módulo de Inteligencia Artificial con Gemini API para generar recomendaciones ambientales y tendencia del riesgo.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Integrar Gemini API | Bruno Pérez | Completado | Recomendaciones generadas desde Raspberry Pi |
| Agregar variables de IA en Ubidots | Bruno Pérez | Completado | Variables `ai_recommendation_code` y `ai_trend_code` creadas |
| Probar recomendaciones con datos simulados | Todo el equipo | Completado | Gemini respondió ante escenarios de riesgo |
| Revisar estabilidad del dashboard | Integrante 4 | En proceso | Pendiente validación continua |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Instalación de `google-genai` | Bruno Pérez | SDK configurado |
| Configuración de API Key de Gemini | Bruno Pérez | Gemini API funcional |
| Modificación del script Gateway | Bruno Pérez | IA integrada al flujo de datos |
| Envío de texto IA mediante `context` | Bruno Pérez | Recomendación visible en Ubidots |
| Validación con datos de peligro | Todo el equipo | Código de alerta crítica generado |

**Decisiones tomadas:**

- Usar Gemini API para recomendaciones textuales.
- Guardar la recomendación generada por IA en SQLite.
- Enviar a Ubidots el texto de la recomendación usando `context`.
- Usar códigos numéricos para widgets e indicadores.
- Mantener un mecanismo de respaldo local si Gemini API falla.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Probar flujo completo con ESP32 real | Todo el equipo | 16/05/2026 |
| Verificar control de alarma por MQTT | Integrante 3 | 16/05/2026 |
| Tomar evidencias para la Wiki | Integrante 4 | 16/05/2026 |
| Ajustar documentación técnica | Bruno Pérez | 16/05/2026 |

**Observaciones:**

Se agregó un mecanismo de respaldo local para que el sistema pueda seguir generando recomendaciones básicas si la API de Gemini no responde durante una prueba.

---

### Jueves 16 de mayo – Validación final del sistema

**Fecha:**  
16/05/2026

**Participantes:**

- Bruno Pérez
- Integrante 2
- Integrante 3
- Integrante 4

**Objetivo de la sesión:**

Validar el flujo completo del sistema y reunir evidencias para la documentación y sustentación.

**Objetivos completados de sesiones anteriores:**

| Objetivo anterior | Responsable | Estado | Evidencia |
|---|---|---|---|
| Probar flujo completo con ESP32 real | Todo el equipo | En proceso | Pruebas integradas realizadas |
| Verificar control de alarma por MQTT | Integrante 3 | En proceso | Tópico de control definido |
| Tomar evidencias para la Wiki | Integrante 4 | En proceso | Capturas en recopilación |
| Ajustar documentación técnica | Bruno Pérez | En proceso | Wiki en actualización |

**Actividades realizadas en la sesión:**

| Actividad | Responsable | Resultado |
|---|---|---|
| Prueba ESP32 → Raspberry Pi | Todo el equipo | Datos recibidos en el Gateway |
| Prueba Raspberry Pi → SQLite | Bruno Pérez | Registros guardados correctamente |
| Prueba Raspberry Pi → Gemini API | Bruno Pérez | Recomendaciones generadas |
| Prueba Raspberry Pi → Ubidots | Bruno Pérez | Dashboard actualizado |
| Revisión de alertas físicas | Integrante 2 | Actuadores verificados |
| Revisión de documentación | Integrante 4 | Evidencias organizadas |

**Decisiones tomadas:**

- Mantener la arquitectura actual sin cambios mayores.
- Enfocar la etapa final en estabilidad, documentación y video demostrativo.
- Presentar el sistema como una arquitectura IoT distribuida con procesamiento local, nube e IA.

**Objetivos para la próxima sesión:**

| Objetivo | Responsable asignado | Fecha esperada |
|---|---|---|
| Grabar video demostrativo | Todo el equipo | 18/05/2026 |
| Finalizar Wiki | Bruno Pérez | 18/05/2026 |
| Preparar pitch de 3 minutos | Integrante 4 | 18/05/2026 |
| Verificar repositorio y anexos | Todo el equipo | 18/05/2026 |

**Observaciones:**

El sistema ya cumple funcionalmente con la arquitectura solicitada. Los últimos esfuerzos se concentran en evidencia, documentación, video y presentación oral.

---

## Variables Monitoreadas

El sistema mide:

- Material particulado PM2.5.
- Material particulado PM10.
- Gases contaminantes estimados mediante MQ135.
- Temperatura.
- Humedad.
- Presión atmosférica.

Además, el sistema calcula y transmite:

- `fusion_score`: índice de riesgo ambiental calculado mediante lógica de fusión.
- `risk_level`: clasificación del estado ambiental.
- `ai_recommendation_code`: código numérico de recomendación generado por IA.
- `ai_trend_code`: código numérico de tendencia generado por IA.
- `ai_recommendation`: texto de recomendación generado por Gemini API.

---

## Criterios de Evaluación de la Calidad del Aire

Los rangos utilizados para clasificar la calidad del aire se basan en criterios de riesgo ambiental y recomendaciones generales de organismos relacionados con salud y calidad del aire.

Para el material particulado PM2.5 se usa una clasificación base como referencia:

- 0 – 15 µg/m³ → Bueno.
- 15 – 35 µg/m³ → Moderado.
- Mayor a 35 µg/m³ → Riesgoso.

Estos valores se adaptan al contexto del sistema como base para la lógica de fusión, considerando que el objetivo principal del prototipo es detectar cambios relativos y generar alertas tempranas.

La lógica de fusión clasifica el estado general mediante el `fusion_score`:

| Fusion score | Estado |
|---|---|
| 0 - 39 | Condición normal |
| 40 - 59 | Monitoreo preventivo |
| 60 - 79 | Advertencia |
| 80 - 100 | Peligro |

La Inteligencia Artificial complementa esta clasificación generando una recomendación para autoridades locales.

### Códigos de recomendación IA

| Código | Significado |
|---|---|
| 0 | Condición normal |
| 1 | Monitoreo preventivo |
| 2 | Alerta moderada |
| 3 | Alerta crítica |

### Códigos de tendencia IA

| Código | Significado |
|---|---|
| -1 | Riesgo bajando |
| 0 | Riesgo estable |
| 1 | Riesgo subiendo |

---

## Estándares de Ingeniería Aplicados

Durante el diseño e implementación del sistema se aplicaron los siguientes principios:

- **Arquitectura en capas:** separación entre adquisición, procesamiento, comunicación, almacenamiento y visualización.
- **Diseño modular:** división del sistema en módulos de sensores, lógica de fusión, comunicación MQTT, base de datos, nube e IA.
- **Sistemas en tiempo real blando:** priorización de lectura periódica, visualización y respuesta rápida ante eventos críticos.
- **Multitarea:** separación de tareas de adquisición, servidor web, comunicación y control.
- **Comunicación publish/subscribe:** uso de MQTT para comunicación local y global.
- **Procesamiento en el borde:** análisis inicial en ESP32 y procesamiento adicional en Raspberry Pi.
- **Almacenamiento local persistente:** uso de SQLite en el Gateway.
- **Visualización local y global:** servidor embebido en ESP32 y dashboard en Ubidots.
- **Integración de Inteligencia Artificial:** uso de Gemini API para generar recomendaciones.
- **Validación incremental:** pruebas por módulo antes de integrar el sistema completo.

---

## Alcance del Sistema

El sistema permite:

- Monitoreo local en tiempo real.
- Visualización mediante servidor web embebido en ESP32.
- Generación de alertas físicas mediante LED, buzzer y LCD.
- Publicación de datos ambientales mediante MQTT.
- Recepción de datos en Raspberry Pi como Gateway IoT.
- Almacenamiento local en SQLite.
- Reenvío de datos a Ubidots mediante MQTT.
- Visualización global mediante dashboard web.
- Generación de recomendaciones ambientales usando Gemini API.
- Visualización de códigos de recomendación y tendencia en Ubidots.
- Visualización del texto de recomendación IA mediante `context`.

No incluye:

- Calibración certificada de sensores.
- Despliegue industrial a gran escala.
- Cifrado TLS completo en todas las comunicaciones.
- Autenticación avanzada para todos los servicios locales.
- Modelo predictivo entrenado con grandes volúmenes de datos históricos.
- Certificación oficial de calidad del aire.

---

## Estructura de la Documentación

La Wiki está organizada en las siguientes secciones:

- Arquitectura del Sistema.
- Diseño Hardware.
- Diseño de Software.
- Modelo de Fusión de Datos.
- Raspberry Pi como Gateway IoT.
- Comunicación MQTT.
- Base de Datos SQLite.
- Dashboard Global en Ubidots.
- Integración de Gemini API.
- Configuración Experimental y Resultados.
- Análisis y Discusión.
- Autoevaluación del Protocolo de Pruebas.
- Restricciones de Diseño.
- Uso de Inteligencia Artificial.
- Roles y Contribuciones.
- Actas de Reunión.
- Mejoras Futuras.
- Anexos.

---

## Conclusión

Este proyecto representa la evolución de un sistema embebido de monitoreo ambiental hacia una solución IoT distribuida y funcional.

El ESP32 actúa como nodo sensor y sistema de respuesta inmediata, integrando sensores ambientales, lógica de fusión, servidor web embebido y alertas físicas. La Raspberry Pi actúa como Gateway IoT, ejecutando Mosquitto, almacenando datos en SQLite, procesando información localmente, consultando Gemini API y reenviando datos hacia Ubidots mediante MQTT.

La plataforma Ubidots permite visualizar las variables ambientales, el histórico reciente, el índice de riesgo y las recomendaciones generadas por IA desde un tablero global.

La solución desarrollada permite monitoreo ambiental en tiempo real, almacenamiento histórico, alertas in situ, visualización local y global, y apoyo inteligente a la toma de decisiones mediante Inteligencia Artificial.