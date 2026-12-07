
# Módulo 10: Periodo

> Equipo 2 · Documentación de arquitectura de nivel 1

## Información del equipo

- **Equipo:** 2
- **Módulo:** Periodo
- **Integrantes:** Equipo 2

---

# Tabla de contenido

- [1. Resumen](#1-resumen)
- [2. Objetivo y alcance](#2-objetivo-y-alcance)
- [3. Actores y permisos](#3-actores-y-permisos)
- [4. Requerimientos funcionales](#4-requerimientos-funcionales)
- [5. Diagramas UML](#5-diagramas-uml)
- [6. Requerimientos no funcionales](#6-requerimientos-no-funcionales)
- [7. Diccionario de datos](#7-diccionario-de-datos)
- [8. Catálogos y reglas de negocio](#8-catálogos-y-reglas-de-negocio)
- [9. Integración con otros módulos](#9-integración-con-otros-módulos)
- [10. Glosario y abreviaturas](#10-glosario-y-abreviaturas)

---

# 1. Resumen

El **Módulo 10: Periodo** se encarga de administrar los periodos escolares dentro del Sistema de Control Escolar.

Permite registrar nuevos periodos académicos, activarlos, consultar periodos vigentes e históricos y finalizar aquellos que hayan concluido sus operaciones.

También administra dos tipos de ventanas:

- **VentanaCaptura:** establece los intervalos en los que se permite registrar calificaciones.
- **VentanaInscripcion:** establece los intervalos en los que se permite realizar inscripciones.

El módulo proporciona información temporal a otros componentes del sistema, principalmente Inscripciones y Calificaciones.

Su función es controlar los periodos y las fechas en las que se permiten determinadas operaciones académicas, sin realizar directamente dichas operaciones.

---

# 2. Objetivo y alcance

## 2.1. Objetivo general

Gestionar el ciclo de vida de los periodos escolares y las ventanas que regulan las operaciones académicas, garantizando la consistencia de sus fechas, estados y condiciones de disponibilidad.

## 2.2. Objetivos específicos

- Registrar nuevos periodos escolares.
- Verificar la validez de las fechas de inicio y fin.
- Activar periodos escolares previamente registrados.
- Impedir la existencia de más de un periodo activo.
- Consultar periodos activos e históricos.
- Finalizar periodos cuando se cumplan las condiciones de cierre.
- Configurar ventanas de captura de calificaciones.
- Configurar ventanas de inscripción.
- Verificar que las ventanas pertenezcan al periodo correspondiente.
- Evitar traslapes no permitidos entre ventanas.
- Restringir las operaciones administrativas a usuarios autorizados.
- Proporcionar información de periodos y ventanas a otros módulos.

## 2.3. Alcance

El módulo comprende las siguientes funcionalidades:

| ID | Funcionalidad |
|---|---|
| CU01 | Registrar nuevo periodo escolar |
| CU02 | Activar periodo escolar |
| CU03 | Consultar periodo escolar activo o histórico |
| CU04 | Finalizar periodo escolar |
| CU05 | Gestionar ventana de captura |
| CU06 | Gestionar ventana de inscripción |

### Funcionalidades fuera del alcance

El módulo no es responsable de:

- Registrar inscripciones de alumnos.
- Seleccionar materias o grupos.
- Administrar la capacidad de los grupos.
- Registrar o modificar calificaciones.
- Crear o administrar tipos de examen.
- Administrar usuarios, cuentas o roles.
- Generar calendarios de exámenes.
- Crear o modificar asignaturas y planes de estudio.

La administración del periodo y sus ventanas pertenece a Periodo; la ejecución de inscripciones o captura de calificaciones corresponde a los módulos especializados.

## 2.4. Datos y metadatos

| Dato | Descripción | Responsable |
|---|---|---|
| ID del periodo | Identificador interno del periodo escolar | Periodo |
| Clave | Clave única del periodo | Periodo |
| Nombre | Denominación del periodo escolar | Periodo |
| Tipo de periodo | Regular o intersemestral | Periodo |
| Fecha de inicio | Inicio del periodo escolar | Periodo |
| Fecha de fin | Finalización programada del periodo | Periodo |
| Estado del periodo | Planificado, activo o finalizado | Periodo |
| Fecha de creación | Registro temporal de creación | Periodo |
| Ventana de captura | Intervalo para registrar calificaciones | Periodo |
| Ventana de inscripción | Intervalo para realizar inscripciones | Periodo |
| Tipo de examen | Clasificación de evaluación asociada a una ventana de captura | Catálogo externo |

Los datos del periodo y las ventanas se administran internamente.

Los tipos de examen se consultan mediante referencias a su catálogo oficial.

---

# 3. Actores y permisos

## 3.1. Actores

| Actor | Descripción | Participación |
|---|---|---|
| Personal de Control Escolar | Usuario administrativo autorizado | Registra, activa, consulta y finaliza periodos; gestiona las ventanas |
| Profesor | Usuario académico autorizado | Consulta los periodos y las ventanas correspondientes |
| Alumno | Estudiante registrado en el sistema | Consulta periodos y ventanas de inscripción disponibles |

El Personal de Control Escolar es el actor administrativo que aparece en el diagrama de casos de uso.

## 3.2. Validaciones automáticas

El sistema realiza verificaciones durante la administración de periodos y ventanas:

- Validación del rango de fechas de los periodos.
- Verificación de que no exista otro periodo activo.
- Comprobación de restricciones de traslape.
- Verificación de fechas de las ventanas dentro del periodo.
- Evaluación del estado temporal de las ventanas.
- Comprobación de condiciones antes de finalizar un periodo.
- Validación de identidad y permisos del usuario.

Estas verificaciones son responsabilidades internas del sistema y no representan actores adicionales.

## 3.3. Roles y permisos

El módulo utiliza la autenticación y los permisos definidos por el componente responsable de Usuarios.

Los permisos funcionales contemplados son:

| Caso de uso | Control Escolar | Profesor | Alumno |
|---|---|---|---|
| CU01 Registrar periodo | Autoriza escritura | No | No |
| CU02 Activar periodo | Autoriza escritura | No | No |
| CU03 Consultar periodo | Lectura | Lectura | Lectura |
| CU04 Finalizar periodo | Autoriza escritura | No | No |
| CU05 Gestionar VentanaCaptura | Autoriza escritura | Consulta autorizada | No definido |
| CU06 Gestionar VentanaInscripcion | Autoriza escritura | No definido | Consulta autorizada |

Las consultas de las ventanas por Profesor y Alumno corresponden al acceso informativo previsto en la documentación de permisos. No implican autorización para modificar sus fechas.

### Reglas de autorización

1. Solo el Personal de Control Escolar autorizado puede registrar, activar y finalizar periodos.
2. Solo el personal autorizado puede gestionar las ventanas.
3. Profesor y Alumno pueden consultar información conforme a sus permisos.
4. La autenticación y la administración de roles pertenecen al módulo correspondiente.
5. La verificación de permisos debe realizarse antes de ejecutar operaciones protegidas.

---

# 4. Requerimientos funcionales

Cada requerimiento funcional corresponde a un caso de uso del mismo número.

## RF01. Registrar nuevo periodo escolar

El sistema debe permitir al Personal de Control Escolar autorizado registrar un nuevo periodo escolar.

El registro debe incluir:

- Clave del periodo.
- Nombre.
- Tipo de periodo.
- Fecha de inicio.
- Fecha de fin.

El sistema debe comprobar la validez del rango de fechas y las restricciones de traslape aplicables.

Un periodo recién registrado inicia en estado PLANIFICADO, conforme al modelo de clases.

## RF02. Activar periodo escolar

El sistema debe permitir al Personal de Control Escolar autorizado activar un periodo previamente registrado.

Antes de realizar la activación, debe verificar que no exista otro periodo escolar en estado ACTIVO.

Cuando la operación es válida, el periodo cambia de PLANIFICADO a ACTIVO.

Si existe otro periodo activo, el sistema debe rechazar la solicitud e informar el motivo.

## RF03. Consultar periodo escolar activo o histórico

El sistema debe permitir a los usuarios autorizados consultar la información del periodo escolar activo y de los periodos históricos.

La consulta debe proporcionar, cuando corresponda:

- Clave y nombre.
- Tipo de periodo.
- Fechas de inicio y fin.
- Estado del periodo.
- Información general de sus ventanas.

Los periodos finalizados se conservan para consulta histórica.

## RF04. Finalizar periodo escolar

El sistema debe permitir al Personal de Control Escolar autorizado finalizar un periodo escolar.

Antes de finalizarlo, debe comprobar las condiciones de cierre correspondientes.

Las verificaciones contemplan:

- Estado de las ventanas de captura.
- Estado de las ventanas de inscripción.
- Existencia de procesos pendientes que impidan el cierre, conforme a las integraciones disponibles.

Si existen condiciones que bloquean la operación, el sistema debe informar el motivo.

Cuando se cumplen las condiciones, el periodo cambia a FINALIZADO.

## RF05. Gestionar ventanas de captura

El sistema debe permitir al Personal de Control Escolar autorizado configurar y administrar las ventanas destinadas a la captura de calificaciones.

Cada ventana debe asociarse a un periodo escolar y a un tipo de examen.

La configuración debe contemplar:

- Periodo correspondiente.
- Tipo de examen.
- Fecha y hora de inicio.
- Fecha y hora de fin.
- Estado de la ventana.

El sistema debe verificar que las fechas se encuentren dentro del periodo correspondiente y que cumplan las reglas temporales establecidas.

La ventana controla cuándo puede efectuarse la captura, pero las calificaciones se administran en su módulo especializado.

## RF06. Gestionar ventanas de inscripción

El sistema debe permitir al Personal de Control Escolar autorizado configurar y administrar las ventanas de inscripción asociadas a un periodo escolar.

La configuración debe contemplar:

- Periodo correspondiente.
- Modalidad de inscripción.
- Fecha y hora de inicio.
- Fecha y hora de fin.
- Estado de la ventana.

El sistema debe validar que las fechas pertenezcan al periodo escolar y evitar traslapes no permitidos.

El Módulo Inscripciones consulta esta información para verificar si un Alumno puede confirmar su inscripción en el momento solicitado.

## 4.1. Trazabilidad de requerimientos

| Requerimiento | Caso de uso | Evidencia documental |
|---|---|---|
| RF01 | CU01 | Casos de uso, actividades y secuencia CU01 |
| RF02 | CU02 | Casos de uso, actividades y secuencia CU02 |
| RF03 | CU03 | Casos de uso, actividades y secuencia CU03 |
| RF04 | CU04 | Casos de uso, actividades y secuencia CU04 |
| RF05 | CU05 | Casos de uso, actividades, secuencia y estados de VentanaCaptura |
| RF06 | CU06 | Casos de uso, actividades, secuencia y estados de VentanaInscripcion |

---

# 5. Diagramas UML

Los diagramas documentan las funcionalidades, interacciones, procesos, estados y estructuras de datos del Módulo Periodo.

El código fuente de los diagramas se almacena en archivos `.wsd` y sus representaciones gráficas en archivos `.png`.

## 5.1. Diagrama de casos de uso

El diagrama representa los seis casos de uso del módulo.

Identifica al Personal de Control Escolar como responsable de las operaciones administrativas y al Profesor y Alumno como usuarios de consulta.

**Código fuente:**

[n1_m10_periodo_dcu.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dcu.wsd)

**Diagrama:**

![Diagrama de casos de uso de Periodo](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dcu.png)

---


## 5.2. Diagrama de contexto de nivel 1

El diagrama de contexto representa la interacción del Módulo Periodo con los actores y los módulos externos del Sistema de Control Escolar.

Incluye los siguientes elementos:

- Interfaz Web.
- API REST.
- Gestión de periodos escolares.
- Consulta de periodos activos e históricos.
- Gestión de ventanas de captura.
- Gestión de ventanas de inscripción.
- Base de datos de periodos y ventanas.

El Módulo Periodo proporciona información de fechas, estados y ventanas a los módulos que la requieren.

Inscripciones consulta el periodo activo y la ventana de inscripción para verificar si el trámite puede realizarse.

Calificaciones consulta las ventanas de captura para determinar cuándo está permitida la captura de resultados.

El Catálogo de Exámenes proporciona la clasificación utilizada para las ventanas de captura.

**Código fuente:**

[n1_m10_periodo_contexto.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_contexto.wsd)

**Diagrama:**

![Diagrama de contexto de nivel 1 de Periodo](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_contexto.png)


## 5.3. Diagrama de componentes

El diagrama de componentes permitirá identificar la organización interna del Módulo Periodo.

Las responsabilidades contempladas son:

- Interfaz de administración de periodos.
- Servicio de gestión de periodos escolares.
- Gestión de ventanas de captura.
- Gestión de ventanas de inscripción.
- Validación de fechas y estados.
- Persistencia de periodos y ventanas.
- Interfaces de consulta para módulos externos.

**Estado documental:** pendiente de crear e incorporar el diagrama de componentes en archivos `.wsd` y `.png`.

---

## 5.4. Diagramas de actividades

Los diagramas de actividades representan el flujo de operaciones, decisiones y validaciones de cada caso de uso.

### 5.4.1. CU01 — Registrar nuevo periodo escolar

Representa el proceso de captura de datos, verificación de fechas y registro de un nuevo periodo.

**Código fuente:**

[n1_m10_periodo_dac_cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu01.wsd)

**Diagrama:**

![Diagrama de actividades CU01](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu01.png)

### 5.4.2. CU02 — Activar periodo escolar

Representa la comprobación de que no exista otro periodo activo y el cambio de estado del periodo seleccionado.

**Código fuente:**

[n1_m10_periodo_dac_cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu02.wsd)

**Diagrama:**

![Diagrama de actividades CU02](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu02.png)

### 5.4.3. CU03 — Consultar periodo activo o histórico

Representa la búsqueda de periodos y la presentación de la información correspondiente.

**Código fuente:**

[n1_m10_periodo_dac_cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu03.wsd)

**Diagrama:**

![Diagrama de actividades CU03](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu03.png)

### 5.4.4. CU04 — Finalizar periodo escolar

Representa la verificación de las condiciones necesarias para permitir el cierre de un periodo.

**Código fuente:**

[n1_m10_periodo_dac_cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu04.wsd)

**Diagrama:**

![Diagrama de actividades CU04](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu04.png)

### 5.4.5. CU05 — Gestionar ventana de captura

Representa la configuración de fechas y la validación del intervalo destinado a registrar calificaciones.

**Código fuente:**

[n1_m10_periodo_dac_cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu05.wsd)

**Diagrama:**

![Diagrama de actividades CU05](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu05.png)

### 5.4.6. CU06 — Gestionar ventana de inscripción

Representa la configuración de fechas y la validación de los intervalos destinados a la inscripción de alumnos.

**Código fuente:**

[n1_m10_periodo_dac_cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu06.wsd)

**Diagrama:**

![Diagrama de actividades CU06](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu06.png)

---

## 5.5. Diagramas de secuencia

Los diagramas de secuencia representan el intercambio de mensajes entre los actores, la interfaz, el servicio del módulo, las entidades y la base de datos.

### 5.5.1. CU01 — Registrar nuevo periodo escolar

Representa la solicitud de registro, la validación y el almacenamiento del periodo.

**Código fuente:**

[n1_m10_periodo_dse_cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu01.wsd)

**Diagrama:**

![Diagrama de secuencia CU01](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu01.png)

### 5.5.2. CU02 — Activar periodo escolar

Representa la comprobación de periodos activos y la actualización del estado del periodo seleccionado.

**Código fuente:**

[n1_m10_periodo_dse_cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu02.wsd)

**Diagrama:**

![Diagrama de secuencia CU02](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu02.png)

### 5.5.3. CU03 — Consultar periodo activo o histórico

Representa la solicitud de consulta y la recuperación de información de los periodos.

**Código fuente:**

[n1_m10_periodo_dse_cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu03.wsd)

**Diagrama:**

![Diagrama de secuencia CU03](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu03.png)

### 5.5.4. CU04 — Finalizar periodo escolar

Representa la solicitud de cierre, la comprobación de ventanas y procesos pendientes y la actualización del estado.

**Código fuente:**

[n1_m10_periodo_dse_cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu04.wsd)

**Diagrama:**

![Diagrama de secuencia CU04](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu04.png)

### 5.5.5. CU05 — Gestionar ventana de captura

Representa la configuración de fechas, validación del intervalo y almacenamiento de la ventana.

**Código fuente:**

[n1_m10_periodo_dse_cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu05.wsd)

**Diagrama:**

![Diagrama de secuencia CU05](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu05.png)

### 5.5.6. CU06 — Gestionar ventana de inscripción

Representa la configuración de fechas, validación del intervalo y almacenamiento de la ventana de inscripción.

**Código fuente:**

[n1_m10_periodo_dse_cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu06.wsd)

**Diagrama:**

![Diagrama de secuencia CU06](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu06.png)

---

## 5.6. Diagramas de estados

Los diagramas de estados representan el ciclo de vida de las ventanas administradas por el Módulo Periodo.

### 5.6.1. Estados de la ventana de captura

La ventana de captura utiliza los estados:

| Estado | Descripción |
|---|---|
| PROGRAMADA | Las fechas están definidas, pero aún no comienza la captura |
| HABILITADA | Se permite la captura dentro del intervalo autorizado |
| CERRADA | Concluyó el plazo de captura |

La transición principal es:

PROGRAMADA → HABILITADA → CERRADA

**Código fuente:**

[n1_m10_periodo_des_01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_01.wsd)

**Diagrama:**

![Estados de VentanaCaptura](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_01.png)

### 5.6.2. Estados de la ventana de inscripción

El diagrama actual de VentanaInscripcion utiliza los estados:

| Estado | Descripción |
|---|---|
| PROGRAMADA | La ventana se encuentra configurada, pero todavía no inicia |
| HABILITADA | La ventana permite realizar inscripciones durante el intervalo habilitado |
| CERRADA | Concluyó el periodo de inscripción |

La transición representada es:

PROGRAMADA → HABILITADA → CERRADA

**Código fuente:**

[n1_m10_periodo_des_02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_02.wsd)

**Diagrama:**

![Estados de VentanaInscripcion](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_02.png)

---

## 5.7. Diagrama de clases

El diagrama de clases representa las entidades principales del Módulo Periodo, sus atributos, operaciones y relaciones.

### 5.7.1. Clases principales

| Clase | Responsabilidad |
|---|---|
| PeriodoEscolar | Representa el periodo, sus fechas, tipo y estado |
| VentanaCaptura | Administra el intervalo destinado a capturar calificaciones |
| VentanaInscripcion | Administra el intervalo destinado a realizar inscripciones |
| TipoExamen | Representa el catálogo externo utilizado por VentanaCaptura |

### 5.7.2. Enumeraciones

El modelo utiliza:

- TipoPeriodo.
- EstadoPeriodo.
- EstadoVentana.
- ModalidadInscripcion.

### 5.7.3. Relaciones

Un PeriodoEscolar puede contener múltiples ventanas de captura.

Un PeriodoEscolar puede contener múltiples ventanas de inscripción.

Cada VentanaCaptura se relaciona con un tipo de examen del catálogo externo.

Las ventanas pertenecen al periodo que las administra.

**Código fuente:**

[n1_m10_periodo_dc.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dc.wsd)

**Diagrama:**

![Diagrama de clases de Periodo](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dc.png)

---

## 5.8. Diagrama entidad-relación

El diagrama entidad-relación representa las estructuras de datos utilizadas para almacenar los periodos escolares y sus ventanas.

Incluye:

- PeriodoEscolar.
- VentanaCaptura.
- VentanaInscripcion.
- TipoExamen.

La entidad PeriodoEscolar contiene los datos generales del periodo.

VentanaCaptura y VentanaInscripcion almacenan sus respectivos intervalos y estados.

TipoExamen representa un catálogo externo relacionado con las ventanas de captura.

**Código fuente:**

[n1_m10_periodo_der.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_der.wsd)

**Diagrama:**

![Diagrama entidad-relación de Periodo](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_der.png)

---

# 6. Requerimientos no funcionales

## RNF01. Seguridad

Las operaciones administrativas deben estar disponibles únicamente para usuarios autorizados.

## RNF02. Integridad de la información

El sistema debe validar los datos de cada periodo antes de almacenarlos.

## RNF03. Consistencia temporal

Las fechas de inicio y fin de periodos y ventanas deben ser válidas y respetar las restricciones establecidas.

## RNF04. Control de captura

El sistema debe respetar las ventanas de captura configuradas para cada periodo escolar.

## RNF05. Usabilidad

La interfaz debe permitir identificar claramente el periodo activo, los periodos históricos y sus ventanas.

## RNF06. Disponibilidad de consulta

La información de periodos debe estar disponible cuando el sistema se encuentre operativo y el usuario tenga permisos de consulta.

---

# 7. Diccionario de datos

El diccionario describe las entidades y atributos representados en el diagrama entidad-relación del Módulo Periodo.

Los tipos y longitudes corresponden al modelo lógico documentado.

Convenciones:

- **PK:** clave primaria.
- **FK:** clave foránea.
- **UK:** clave única.
- **N/A:** no aplica.
- **Por definir:** comportamiento no especificado por el modelo actual.

## 7.1. Entidad PeriodoEscolar

**Descripción:** almacena los datos generales de cada periodo escolar.

| Campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| id_periodo | INT | N/A | PK | Por definir | Identificador del periodo |
| clave | VARCHAR | 20 | UK | N/A | Clave única |
| nombre | VARCHAR | 100 | No especificada | N/A | Nombre del periodo |
| tipo_periodo | VARCHAR | 20 | Catálogo | N/A | Tipo de periodo |
| fecha_inicio | DATE | N/A | Rango válido | N/A | Fecha inicial |
| fecha_fin | DATE | N/A | Rango válido | N/A | Fecha final |
| estado | VARCHAR | 15 | Catálogo | PLANIFICADO al registrar | Estado del periodo |
| creado_en | TIMESTAMP | N/A | No especificada | Por definir | Fecha de creación |

### Reglas

- La clave del periodo debe ser única.
- La fecha de inicio debe ser anterior a la fecha de fin.
- Solo puede existir un periodo ACTIVO a la vez.
- Un periodo recién registrado inicia en PLANIFICADO.
- Un periodo FINALIZADO se conserva para consulta histórica.

## 7.2. Entidad VentanaCaptura

**Descripción:** representa los intervalos habilitados para la captura de calificaciones.

| Campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| id_ventana_captura | INT | N/A | PK | Por definir | Identificador de la ventana |
| id_periodo | INT | N/A | FK | N/A | Periodo relacionado |
| clave_tipo_examen | VARCHAR | 10 | FK externa | N/A | Tipo de examen |
| fecha_inicio | DATETIME | N/A | Rango válido | N/A | Inicio de captura |
| fecha_fin | DATETIME | N/A | Rango válido | N/A | Fin de captura |
| estado_ventana | VARCHAR | 15 | Catálogo | PROGRAMADA al configurar | Estado de la ventana |

### Reglas

- Cada ventana pertenece a un periodo escolar.
- Sus fechas deben encontrarse dentro del periodo correspondiente.
- Debe relacionarse con un tipo de examen válido.
- Solo permite capturas durante el intervalo autorizado.

## 7.3. Entidad VentanaInscripcion

**Descripción:** representa los intervalos habilitados para realizar inscripciones.

| Campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| id_ventana_inscripcion | INT | N/A | PK | Por definir | Identificador de ventana |
| id_periodo | INT | N/A | FK | N/A | Periodo relacionado |
| modalidad | VARCHAR | 25 | Catálogo | N/A | Modalidad de inscripción |
| fecha_inicio | DATETIME | N/A | Rango válido | N/A | Inicio de inscripción |
| fecha_fin | DATETIME | N/A | Rango válido | N/A | Fin de inscripción |
| estado_ventana | VARCHAR | 15 | Catálogo | PROGRAMADA al configurar | Estado de la ventana |

### Reglas

- Cada ventana pertenece a un periodo escolar.
- Las fechas deben encontrarse dentro del periodo.
- Deben respetarse las restricciones de traslape.
- Inscripciones consulta su vigencia antes de confirmar trámites.

El nombre del estado de disponibilidad debe unificarse entre el diagrama de clases y el diagrama de estados.

## 7.4. Entidad TipoExamen

**Descripción:** catálogo externo utilizado para clasificar las ventanas de captura.

| Campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| clave | VARCHAR | 10 | PK | N/A | Identificador del tipo de examen |
| nombre | VARCHAR | 60 | No especificada | N/A | Nombre del tipo de examen |

Los valores oficiales de TipoExamen pertenecen al módulo responsable del catálogo.

## 7.5. Relaciones entre entidades

| Origen | Cardinalidad | Destino |
|---|---|---|
| PeriodoEscolar | 1 a 0..N | VentanaCaptura |
| PeriodoEscolar | 1 a 0..N | VentanaInscripcion |
| TipoExamen | 1 a 0..N | VentanaCaptura |

Cada VentanaCaptura y VentanaInscripcion corresponde a un único PeriodoEscolar.

## 7.6. Referencias externas

| Campo | Referencia | Responsable |
|---|---|---|
| clave_tipo_examen | TipoExamen | Catálogo de exámenes |

Los periodos y ventanas son responsabilidad del Módulo Periodo.

---

# 8. Catálogos y reglas de negocio

## 8.1. Catálogo TipoPeriodo

| Valor | Descripción |
|---|---|
| REGULAR | Periodo académico regular |
| INTERSEMESTRAL | Periodo académico intersemestral |

## 8.2. Catálogo EstadoPeriodo

| Valor | Descripción |
|---|---|
| PLANIFICADO | Periodo registrado que todavía no se encuentra activo |
| ACTIVO | Periodo habilitado para las operaciones correspondientes |
| FINALIZADO | Periodo cerrado y disponible para consulta histórica |

La transición principal del periodo es:

PLANIFICADO → ACTIVO → FINALIZADO

## 8.3. Catálogo EstadoVentana

El diagrama de clases define:

| Valor | Descripción |
|---|---|
| PROGRAMADA | Ventana configurada que aún no inicia |
| HABILITADA | Ventana dentro del intervalo autorizado |
| CERRADA | Ventana cuyo plazo concluyó |

## 8.4. Catálogo ModalidadInscripcion

| Valor | Descripción |
|---|---|
| ORDINARIA | Modalidad ordinaria de inscripción |
| EXTRAORDINARIA | Modalidad de inscripción a evaluación extraordinaria |
| TITULO_SUFICIENCIA | Modalidad correspondiente a título de suficiencia |

Las modalidades se documentan conforme al diagrama de clases actual. Su integración con los procesos específicos de Inscripciones y Exámenes debe mantenerse coordinada.

## 8.5. Catálogo TipoExamen

El modelo de clases menciona los siguientes ejemplos del catálogo externo:

| Clave | Descripción |
|---|---|
| EX-PAR | Examen parcial |
| EX-ORD | Examen ordinario |
| EX-EXT | Examen extraordinario |
| EX-TS | Examen a título de suficiencia |

La administración del catálogo no pertenece al Módulo Periodo.

## 8.6. Reglas de negocio

| ID | Regla |
|---|---|
| RN01 | Todo periodo debe tener un rango de fechas válido. |
| RN02 | La clave de cada periodo debe ser única. |
| RN03 | Solo puede existir un periodo escolar ACTIVO a la vez. |
| RN04 | Un periodo registrado inicialmente se encuentra PLANIFICADO. |
| RN05 | Un periodo solo debe finalizar cuando se cumplan sus condiciones de cierre. |
| RN06 | Las ventanas deben pertenecer a un periodo escolar. |
| RN07 | Las fechas de una ventana deben encontrarse dentro del periodo correspondiente. |
| RN08 | Deben evitarse los traslapes temporales no permitidos. |
| RN09 | La captura de calificaciones depende de una VentanaCaptura habilitada. |
| RN10 | La confirmación de inscripciones depende de una VentanaInscripcion vigente. |
| RN11 | Las operaciones administrativas requieren permisos autorizados. |
| RN12 | Los periodos finalizados permanecen disponibles para consulta histórica. |

---

# 9. Integración con otros módulos

El Módulo Periodo proporciona información de fechas, estados y ventanas para coordinar las actividades académicas.

| Módulo | Información que recibe de Periodo | Relación |
|---|---|---|
| Inscripciones | Periodo activo y VentanaInscripcion | Verifica que el trámite pueda realizarse |
| Calificaciones | Periodo y VentanaCaptura | Determina cuándo está permitida la captura |
| Calendario de Exámenes | Referencia del periodo escolar | Relaciona la planificación de evaluaciones con el periodo |
| Alumnos | Información del periodo vigente e histórico | Permite contextualizar información académica |
| Catálogo de Exámenes | TipoExamen | Periodo consulta la clasificación de evaluaciones |
| Usuarios / Inicio de Sesión | Identidad y permisos efectivos | Autoriza operaciones administrativas y consultas |

Las integraciones deben ajustarse a los contratos de datos establecidos entre los módulos responsables.

## 9.1. Dependencias funcionales

### Inscripciones

Inscripciones depende de Periodo para conocer:

- Qué periodo escolar está activo.
- Si existe una ventana de inscripción vigente.
- Qué modalidad de inscripción está habilitada.
- Si el trámite puede realizarse en el momento solicitado.

Periodo administra la ventana, mientras que Inscripciones realiza la selección, validación académica y registro de materias y grupos.

### Calificaciones

Calificaciones utiliza la información de las ventanas de captura para determinar si está permitida la captura correspondiente.

Periodo define el intervalo de tiempo, pero no almacena ni modifica las calificaciones de los alumnos.

### Calendario de Exámenes

El calendario puede utilizar la referencia del periodo escolar para relacionar sus fechas de evaluación con un ciclo académico.

Periodo no administra directamente las evaluaciones programadas.

### Catálogo de Exámenes

Periodo utiliza las referencias del catálogo TipoExamen para clasificar las ventanas de captura.

La definición y administración de los tipos de examen corresponde al módulo propietario de ese catálogo.

### Usuarios / Inicio de Sesión

El sistema proporciona la identidad y los permisos del usuario que realiza una operación.

Periodo utiliza esa autorización para permitir o restringir las funciones administrativas.

## 9.2. Consideraciones de integración

- Periodo no administra directamente inscripciones ni calificaciones.
- Los módulos consumidores deben consultar las fechas y estados correspondientes.
- Una ventana vigente no sustituye las demás validaciones de cada módulo.
- La finalización de un periodo debe considerar las restricciones de cierre definidas por el sistema.
- Las reglas de validación deben permanecer coherentes con los diagramas y contratos de los módulos relacionados.

---

# 10. Glosario y abreviaturas

| Término | Descripción |
|---|---|
| PeriodoEscolar | Ciclo académico con fechas y estado definidos |
| TipoPeriodo | Clasificación regular o intersemestral de un periodo |
| EstadoPeriodo | Estado del ciclo de vida de un periodo |
| Periodo activo | Periodo habilitado actualmente para las operaciones correspondientes |
| Periodo histórico | Periodo finalizado que se conserva para consulta |
| VentanaCaptura | Intervalo destinado a registrar calificaciones |
| VentanaInscripcion | Intervalo destinado a realizar inscripciones |
| EstadoVentana | Estado temporal de una ventana |
| TipoExamen | Catálogo externo que clasifica las evaluaciones |
| ModalidadInscripcion | Clasificación del proceso de inscripción habilitado |
| Control Escolar | Actor autorizado para administrar periodos y ventanas |
| Profesor | Actor académico que consulta periodos y ventanas de captura |
| Alumno | Actor que consulta periodos y ventanas de inscripción |
| RF | Requerimiento funcional |
| RNF | Requerimiento no funcional |
| CU | Caso de uso |
| UML | Lenguaje Unificado de Modelado |
| DER | Diagrama entidad-relación |
| PK | Clave primaria |
| FK | Clave foránea |
| UK | Clave única |
| API | Interfaz de programación de aplicaciones |
| BD | Base de datos |
| UI | Interfaz de usuario |


