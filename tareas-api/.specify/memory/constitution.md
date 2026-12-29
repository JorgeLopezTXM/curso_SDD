# tareas-api Constitution

## Core Principles

### I. Stack Tecnologico Obligatorio

El proyecto debe usar Python 3.12, FastAPI y pytest. Las dependencias y los entornos se deben gestionar con uv. No se debe incorporar una dependencia nueva sin justificarla en el plan de implementación.

### II. Desarrollo Guiado por Pruebas (NO NEGOCIABLE)

Toda funcionalidad debe comenzar con pruebas derivadas de los criterios de aceptación de la spec correspondiente. Las pruebas deben escribirse y fallar antes de implementar el comportamiento. El ciclo obligatorio es Red-Green-Refactor.

### III. Calidad y Cobertura Medible

La cobertura mínima global debe ser del 80%. La suite debe ejecutarse antes de aceptar un cambio y cualquier reducción de cobertura por debajo del umbral exige corrección o justificación aprobada.

### IV. Validacion Estricta y Errores HTTP Claros

Toda entrada recibida por la API debe validarse antes de procesarla. Los errores de validación y los fallos previstos deben responder con el código HTTP adecuado y un mensaje claro, estable y seguro para el cliente.

### V. Requisitos Funcionales EARS

Todo requisito funcional debe expresarse con EARS, usando exactamente una de las siguientes formas: ubicuo, por evento, por estado, no deseado u opcional. Cada requisito debe tener una condición o comportamiento verificable.

### VI. Criterios de Aceptación Dado/Cuando/Entonces

Los criterios de aceptación deben escribirse con el formato Dado / Cuando / Entonces. Cada criterio debe ser observable, determinista y directamente traducible a una prueba.

### VII. Simplicidad y Claridad

El código debe preferir soluciones simples y claras sobre trucos o abstracciones prematuras. El diseño debe resolver el requisito concreto, mantener responsabilidades separadas y evitar complejidad sin un beneficio demostrado.

## Restricciones Adicionales

- El proyecto debe permanecer compatible con Python 3.12.
- FastAPI debe utilizarse como marco de API y pytest como marco de pruebas.
- uv debe ser la herramienta exclusiva para gestionar el entorno, las dependencias y la ejecución de comandos del proyecto.
- Las entradas HTTP deben validarse por esquema, tipo, formato y reglas de negocio aplicables.
- Las respuestas de error HTTP deben evitar detalles internos innecesarios y describir claramente cómo corregir el problema.

## Flujo de Desarrollo y Calidad

1. Transformar cada requisito funcional en declaraciones EARS.
2. Convertir los criterios de aceptación en escenarios Dado / Cuando / Entonces.
3. Escribir las pruebas correspondientes antes de la implementación.
4. Ejecutar las pruebas hasta confirmar el estado inicial rojo.
5. Implementar el comportamiento mínimo necesario.
6. Ejecutar las pruebas y verificar al menos 80% de cobertura.
7. Refactorizar sin cambiar el comportamiento ni reducir la calidad.
8. Justificar explícitamente en el plan cualquier dependencia nueva antes de agregarla.

Toda revisión debe comprobar el cumplimiento de estas reglas. Los cambios de una funcionalidad no se consideran completos mientras existan requisitos no probados, entradas sin validar o errores HTTP poco claros.

## Gobernanza

Esta constitución prevalece sobre las prácticas locales y las decisiones de implementación. Toda enmienda requiere una propuesta documentada, revisión explícita y actualización de esta versión. Los cambios que añadan principios o reglas no pueden introducir excepciones silenciosas a los requisitos existentes.

Las revisiones de especificaciones, planes e implementaciones deben verificar la compatibilidad tecnológica, el enfoque test-first, la cobertura, la validación de entradas, la redacción EARS, los criterios Dado/Cuando/Entonces y la simplicidad del código.

**Version**: 1.0.0 | **Ratified**: 2026-12-29 | **Last Amended**: 2026-12-29
