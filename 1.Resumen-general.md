# 1.1 Resumen general

La presencia de incendios forestales en los cerros orientales de Bogotá representa una problemática crítica debido a la importancia ecológica y ambiental de esta zona. Factores como la sequía, el aumento puntual de la temperatura (por encima de los rangos habituales de 8.4°C a 13°C) y la intervención humana han incrementado el riesgo de incidentes que pueden propagarse rápidamente y causar daños considerables.

Ante ello, se plantea el desarrollo de un sistema IoT de detección temprana de incendios que permita monitorear en tiempo real variables clave como temperatura, concentración de humo y/o llama, así como la presencia de gases (especialmente CO y CO₂). Este sistema se enfoca en brindar una notificación in situ a las autoridades y grupos de emergencia, de modo que la respuesta sea rápida y efectiva. La propuesta incluye la implementación de un prototipo funcional basado en un microcontrolador de bajo costo (por ejemplo, ESP32, Arduino o Intel Galileo), la incorporación de sensores y actuadores cuidadosamente seleccionados según las restricciones, esos sensores permiten la obtención de datos para integrar un tablero de control donde las autoridades pueden visualizar el valor actual y un histórico reciente de las variables físicas de interés, así como recibir notificaciones de cualquier eventualidad y desactivar alarmas físicas.

# 1.2 Motivación y justificación

Los cerros orientales de Bogotá conforman un ecosistema de gran relevancia ecológica, el cual influye en la regulación climática, la recarga de acuíferos y la conservación de la biodiversidad local. En los últimos años, se han intensificado preocupaciones relacionadas con el cambio climático, que se ve reflejado en períodos de sequía más prolongados y un aumento de la temperatura en ciertos momentos del día. Estos factores, combinados con la expansión urbana y la falta de vigilancia en zonas apartadas, han resultado en un incremento de los incendios forestales.

- **Importancia ecológica:** La zona alberga flora y fauna vitales para el equilibrio ambiental de la ciudad. Un incendio puede ocasionar daños irreparables en el hábitat y alterar gravemente el ecosistema.

- **Riesgo para la comunidad:** Sectores aledaños a los cerros se ven amenazados por la propagación del fuego, lo que pone en peligro viviendas y la salud de las personas.

- **Necesidad de detección temprana:** Dada la topografía y las condiciones cambiantes del clima, contar con un sistema que monitoree constantemente la temperatura, la presencia de humo/llama y gases específicos (CO, CO₂) es determinante para una intervención oportuna.

La justificación del proyecto radica en reducir los tiempos de respuesta ante la detección de incendios, protegiendo tanto el entorno natural como la seguridad de las comunidades cercanas. Una alerta efectiva y localizada previene la propagación de las llamas y minimiza los daños materiales y ambientales.

# 1.3 Estructura de la documentación

Esta Wiki se encuentra organizada en secciones que describen de manera progresiva cada fase del desarrollo del sistema IoT:

1. **Resumen General**
Presenta el problema, los objetivos, la importancia del proyecto y la manera en que se estructurará la información.

2. **Solución Propuesta**
Explica las restricciones de diseño, la arquitectura de hardware y software, desarrollo teórico modular, esquemático de hardware diseñados y estándares de diseño de ingeniería aplicados.

3. **Configuración Experimental, Resultados y Análisis**
Describe el entorno de pruebas, la forma en que se evaluó la funcionalidad del prototipo y los datos obtenidos durante las validaciones.

4. **Autoevaluación del Protocolo de Pruebas**
Detalla el plan de pruebas empleado, los criterios de evaluación del funcionamiento y la reflexión acerca de la efectividad de dichos procedimientos.

5. **Conclusiones**
Cierra con un balance general de la solución alcanzada, los desafíos que surgieron, posibles mejoras y la bibliografía consultada o recomendada.

6. **Anexos**
Incluye el código fuente documentado, esquemáticos de hardware, datos complementarios y el video que demuestra la validación del prototipo en funcionamiento.

Este abordaje garantiza que el lector disponga de una visión integral de cómo se desarrolló y validó el sistema, desde sus fundamentos conceptuales hasta la implementación técnica y las pruebas de campo, además garantiza que el tablero de control cumpla con los objetivos planteados siendo de valor para las autoridades locales.