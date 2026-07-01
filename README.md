# Evangelio Diario

Aplicación móvil católica orientada a jóvenes, jóvenes adultos, adultos y adultos mayores.

Una experiencia simple y contemplativa para acompañar el día mediante el Evangelio diario, una breve reflexión y acceso rápido a oraciones.

## Principio del producto

Abrir → Leer → Reflexionar → Continuar el día

El objetivo no es aumentar tiempo de pantalla.
El objetivo es acompañar espiritualmente con una experiencia sencilla.

---

## Estado del proyecto

Fase actual:
Definición de producto y arquitectura.

Estado:
MVP en diseño.

---

## Funcionalidades MVP

- Evangelio del día.
- Reflexión asociada al evangelio.
- Notificación diaria.
- Sección de oraciones.
- Administración básica.
- Funcionamiento offline.

Fuera del MVP:
- comunidad;
- comentarios;
- perfiles públicos;
- gamificación;
- contenido social.

---

## Arquitectura

Flutter
↓
Repository
↓
Provider
↓
Supabase
↓
SQLite
↓
Proveedor externo oficial

Principios:
- disponibilidad antes que frescura inmediata;
- lectura desde cache;
- desacoplamiento de proveedores.

---

## Fuente de contenido

Proveedor objetivo inicial:
Don Bosco Argentina.

Política:
- solo APIs oficiales;
- sin scraping;
- sin modificación del contenido.

---

## Stack

Frontend:
- Flutter

Persistencia remota:
- Supabase

Persistencia local:
- SQLite

Notificaciones:
- locales

---

## Convenciones

Reglas obligatorias:

- máximo 300 líneas por archivo;
- preferencia 150–250 líneas;
- una responsabilidad por archivo;
- sin lógica de negocio en UI.

---

## Experiencia

Diseño:
- simple;
- cálido;
- contemplativo;
- accesible.

Compatibilidad:
- jóvenes;
- adultos;
- adultos mayores.

---

## Releases

Entornos:
DEV → PROD

Versión:
MAJOR.MINOR.PATCH

---

## Decisiones del proyecto

Las decisiones técnicas y funcionales viven en los ADR del proyecto.

Antes de cambiar una decisión:
ADR → README → implementación.

---

## Filosofía

Toda funcionalidad nueva debe responder:

1. ¿Ayuda a leer el Evangelio?
2. ¿Ayuda a orar?
3. ¿Ayuda a volver mañana?

Si responde NO a las tres, queda fuera del MVP.
