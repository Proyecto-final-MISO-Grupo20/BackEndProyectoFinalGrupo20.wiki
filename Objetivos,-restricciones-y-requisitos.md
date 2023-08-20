## Objetivos de negocio

Objetivo de negocio  | Aumentar la presencia de ABC en más países.
------------- | -------------
Tiempo de cumplimiento  | 5 años
Mejora esperada al negocio  | Convertirse en uno de los 5 proveedores de recursos más importante en Latino América
Cómo afecta la arquitectura  | Mayor eficiencia en los procesos de la empresa
 | Mayor número de clientes atendidos a través de los sistemas de ABC.

Objetivo de negocio  | Aumentar el número de recursos en técnicos y de empresas a nivel mundial en la base de datos de ABC.
------------- | -------------
Tiempo de cumplimiento  | 2 años
Mejora esperada al negocio  | Aumentar a más de 30,000 recursos técnicos en su base de datos, así como 500 empresas a nivel mundial.
Cómo afecta la arquitectura  |Mayor número de clientes atendidos a través de los sistemas de ABC con eficiencia, rapidez y confiabilidad.

## Restricciones de negocio

Restricción  | El equipo de desarrollo estará conformado por máximo 4 personas.
------------- | -------------
Usuario que expresa la restricción  | Equipo
Justificación  | Se cuenta con el presupuesto previsto para un equipo de 4 personas.
Cómo afecta la arquitectura  | Se deben ajustar los perfiles a las necesidades de la solución.

Restricción  | El tiempo para la entrega del producto mínimo viable es de 16 semanas.
------------- | -------------
Usuario que expresa la restricción  | Gerencia ABC
Justificación  | Se requiere un MVP que permita el cumplimiento de los objetivos de negocio en los tiempos establecidos.
Cómo afecta la arquitectura  | Favorece el diseño y desarrollo de funcionalidad prioritarias.

## Restricciones de tecnología

Restricción  | Todo el backend y el frontend del portal web, deberá estar desplegado en la nube de Google.
------------- | -------------
Usuario que expresa la restricción  | Gerencia ABC
Justificación  | Se requiere acceso del sistema en la nube para desarrollar escenarios de prueba.
Cómo afecta la arquitectura  | Se debe contemplar el despliegue en la nube en la visión de arquitectura.

Restricción  | La aplicación deberá ser diseñada utilizando una arquitectura basada en microservicios con herramientas de contenerización y orquestación como Docker y Kubernetes.
------------- | -------------
Usuario que expresa la restricción  | Equipo
Justificación  | Con el fin de facilitar el matenimiento e integración del sistema.
Cómo afecta la arquitectura  | Se debe incluir las tecnologías en una arquitectura basada en microservicios.

## Requisitos de calidad

ID  | Desempeño
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Responder preguntas de la prueba técnica de manera consecutiva
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Recálculo de preguntas teóricas y realizar la adaptación de preguntas de acuerdo al nivel de conocimientos | en menos 0.5 segundos.

ID  | Desempeño
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Responder a una pregunta de la prueba
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
La evaluación de una pregunta | en menos de 0.3 segundos.

ID  | Desempeño
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Más de 30 candidatos tomando pruebas en la plataforma
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
El sistema debe poder atender pruebas de usuarios concurrentes | entre 30 y 100 usuarios concurrentes

ID  | Disponibilidad
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Ingreso normal de usuarios a los sistemas de ABC Jobs
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
El sistema de pruebas debe estar disponible para usuarios de todas partes del mundo. | 7x24x365

ID  | Usabilidad
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Cambio de idioma de la plataforma
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Los usuarios deben poder configurar la herramienta en el idioma de su preferencia. |  en menos de 0.5 segundos.

ID  | Mantenibilidad: Facilidad de modificación
------------- | -------------
**Fuente** | **Estímulo**
Empresas | Cambio en los algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para clasificación de candidatos.
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Se pueden adicionar o cambiar nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos. |  en menos de 2 horas.

ID  | Seguridad: Privacidad
------------- | -------------
**Fuente** | **Estímulo**
Empresas | Visualización de recursos que trabajan en un proyecto de su empresa.
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Se debe garantizar que la información de los recursos que trabajan en un proyecto solo puede ser vista y gestionada por el cliente. |  en menos de 0.5 seg.

ID  | Seguridad: Privacidad
------------- | -------------
**Fuente** | **Estímulo**
Empresas | Consulta de pruebas técnicas y psicológicas de candidatos.
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Se debe garantizar que los datos como pruebas técnicas y psicológicas solo puedan ser consultados por las personas autorizadas en ABC para tal fin |  en menos de 0.5 seg.

ID  | Seguridad: autenticación e identificación
------------- | -------------
**Fuente** | **Estímulo**
Candidato | Presentación de pruebas técnicas
**Artefacto** | **Ambiente**
Sistema | En operación normal
**Respuesta** | **Medida de la respuesta**
Durante las pruebas técnicas presentadas por las personas, se deberán utilizar diferentes estrategias, como tener la cámara prendida, detectar patrones de tecleado y digitación de la persona, leer textos sugeridos por la aplicación de forma aleatoria. |  Durante la presentación de la prueba.