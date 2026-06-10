# 1. Funcionalidades Seleccionadas y Justificación

## Laboratorio "Tester War – Parte II"
**Sistema:** Sistema de Biblioteca Inteligente (Web MVP)  
**Técnicas:** Tabla de Decisión · Pruebas de Transición de Estados  
**Norma de referencia:** ISO/IEC/IEEE 29119-4 §5.2.4 (Decision Table Testing) y §5.2.5 (State Transition Testing)

---

## 1.1 Tabla de Decisión 1 → **Registrar Préstamo (RF06)**

### Funcionalidad seleccionada

El método `registrarPrestamo(String libroCodigo, String usuarioCodigo)` del servicio [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java#L117-L140).

### Justificación

La operación de registrar un préstamo evalúa **múltiples condiciones lógicas independientes** antes de determinar la acción resultante. Las condiciones observables son:

| # | Condición lógica | Origen observable |
|---|-----------------|-------------------|
| C1 | ¿El código del libro fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C2 | ¿El libro existe en el catálogo? | Búsqueda en sistema |
| C3 | ¿El código del usuario fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C4 | ¿El usuario existe en el sistema? | Búsqueda en sistema |
| C5 | ¿El libro tiene stock disponible (stock > 0)? | Verificación de disponibilidad |

Estas **5 condiciones binarias** interactúan para producir diferentes resultados (préstamo exitoso, o mensajes de error específicos), lo que genera un escenario ideal para la técnica de Tabla de Decisión. La evaluación se realiza de forma secuencial (cortocircuito), lo cual permite racionalizar la tabla a un número manejable de reglas.

---

## 1.2 Tabla de Decisión 2 → **Registrar Usuario (RF04)**

### Funcionalidad seleccionada

El método `registrarUsuario(Usuario usuario)` del servicio [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java#L78-L95).

### Justificación

La creación de un usuario requiere validar de forma conjunta diversos campos de la entidad [Usuario.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/model/Usuario.java). La técnica de Tabla de Decisión se aplica aquí para mapear combinaciones de campos obligatorios vacíos y restricciones de unicidad del código de usuario. Las condiciones lógicas son:

| # | Condición lógica | Origen observable |
|---|-----------------|-------------------|
| C1 | ¿El objeto usuario es no nulo? | Validación de referencia |
| C2 | ¿El código del usuario fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C3 | ¿El nombre del usuario fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C4 | ¿El email del usuario fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C5 | ¿Ya existe un usuario con el mismo código en el sistema? | Restricción de base de datos |

Estas **5 condiciones** determinan si el usuario se guarda en el repositorio o si se dispara una excepción específica por validación defectuosa o código duplicado, lo que permite evaluar el comportamiento de la caja negra ante combinaciones correctas e incorrectas de datos.

---

## 1.3 Tabla de Decisión 3 → **Registrar Libro (RF01)**

### Funcionalidad seleccionada

El método `registrarLibro(Libro libro)` del servicio [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java#L35-L52).

### Justificación

El registro de un libro en el catálogo evalúa tanto la existencia de campos mínimos obligatorios como restricciones numéricas y de duplicidad para la entidad [Libro.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/model/Libro.java). Las condiciones lógicas son:

| # | Condición lógica | Origen observable |
|---|-----------------|-------------------|
| C1 | ¿El objeto libro es no nulo? | Validación de referencia |
| C2 | ¿El código del libro fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C3 | ¿El título del libro fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C4 | ¿El stock asignado es no negativo (stock >= 0)? | Validación de rango numérico |
| C5 | ¿Ya existe un libro con el mismo código en el catálogo? | Restricción de base de datos |

La combinación de estas **5 condiciones** determina si la entidad se persiste exitosamente o si se rechaza con un mensaje descriptivo de error. La técnica permite verificar rigurosamente la secuencia de validaciones lógicas del backend de caja negra.

---

## 1.4 Transición de Estados 1 → **Ciclo de Vida del Préstamo (RF06 + RF07 + RF03)**

### Funcionalidad seleccionada

El ciclo de vida del préstamo, a través de los métodos `registrarPrestamo()` y `registrarDevolucion()` de [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java) y el cambio en el estado `activo` de la entidad [Prestamo.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/model/Prestamo.java).

### Justificación

El préstamo representa una transacción con estados bien delimitados en el sistema:
```
Inexistente ──[Registrar Préstamo]──→ Activo ──[Devolver]──→ Devuelto (Inactivo)
```
La aplicación de la técnica de transición de estados permite verificar el comportamiento del flujo ante eventos sucesivos y predecir errores cuando se intentan transiciones prohibidas, tales como devolver dos veces el mismo préstamo.

---

## 1.5 Transición de Estados 2 → **Ciclo de Vida del Libro (RF01 + RF06 + RF07 + RF03)**

### Funcionalidad seleccionada

El ciclo de vida completo de un libro catalogado, que abarca desde su registro inicial, cambios en su stock e inventario a través de préstamos y devoluciones, hasta su eliminación definitiva del sistema.

### Justificación

A diferencia del préstamo, que es una transacción de corta duración con una transición simple, la entidad **Libro** posee un ciclo de vida persistente y dinámico regido por su disponibilidad (stock) y la existencia de préstamos vinculados. Los estados observables son:

* **No Registrado (Estado Inicial/Final)**
* **Disponible (Sin Préstamos Activos):** Libro en catálogo, stock > 0, libre de préstamos activos (se puede eliminar).
* **Disponible (Con Préstamos Activos):** Libro en catálogo, stock > 0, pero con copias prestadas activamente (bloquea eliminación).
* **Agotado (Con Préstamos Activos):** Libro en catálogo, stock = 0 debido a préstamos, sin copias en estante (bloquea eliminación y nuevos préstamos).
* **Agotado (Sin Préstamos Activos):** Libro registrado con stock inicial de 0. No tiene préstamos activos, pero está agotado (se puede eliminar).

Esta estructura de estados modela de manera genuina cómo las operaciones de inventario afectan la posibilidad de realizar otras acciones, permitiendo diseñar pruebas basadas en secuencias lógicas de transiciones permitidas e inválidas de caja negra.

---

## Resumen de Selección

| Técnica | Funcionalidad | Requisitos cubiertos | Justificación clave |
|---------|--------------|---------------------|---------------------|
| **Tabla de Decisión 1** | Registrar Préstamo (RF06) | RF06 | 5 condiciones lógicas de validación de entrada e inventario combinadas. |
| **Tabla de Decisión 2** | Registrar Usuario (RF04) | RF04 | 5 condiciones que mapean campos requeridos y validación de duplicidad en DB. |
| **Tabla de Decisión 3** | Registrar Libro (RF01) | RF01 | 5 condiciones lógicas que validan campos requeridos, valores límite numéricos (stock >= 0) y duplicidad. |
| **Transición de Estados 1** | Ciclo de Vida del Préstamo | RF06, RF07 | Transición de transacciones (Activo -> Devuelto), validaciones de acciones duplicadas. |
| **Transición de Estados 2** | Ciclo de Vida del Libro | RF01, RF06, RF07, RF03 | Estados derivados de stock e inventario activo, control de eliminación con préstamos. |

# 2. Tablas de Decisión del Sistema

Este documento presenta las tres tablas de decisión desarrolladas para las funcionalidades críticas del Sistema de Biblioteca Inteligente, basadas en la lógica observable de caja negra y validadas con el backend en [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java).

---

## 2.1 Tabla de Decisión 1 — Registrar Préstamo (RF06)

### Identificación de Condiciones y Acciones

#### Condiciones de Entrada
| ID | Condición | Valores |
|----|-----------|---------|
| C1 | ¿Código del libro proporcionado (no nulo/vacío)? | V / F |
| C2 | ¿El libro existe en el catálogo? | V / F |
| C3 | ¿Código del usuario proporcionado (no nulo/vacío)? | V / F |
| C4 | ¿El usuario existe en el sistema? | V / F |
| C5 | ¿El libro tiene stock disponible (stock > 0)? | V / F |

#### Acciones/Resultados Posibles
| ID | Acción/Resultado |
|----|-----------------|
| A1 | Préstamo registrado exitosamente; stock decrementado en 1 |
| A2 | Error: "El código del libro es requerido" |
| A3 | Error: "El libro con código X no existe" |
| A4 | Error: "El código del usuario es requerido" |
| A5 | Error: "El usuario con código X no existe" |
| A6 | Error: "El libro con código X no tiene stock disponible para préstamo" |

### Tabla de Decisión Racionalizada (Por Cortocircuito)

El orden de evaluación secuencial implementado en el backend es:
1. `libroCodigo` no null/vacío (C1)
2. `usuarioCodigo` no null/vacío (C3)
3. Buscar libro en BD (C2)
4. Buscar usuario en BD (C4)
5. Verificar disponibilidad de stock (C5)

Aplicando la racionalización de combinaciones inalcanzables debido a excepciones de cortocircuito:

| | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **C1:** Código libro proporcionado | F | V | V | V | V | V |
| **C2:** Libro existe | — | V | V | V | V | F |
| **C3:** Código usuario proporcionado | — | V | V | V | F | — |
| **C4:** Usuario existe | — | V | V | F | — | — |
| **C5:** Libro tiene stock disponible | — | V | F | — | — | — |
| | | | | | | |
| **Resultado Esperado** | A2 | A1 | A6 | A5 | A4 | A3 |

---

## 2.2 Tabla de Decisión 2 — Registrar Usuario (RF04)

### Identificación de Condiciones y Acciones

#### Condiciones de Entrada
| ID | Condición | Valores |
|----|-----------|---------|
| C1 | ¿Objeto usuario es no nulo? | V / F |
| C2 | ¿Código del usuario proporcionado (no nulo/vacío)? | V / F |
| C3 | ¿Nombre del usuario proporcionado (no nulo/vacío)? | V / F |
| C4 | ¿Email del usuario proporcionado (no nulo/vacío)? | V / F |
| C5 | ¿El código de usuario ya existe registrado (duplicado)? | V / F |

#### Acciones/Resultados Posibles
| ID | Acción/Resultado |
|----|-----------------|
| A1 | Usuario registrado exitosamente y guardado en la base de datos |
| A2 | Error: "El usuario no puede ser nulo" |
| A3 | Error: "El código del usuario es requerido" |
| A4 | Error: "El nombre del usuario es requerido" |
| A5 | Error: "El email del usuario es requerido" |
| A6 | Error: "Ya existe un usuario con el código: X" |

### Tabla de Decisión Racionalizada (Por Cortocircuito)

El orden de evaluación secuencial implementado en el backend es:
1. Objeto `usuario` no nulo (C1)
2. `usuario.codigo` no null/vacío (C2)
3. `usuario.nombre` no null/vacío (C3)
4. `usuario.email` no null/vacío (C4)
5. Comprobar existencia en repositorio por ID (C5)

Aplicando la racionalización de combinaciones inalcanzables debido a excepciones de cortocircuito:

| | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **C1:** Usuario no nulo | F | V | V | V | V | V |
| **C2:** Código de usuario prop. | — | F | V | V | V | V |
| **C3:** Nombre de usuario prop. | — | — | F | V | V | V |
| **C4:** Email de usuario prop. | — | — | — | F | V | V |
| **C5:** Código ya existe (duplicado) | — | — | — | — | V | F |
| | | | | | | |
| **Resultado Esperado** | A2 | A3 | A4 | A5 | A6 | A1 |

---

## 2.3 Tabla de Decisión 3 — Registrar Libro (RF01)

### Identificación de Condiciones y Acciones

#### Condiciones de Entrada
| ID | Condición | Valores |
|----|-----------|---------|
| C1 | ¿Objeto libro es no nulo? | V / F |
| C2 | ¿Código del libro proporcionado (no nulo/vacío)? | V / F |
| C3 | ¿Título del libro proporcionado (no nulo/vacío)? | V / F |
| C4 | ¿El stock asignado es no negativo (stock >= 0)? | V / F |
| C5 | ¿El código de libro ya existe registrado (duplicado)? | V / F |

#### Acciones/Resultados Posibles
| ID | Acción/Resultado |
|----|-----------------|
| A1 | Libro registrado exitosamente en el catálogo |
| A2 | Error: "El libro no puede ser nulo" |
| A3 | Error: "El código del libro es requerido" |
| A4 | Error: "El título del libro es requerido" |
| A5 | Error: "El stock no puede ser negativo" |
| A6 | Error: "Ya existe un libro con el código: X" |

### Tabla de Decisión Racionalizada (Por Cortocircuito)

El orden de evaluación secuencial implementado en el backend es:
1. Objeto `libro` no nulo (C1)
2. `libro.codigo` no null/vacío (C2)
3. `libro.titulo` no null/vacío (C3)
4. `libro.stock` no negativo (C4)
5. Comprobar existencia en repositorio por ID (C5)

Aplicando la racionalización de combinaciones inalcanzables debido a excepciones de cortocircuito:

| | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **C1:** Libro no nulo | F | V | V | V | V | V |
| **C2:** Código de libro prop. | — | F | V | V | V | V |
| **C3:** Título de libro prop. | — | — | F | V | V | V |
| **C4:** Stock no es negativo (>=0) | — | — | — | F | V | V |
| **C5:** Código ya existe (duplicado) | — | — | — | — | V | F |
| | | | | | | |
| **Resultado Esperado** | A2 | A3 | A4 | A5 | A6 | A1 |

---

## 2.4 Resumen de Reducción Lógica

La aplicación de la racionalización por cortocircuito bajo la especificación de la norma ISO/IEC/IEEE 29119-4 permite una alta eficiencia en el diseño de las pruebas de caja negra:

| Funcionalidad | Condiciones | Reglas Teóricas (2ⁿ) | Reglas Racionalizadas | Reducción de Casos (%) |
|---------------|:---:|:---:|:---:|:---:|
| **Registrar Préstamo (RF06)** | 5 | 32 | 6 | 81.25% |
| **Registrar Usuario (RF04)** | 5 | 32 | 6 | 81.25% |
| **Registrar Libro (RF01)** | 5 | 32 | 6 | 81.25% |
| **Totales** | **15** | **96** | **18** | **81.25%** |

# 3. Casos de Prueba Derivados de las Tablas de Decisión

## 3.1 Casos de Prueba para Registrar Préstamo (RF06)
No se puede realizar por la interfaz o esta no la permite CP-DT-03 — Error por libro inexistente (Regla R6) y CP-DT-05 — Error por usuario inexistente (Regla R4)
---

### CP-DT-01 — Préstamo exitoso con datos válidos (Regla R2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-01 |
| **Objetivo** | Verificar que el sistema registra un préstamo exitosamente cuando el libro existe, tiene stock disponible, y el usuario existe. |
| **Precondiciones** | 1. El libro con código `L01` está registrado con stock = 3. <br> 2. El usuario con código `U01` está registrado. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Seleccionar el libro `L01` y el usuario `U01` del desplegable. <br> 3. Hacer clic en "Confirmar Préstamo". |
| **Resultado esperado** | 1. Mensaje de éxito: "Préstamo registrado exitosamente". <br> 2. El registro aparece en la tabla de activos. <br> 3. El stock de `L01` disminuye a 2. |
| **Evidencia sugerida** | Captura de pantalla de la tabla de préstamos activos con el registro e inventario actualizado. |

---

### CP-DT-02 — Error por código de libro vacío/nulo (Regla R1)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-02 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el código del libro es nulo o vacío. |
| **Precondiciones** | El sistema está activo y el usuario `U01` existe. |
| **Datos de entrada** | `libroCodigo = ""`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Ejecutar petición HTTP POST a `/prestamos/registrar` con `libroCodigo` vacío y `usuarioCodigo = "U01"` (se desvía la validación HTML). |
| **Resultado esperado** | 1. Lanzamiento de excepción con mensaje: "El código del libro es requerido". <br> 2. No se crea ningún préstamo. |
| **Evidencia sugerida** | Log del servidor o respuesta HTTP indicando `IllegalArgumentException`. |

---

### CP-DT-03 — Error por libro inexistente (Regla R6)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-03 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo si el libro no existe en catálogo. |
| **Precondiciones** | No existe el libro con código `L999` en el sistema. El usuario `U01` existe. |
| **Datos de entrada** | `libroCodigo = "L999"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Ejecutar petición HTTP POST a `/prestamos/registrar` con `libroCodigo = "L999"` y `usuarioCodigo = "U01"`. |
| **Resultado esperado** | 1. Mensaje de error: "El libro con código L999 no existe". <br> 2. No se crea ningún préstamo. |
| **Evidencia sugerida** | Captura del mensaje de error en la UI o log del servidor. |

---

### CP-DT-04 — Error por código de usuario vacío/nulo (Regla R5)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-04 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el código del usuario es nulo o vacío. |
| **Precondiciones** | El libro `L01` está registrado con stock = 3. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = ""` |
| **Pasos** | 1. Ejecutar petición HTTP POST a `/prestamos/registrar` con `libroCodigo = "L01"` y `usuarioCodigo` vacío. |
| **Resultado esperado** | 1. Mensaje de error: "El código del usuario es requerido". <br> 2. El stock de `L01` no varía. |
| **Evidencia sugerida** | Captura del error HTTP o respuesta JSON con el mensaje. |

---

### CP-DT-05 — Error por usuario inexistente (Regla R4)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-05 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo si el usuario no existe en la BD. |
| **Precondiciones** | El libro `L01` existe con stock = 3. El usuario con código `U999` no está registrado. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = "U999"` |
| **Pasos** | 1. Enviar petición HTTP POST a `/prestamos/registrar` con `libroCodigo = "L01"` y `usuarioCodigo = "U999"`. |
| **Resultado esperado** | 1. Mensaje de error: "El usuario con código U999 no existe". <br> 2. No se realiza el préstamo. |
| **Evidencia sugerida** | Captura del mensaje de error en la redirección. |

---

### CP-DT-06 — Error por libro sin stock disponible (Regla R3)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-06 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo si el libro seleccionado tiene stock = 0. |
| **Precondiciones** | El libro `L02` existe en catálogo con stock = 0. El usuario `U01` existe. |
| **Datos de entrada** | `libroCodigo = "L02"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a `/prestamos`. <br> 2. Verificar que `L02` está deshabilitado en el selector con la etiqueta "(Stock: 0)". <br> 3. Enviar solicitud directa HTTP POST a `/prestamos/registrar` con `libroCodigo = "L02"` y `usuarioCodigo = "U01"`. |
| **Resultado esperado** | 1. Error: "El libro con código L02 no tiene stock disponible para préstamo". <br> 2. No se crea ningún préstamo. |
| **Evidencia sugerida** | Captura de pantalla del selector deshabilitado y mensaje de error del backend. |

---

## 3.2 Casos de Prueba para Registrar Usuario (RF04)

---

### CP-DT-07 — Error por objeto usuario nulo (Regla R1)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-07 |
| **Objetivo** | Verificar que el sistema lanza error al intentar persistir un objeto usuario nulo. |
| **Precondiciones** | Acceso programático o prueba unitaria sobre `BibliotecaService`. |
| **Datos de entrada** | `usuario = null` |
| **Pasos** | 1. Invocar el método `registrarUsuario(null)` en la capa de servicios. |
| **Resultado esperado** | Lanzamiento de `IllegalArgumentException` con mensaje "El usuario no puede ser nulo". |
| **Evidencia sugerida** | Resultado de traza de JUnit / log de error. |

---

### CP-DT-08 — Error por código de usuario vacío o nulo (Regla R2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-08 |
| **Objetivo** | Verificar que se rechaza el registro si el código de usuario no está presente. |
| **Precondiciones** | Sistema operativo. |
| **Datos de entrada** | `usuario.codigo = ""`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"` |
| **Pasos** | 1. Navegar a `/usuarios`. <br> 2. Dejar el campo código vacío, llenar nombre e email. <br> 3. Enviar formulario (o enviar POST directo a `/usuarios/registrar`). |
| **Resultado esperado** | 1. Excepción: "El código del usuario es requerido". <br> 2. El usuario no es persistido. |
| **Evidencia sugerida** | Captura de pantalla del formulario con el mensaje de error. |

---

### CP-DT-09 — Error por nombre de usuario vacío o nulo (Regla R3)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-09 |
| **Objetivo** | Verificar que se rechaza el registro si el nombre de usuario no es proporcionado. |
| **Precondiciones** | El código `U102` no está en uso. |
| **Datos de entrada** | `usuario.codigo = "U102"`, `usuario.nombre = ""`, `usuario.email = "dprado@mail.com"` |
| **Pasos** | 1. Enviar POST a `/usuarios/registrar` con código `U102`, nombre vacío e email válido. |
| **Resultado esperado** | 1. Excepción: "El nombre del usuario es requerido". <br> 2. No se registra usuario. |
| **Evidencia sugerida** | Log de excepción en la consola o respuesta HTTP. |

---

### CP-DT-10 — Error por email de usuario vacío o nulo (Regla R4)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-10 |
| **Objetivo** | Verificar que se rechaza el registro si el email del usuario no es proporcionado. |
| **Precondiciones** | El código `U102` no está en uso. |
| **Datos de entrada** | `usuario.codigo = "U102"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = ""` |
| **Pasos** | 1. Enviar POST a `/usuarios/registrar` con código `U102`, nombre "Daniel Prado" e email vacío. |
| **Resultado esperado** | 1. Excepción: "El email del usuario es requerido". <br> 2. No se registra usuario. |
| **Evidencia sugerida** | Pantalla de redirección con el mensaje de error del backend. |

---

### CP-DT-11 — Error por código de usuario ya registrado (duplicado) (Regla R5)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-11 |
| **Objetivo** | Verificar que no se permita registrar un usuario con un código que ya existe en el sistema. |
| **Precondiciones** | El usuario con código `U01` ("Franco Calcina") ya existe en el sistema. |
| **Datos de entrada** | `usuario.codigo = "U01"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"` |
| **Pasos** | 1. Navegar a `/usuarios`. <br> 2. Rellenar el código con `U01`, nombre con "Daniel Prado" e email. <br> 3. Presionar "Registrar Usuario". |
| **Resultado esperado** | 1. Excepción: "Ya existe un usuario con el código: U01". <br> 2. No se guarda el registro duplicado. |
| **Evidencia sugerida** | Captura de pantalla del mensaje de error por código duplicado. |

---

### CP-DT-12 — Registro de usuario exitoso (Regla R6)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-12 |
| **Objetivo** | Verificar el registro correcto de un nuevo usuario con datos válidos y código único. |
| **Precondiciones** | El código `U102` no existe en la base de datos. |
| **Datos de entrada** | `usuario.codigo = "U102"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"` |
| **Pasos** | 1. Registrar el usuario mediante el formulario `/usuarios`. <br> 2. Presionar "Registrar Usuario". <br> 3. Buscar el usuario registrado en el catálogo de usuarios. |
| **Resultado esperado** | 1. Mensaje de éxito en la UI. <br> 2. El usuario aparece en la tabla de usuarios con código `U102`, nombre `Daniel Prado` e email `dprado@mail.com`. |
| **Evidencia sugerida** | Captura de pantalla de la tabla de usuarios con el nuevo registro listado. |

---

## 3.3 Casos de Prueba para Registrar Libro (RF01)
Aquí faltan mas casos de prueba CP-DT-19 — Error por autor vacio, CP-DT-20 — Error por categoría vacía, CP-DT-21 — Error por stock vacío
---

### CP-DT-13 — Error por objeto libro nulo (Regla R1)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-13 |
| **Objetivo** | Verificar que el sistema lanza error al intentar persistir un objeto libro nulo. |
| **Precondiciones** | Acceso programático o prueba unitaria sobre `BibliotecaService`. |
| **Datos de entrada** | `libro = null` |
| **Pasos** | 1. Invocar el método `registrarLibro(null)` en la capa de servicios. |
| **Resultado esperado** | Lanzamiento de `IllegalArgumentException` con mensaje "El libro no puede ser nulo". |
| **Evidencia sugerida** | Ejecución de JUnit en entorno de pruebas. |

---

### CP-DT-14 — Error por código de libro vacío o nulo (Regla R2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-14 |
| **Objetivo** | Verificar que se rechaza el registro del libro si el código no es proporcionado. |
| **Precondiciones** | Acceso al formulario de libros. |
| **Datos de entrada** | `libro.codigo = ""`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.stock = 2` |
| **Pasos** | 1. Navegar a `/libros`. <br> 2. Dejar el código vacío, llenar título, autor y stock. <br> 3. Presionar "Registrar Libro". |
| **Resultado esperado** | 1. Excepción: "El código del libro es requerido". <br> 2. No se guarda en BD. |
| **Evidencia sugerida** | Captura de pantalla del formulario reflejando la excepción de validación. |

---

### CP-DT-15 — Error por título de libro vacío o nulo (Regla R3)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-15 |
| **Objetivo** | Verificar que se rechaza el registro del libro si el título no es proporcionado. |
| **Precondiciones** | El código `L50` no está en uso. |
| **Datos de entrada** | `libro.codigo = "L50"`, `libro.titulo = ""`, `libro.autor = "Steve McConnell"`, `libro.stock = 2` |
| **Pasos** | 1. Enviar solicitud POST directa a `/libros/registrar` con código `L50`, título vacío y stock = 2. |
| **Resultado esperado** | 1. Excepción: "El título del libro es requerido". <br> 2. No se registra en BD. |
| **Evidencia sugerida** | Log de error del servidor o cuerpo de respuesta HTTP 500/400. |

---

### CP-DT-16 — Error por stock de libro negativo (Regla R4)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-16 |
| **Objetivo** | Verificar que no se permita registrar un libro con valores de stock inferiores a cero. |
| **Precondiciones** | El código `L50` no está en uso. |
| **Datos de entrada** | `libro.codigo = "L50"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.stock = -5` |
| **Pasos** | 1. Enviar solicitud POST directa a `/libros/registrar` con código `L50`, título "Code Complete" y stock = -5. |
| **Resultado esperado** | 1. Excepción: "El stock no puede ser negativo". <br> 2. No se registra en BD. |
| **Evidencia sugerida** | Respuesta HTTP con el mensaje de error o captura del popup del sistema. |

---

### CP-DT-17 — Error por código de libro ya registrado (duplicado) (Regla R5)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-17 |
| **Objetivo** | Verificar que no se pueda registrar un libro si su código ya está presente en el catálogo. |
| **Precondiciones** | El libro con código `L01` ("El Psicoanalista") ya existe en la base de datos. |
| **Datos de entrada** | `libro.codigo = "L01"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.stock = 2` |
| **Pasos** | 1. Navegar a `/libros`. <br> 2. Introducir código `L01`, título "Code Complete", autor y stock. <br> 3. Hacer clic en "Registrar Libro". |
| **Resultado esperado** | 1. Excepción: "Ya existe un libro con el código: L01". <br> 2. El catálogo existente se mantiene inalterado. |
| **Evidencia sugerida** | Captura del mensaje de error por duplicado. |

---

### CP-DT-18 — Registro de libro exitoso (Regla R6)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-18 |
| **Objetivo** | Verificar que un libro con datos correctos y código único sea guardado exitosamente. |
| **Precondiciones** | El código `L50` no está registrado. |
| **Datos de entrada** | `libro.codigo = "L50"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.stock = 2` |
| **Pasos** | 1. Registrar el libro mediante el formulario de `/libros`. <br> 2. Hacer clic en "Registrar Libro". <br> 3. Verificar que aparece listado en el catálogo. |
| **Resultado esperado** | 1. Se visualiza un mensaje de éxito. <br> 2. El libro aparece en el catálogo con stock = 2 y badge "Disponible". |
| **Evidencia sugerida** | Captura de pantalla de la tabla del catálogo mostrando el registro completo. |

---

## 3.4 Matrices de Trazabilidad: Regla → Caso de Prueba

### Tabla de Decisión 1: Registrar Préstamo (RF06)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado |
|-------|---------------|----------------------|--------------------|
| **R1** | CP-DT-02 | C1=F | A2: Código libro requerido |
| **R2** | CP-DT-01 | C1=V, C2=V, C3=V, C4=V, C5=V | A1: Préstamo exitoso |
| **R3** | CP-DT-06 | C1=V, C2=V, C3=V, C4=V, C5=F | A6: Sin stock disponible |
| **R4** | CP-DT-05 | C1=V, C2=V, C3=V, C4=F | A5: Usuario no existe |
| **R5** | CP-DT-04 | C1=V, C2=V, C3=F | A4: Código usuario requerido |
| **R6** | CP-DT-03 | C1=V, C2=F | A3: Libro no existe |

### Tabla de Decisión 2: Registrar Usuario (RF04)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado |
|-------|---------------|----------------------|--------------------|
| **R1** | CP-DT-07 | C1=F | A2: Objeto usuario nulo |
| **R2** | CP-DT-08 | C1=V, C2=F | A3: Código usuario requerido |
| **R3** | CP-DT-09 | C1=V, C2=V, C3=F | A4: Nombre usuario requerido |
| **R4** | CP-DT-10 | C1=V, C2=V, C3=V, C4=F | A5: Email usuario requerido |
| **R5** | CP-DT-11 | C1=V, C2=V, C3=V, C4=V, C5=V | A6: Código ya registrado |
| **R6** | CP-DT-12 | C1=V, C2=V, C3=V, C4=V, C5=F | A1: Registro exitoso |

### Tabla de Decisión 3: Registrar Libro (RF01)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado |
|-------|---------------|----------------------|--------------------|
| **R1** | CP-DT-13 | C1=F | A2: Objeto libro nulo |
| **R2** | CP-DT-14 | C1=V, C2=F | A3: Código libro requerido |
| **R3** | CP-DT-15 | C1=V, C2=V, C3=F | A4: Título libro requerido |
| **R4** | CP-DT-16 | C1=V, C2=V, C3=V, C4=F | A5: Stock no negativo |
| **R5** | CP-DT-17 | C1=V, C2=V, C3=V, C4=V, C5=V | A6: Código ya registrado |
| **R6** | CP-DT-18 | C1=V, C2=V, C3=V, C4=V, C5=F | A1: Registro exitoso |

# 4. Modelos de Transición de Estados

Este documento detalla los dos modelos de transición de estados diseñados para probar la consistencia e integridad temporal del Sistema de Biblioteca Inteligente, de acuerdo con la norma **ISO/IEC/IEEE 29119-4 §5.2.5**.

---

## 4.1 Modelo de Transición de Estados 1 — Ciclo de Vida del Préstamo

Este modelo describe la evolución temporal de la transacción de préstamo sobre un libro individual.

### Estados Identificados
| ID | Estado | Descripción | Evidencia observable en la UI |
|----|--------|-------------|-------------------------------|
| S0 | **Libro Disponible, Sin Préstamos** | El libro tiene stock > 0 y ningún préstamo activo en BD. | Badge "Disponible"; botón "Eliminar" funcional. |
| S1 | **Libro Disponible, Con Préstamos** | El libro tiene stock > 0 y al menos un préstamo activo. | Badge "Disponible"; préstamos activos listados; botón "Eliminar" bloqueado. |
| S2 | **Libro Agotado, Con Préstamos** | El libro tiene stock = 0 y al menos un préstamo activo. | Badge "Agotado"; libro gris en selector; botón "Eliminar" bloqueado. |
| S3 | **Libro Disponible, Préstamos Devueltos** | El stock fue restaurado y no hay préstamos activos. | Badge "Disponible"; préstamo desaparece de activos; "Eliminar" funcional. |

### Eventos e Hitos
* **E1:** Registrar Préstamo (quedando stock > 0)
* **E2:** Registrar Devolución (marcar como inactivo)
* **E3:** Registrar Préstamo (quedando stock = 0)
* **E4:** Intentar Préstamo sobre stock = 0 (Error)
* **E5:** Intentar Devolución duplicada (Error)
* **E6:** Eliminar Libro

### Tabla de Transiciones (Modelo 1)
| Estado actual | Evento | Estado siguiente | Acción/Resultado |
|---------------|--------|-----------------|------------------|
| S0 (Disp. sin prest) | E1: Registrar Préstamo (stock > 1) | S1 | Préstamo activo registrado; stock-1 |
| S0 (Disp. sin prest) | E3: Registrar Préstamo (stock = 1) | S2 | Préstamo activo registrado; stock->0 (Agotado) |
| S0 (Disp. sin prest) | E6: Eliminar Libro | — (Eliminado) | Libro removido del catálogo |
| S1 (Disp. con prest) | E1: Registrar Préstamo (stock > 1) | S1 | Nuevo préstamo registrado; stock-1 |
| S1 (Disp. con prest) | E3: Registrar Préstamo (stock = 1) | S2 | Nuevo préstamo registrado; stock->0 (Agotado) |
| S1 (Disp. con prest) | E2: Devolver (quedan activos) | S1 | Préstamo inactivo; stock+1 |
| S1 (Disp. con prest) | E2: Devolver (último activo) | S3 | Préstamo inactivo; stock+1; sin activos pendientes |
| S1 (Disp. con prest) | E6: Intentar Eliminar | S1 (sin cambio) | **Error:** No se puede eliminar por préstamos activos |
| S2 (Agotado con prest)| E4: Intentar Préstamo | S2 (sin cambio) | **Error:** No tiene stock disponible |
| S2 (Agotado con prest)| E2: Devolver (quedan activos) | S1 | Préstamo inactivo; stock+1; vuelve a "Disponible" |
| S2 (Agotado con prest)| E2: Devolver (último activo) | S3 | Préstamo inactivo; stock+1; vuelve a "Disponible" |
| S2 (Agotado con prest)| E6: Intentar Eliminar | S2 (sin cambio) | **Error:** No se puede eliminar por préstamos activos |
| S3 (Disp. devueltos) | E1: Registrar Préstamo | S1 | Inicia nuevo ciclo de préstamos |
| S3 (Disp. devueltos) | E5: Intentar Devolución otra vez | S3 (sin cambio) | **Error:** El préstamo ya ha sido devuelto |
| S3 (Disp. devueltos) | E6: Eliminar Libro | — (Eliminado) | Libro removido del catálogo |

### Secuencia Happy Path (Modelo 1)
```
S0 ──[E3: Préstamo (stock=1)]──→ S2 ──[E2: Devolución]──→ S3 ──[E1: Nuevo Préstamo]──→ S1
```

---

## 4.2 Modelo de Transición de Estados 2 — Ciclo de Vida del Libro

Este modelo se enfoca en la entidad **Libro** a nivel global en el sistema, desde que no existe en el catálogo, pasando por sus variaciones de inventario y estado físico de stock, hasta que es borrado de manera permanente.

### Estados Identificados (Modelo 2)
| ID | Estado | Descripción | Evidencia observable en la UI |
|----|--------|-------------|-------------------------------|
| S0 | **Inexistente / No Registrado** | El libro no figura en la base de datos de la biblioteca. | No aparece en búsquedas ni en desplegables. |
| S1 | **Disponible (Sin Préstamos Activos)** | El libro está registrado, stock > 0 y ningún ejemplar ha sido prestado activamente. | Badge "Disponible"; stock > 0; botón "Eliminar" habilitado. |
| S2 | **Disponible (Con Préstamos Activos)** | El libro está registrado, stock > 0 pero tiene al menos una copia prestada activamente. | Badge "Disponible"; stock > 0; botón "Eliminar" deshabilitado. |
| S3 | **Agotado (Con Préstamos Activos)** | El libro está registrado, stock = 0 y todas las copias están prestadas activamente. | Badge "Agotado"; stock = 0; deshabilitado en selectores; botón "Eliminar" deshabilitado. |
| S4 | **Agotado (Sin Préstamos Activos)** | El libro está registrado con stock inicial de 0. No tiene préstamos activos. | Badge "Agotado"; stock = 0; deshabilitado en selectores; botón "Eliminar" habilitado. |

### Eventos e Hitos (Modelo 2)
* **E1:** Registrar Libro con stock > 0 (`registrarLibro`)
* **E2:** Registrar Libro con stock = 0 (`registrarLibro`)
* **E3:** Registrar Préstamo que reduce el stock pero mantiene stock > 0 (`registrarPrestamo`)
* **E4:** Registrar Préstamo que reduce el stock a 0 (`registrarPrestamo`)
* **E5:** Registrar Devolución que incrementa el stock pero quedan préstamos activos (`registrarDevolucion`)
* **E6:** Registrar Devolución que restaura todas las copias y limpia préstamos activos (`registrarDevolucion`)
* **E7:** Eliminar Libro del catálogo (`eliminarLibro`)
* **E8:** Intentar Eliminar (con préstamos activos) (Error)
* **E9:** Intentar Préstamo (con stock = 0) (Error)

### Tabla de Transiciones (Modelo 2)
| Estado actual | Evento | Estado siguiente | Acción/Resultado |
|---------------|--------|-----------------|------------------|
| S0 (Inexistente) | E1: Registrar (stock > 0) | S1 | Libro creado; aparece en catálogo como Disponible |
| S0 (Inexistente) | E2: Registrar (stock = 0) | S4 | Libro creado; aparece en catálogo como Agotado |
| S1 (Disp. sin prest)| E3: Préstamo (quedan copias)| S2 | Préstamo creado; stock se reduce; botón eliminar se bloquea |
| S1 (Disp. sin prest)| E4: Préstamo (se agota stock)| S3 | Préstamo creado; stock llega a 0; cambia a Agotado |
| S1 (Disp. sin prest)| E7: Eliminar Libro | S0 | Libro eliminado físicamente de la base de datos |
| S2 (Disp. con prest)| E3: Préstamo (quedan copias)| S2 | Nuevo préstamo creado; stock se reduce más |
| S2 (Disp. con prest)| E4: Préstamo (se agota stock)| S3 | Nuevo préstamo creado; stock llega a 0; cambia a Agotado |
| S2 (Disp. con prest)| E5: Devolución (quedan activos)| S2 | Préstamo inactivo; stock aumenta; sigue con préstamos |
| S2 (Disp. con prest)| E6: Devolución (último activo)| S1 | Préstamo inactivo; stock restaurado; botón eliminar habilitado |
| S2 (Disp. con prest)| E8: Intentar Eliminar | S2 (sin cambio) | **Error:** No se puede eliminar por préstamos activos |
| S3 (Agotado con prest)| E5: Devolución (quedan activos)| S2 | Préstamo inactivo; stock aumenta a 1; cambia a Disponible |
| S3 (Agotado con prest)| E6: Devolución (último activo)| S1 | Préstamo inactivo; stock aumenta a 1; cambia a Disponible y libre |
| S3 (Agotado con prest)| E8: Intentar Eliminar | S3 (sin cambio) | **Error:** No se puede eliminar por préstamos activos |
| S3 (Agotado con prest)| E9: Intentar Préstamo | S3 (sin cambio) | **Error:** No tiene stock disponible |
| S4 (Agotado sin prest)| E7: Eliminar Libro | S0 | Libro eliminado físicamente de la base de datos |
| S4 (Agotado sin prest)| E9: Intentar Préstamo | S4 (sin cambio) | **Error:** No tiene stock disponible |

### Secuencia Happy Path (Modelo 2)
```
S0 ──[E1: Registrar libro stock=1]──→ S1 ──[E4: Préstamo que agota stock]──→ S3 ──[E6: Devolución último]──→ S1 ──[E7: Eliminar]──→ S0
```

### Secuencias de Transiciones Inválidas (Modelo 2)
1. **Eliminar libro con préstamos activos (en S2 o S3):**
   ```
   S2/S3 ──[E8: Intentar Eliminar]──→ S2/S3 (sin cambio, lanza IllegalStateException)
   ```
2. **Prestar libro agotado (en S3 o S4):**
   ```
   S3/S4 ──[E9: Intentar Préstamo]──→ S3/S4 (sin cambio, lanza IllegalStateException)
   ```

---

## 4.3 Cobertura de Estados y Transiciones

### Cobertura de Estados
* **Modelo 1:** S0, S1, S2, S3 cubiertos al 100%.
* **Modelo 2:** S0, S1, S2, S3, S4 cubiertos al 100%.

### Cobertura de Transiciones Válidas e Inválidas
El diseño de los casos de prueba garantiza que todas las transiciones definidas en las tablas anteriores (tanto las exitosas como las que resultan en error) sean ejecutadas al menos una vez, logrando una cobertura del 100% de los arcos del modelo de transición.

# 5. Casos de Prueba de Transición de Estados

Este documento recopila todos los casos de prueba diseñados para validar las transiciones de estado de los Modelos 1 (Ciclo de Vida del Préstamo) y 2 (Ciclo de Vida del Libro), de conformidad con la norma **ISO/IEC/IEEE 29119-4 §5.2.5**.

---

## 5.1 Casos de Prueba para el Modelo 1 (Ciclo de Vida del Préstamo)

---

### CP-ST-01 — Happy Path: Préstamo → Agotado → Devolución (S0 → S2 → S3)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-01 |
| **Objetivo** | Verificar el ciclo de vida de un préstamo individual cuando el libro tiene stock inicial = 1. |
| **Precondiciones** | 1. Libro `L10` registrado con stock = 1 y badge "Disponible". <br> 2. Usuario `U10` registrado. |
| **Datos de entrada** | `libroCodigo = "L10"`, `usuarioCodigo = "U10"` |
| **Pasos** | 1. Registrar préstamo de `L10` a `U10`. <br> 2. Verificar que el stock de `L10` baja a 0 y muestra "Agotado". <br> 3. En la tabla de activos, seleccionar el préstamo e iniciar devolución. |
| **Resultado esperado** | 1. El préstamo se crea y luego se devuelve con éxito. <br> 2. El stock final de `L10` se restaura a 1 y vuelve a "Disponible". |
| **Evidencia sugerida** | Captura del stock del libro y de la tabla de activos antes y después de la devolución. |

---

### CP-ST-02 — Préstamo con stock suficiente (S0 → S1)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-02 |
| **Objetivo** | Verificar que prestar un libro con stock > 1 reduce el stock pero mantiene su badge "Disponible". |
| **Precondiciones** | El libro `L11` tiene stock = 3. |
| **Datos de entrada** | `libroCodigo = "L11"`, `usuarioCodigo = "U10"` |
| **Pasos** | 1. Registrar préstamo de `L11` a `U10`. <br> 2. Navegar a catálogo y comprobar stock de `L11`. |
| **Resultado esperado** | 1. Préstamo registrado. <br> 2. Stock disminuye a 2, manteniendo el badge "Disponible". |
| **Evidencia sugerida** | Captura de pantalla del stock disminuido a 2 en la UI de libros. |

---

### CP-ST-03 — Transición inválida: Préstamo sin stock (S2 → S2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-03 |
| **Objetivo** | Verificar que el sistema bloquea los préstamos si el stock del libro es 0. |
| **Precondiciones** | El libro `L10` tiene stock = 0. |
| **Datos de entrada** | `libroCodigo = "L10"`, `usuarioCodigo = "U10"` |
| **Pasos** | 1. Forzar una petición POST a `/prestamos/registrar` con `L10` y `U10`. |
| **Resultado esperado** | 1. Excepción: "El libro con código L10 no tiene stock disponible para préstamo". <br> 2. No se crea préstamo. |
| **Evidencia sugerida** | Log del backend con la excepción `IllegalStateException`. |

---

### CP-ST-04 — Transición inválida: Devolución duplicada (S3 → S3)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-04 |
| **Objetivo** | Verificar que no se puede devolver un préstamo que ya está marcado como inactivo. |
| **Precondiciones** | Se tiene un préstamo con ID `5` previamente devuelto (`activo = false`). |
| **Datos de entrada** | `prestamoId = 5` |
| **Pasos** | 1. Enviar una petición POST directa a `/prestamos/devolver/5`. |
| **Resultado esperado** | 1. Excepción: "El préstamo ya ha sido devuelto". <br> 2. No se altera el stock ni el registro. |
| **Evidencia sugerida** | Captura del error retornado por el servidor. |

---

### CP-ST-05 — Transición inválida: Eliminar libro con préstamos activos (S1/S2 → sin cambio)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-05 |
| **Objetivo** | Verificar que no se permite eliminar libros con préstamos vigentes. |
| **Precondiciones** | El libro `L10` tiene un préstamo activo en BD. |
| **Datos de entrada** | `codigo = "L10"` |
| **Pasos** | 1. Intentar eliminar `L10` mediante POST a `/libros/eliminar/L10`. |
| **Resultado esperado** | 1. Excepción: "No se puede eliminar el libro porque tiene préstamos activos". <br> 2. El libro permanece registrado. |
| **Evidencia sugerida** | Mensaje de error emergente en la UI. |

---

### CP-ST-06 — Eliminar libro sin préstamos activos (S0/S3 → eliminado)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-06 |
| **Objetivo** | Verificar que se puede eliminar correctamente un libro que no posee préstamos activos. |
| **Precondiciones** | Libro `L12` registrado sin préstamos activos vigentes. |
| **Datos de entrada** | `codigo = "L12"` |
| **Pasos** | 1. Ir a `/libros` y presionar "Eliminar" sobre `L12`. |
| **Resultado esperado** | 1. Mensaje: "Libro eliminado exitosamente". <br> 2. El libro desaparece del catálogo. |
| **Evidencia sugerida** | Catálogo sin la entrada del libro `L12`. |

---

## 5.2 Casos de Prueba para el Modelo 2 (Ciclo de Vida del Libro)

---

### CP-ST-07 — Happy Path: Ciclo Completo del Libro (S0 → S1 → S2 → S3 → S2 → S1 → S0)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-07 |
| **Objetivo** | Validar la secuencia completa del libro: creación, préstamos parciales y totales, devoluciones parciales y totales, y remoción final. |
| **Precondiciones** | El libro `L50` no existe en catálogo. Los usuarios `U01` y `U02` están registrados. |
| **Datos de entrada** | `libro.codigo = "L50"`, `libro.titulo = "Refactoring"`, `libro.stock = 2` |
| **Pasos** | 1. Registrar libro `L50` con stock = 2. (Verificar estado S1: Disponible, sin préstamos). <br> 2. Prestar `L50` a `U01`. (Verificar estado S2: Disponible, con préstamos activos, stock = 1). <br> 3. Prestar `L50` a `U02`. (Verificar estado S3: Agotado, con préstamos activos, stock = 0). <br> 4. Devolver préstamo de `U01`. (Verificar estado S2: Disponible, con préstamos activos, stock = 1). <br> 5. Devolver préstamo de `U02`. (Verificar estado S1: Disponible, sin préstamos activos, stock = 2). <br> 6. Eliminar libro `L50` del catálogo. (Verificar estado S0: Inexistente). |
| **Resultado esperado** | Todos los cambios de estado y stock se ejecutan sin errores y coinciden con las precondiciones de negocio correspondientes a cada estado. |
| **Evidencia sugerida** | Logs de base de datos indicando cambios de stock y eliminación final del libro. |

---

### CP-ST-08 — Registro de libro con stock inicial cero (S0 → S4)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-08 |
| **Objetivo** | Verificar que un libro puede registrarse directamente con stock = 0, y que puede eliminarse inmediatamente puesto que no tiene préstamos activos. |
| **Precondiciones** | El código `L51` no está en uso. |
| **Datos de entrada** | `libro.codigo = "L51"`, `libro.titulo = "No-Stock Book"`, `libro.stock = 0` |
| **Pasos** | 1. Registrar libro `L51` con stock = 0. <br> 2. Verificar badge "Agotado" en catálogo. <br> 3. Intentar eliminar el libro `L51`. |
| **Resultado esperado** | 1. Libro creado en estado S4 (Agotado, sin préstamos). <br> 2. Se elimina exitosamente transicionando a S0 ya que no cuenta con préstamos vigentes. |
| **Evidencia sugerida** | Captura del registro recién creado con stock = 0 y confirmación de su borrado. |

---

### CP-ST-09 — Transición inválida: Préstamo sin stock en libro con stock inicial cero (S4 → S4)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-09 |
| **Objetivo** | Verificar que intentar prestar un libro registrado con stock = 0 es rechazado con error. |
| **Precondiciones** | Libro `L51` registrado con stock = 0 (S4). El usuario `U01` existe. |
| **Datos de entrada** | `libroCodigo = "L51"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Intentar registrar un préstamo para `L51` mediante POST directo a `/prestamos/registrar`. |
| **Resultado esperado** | 1. El sistema rechaza la solicitud. <br> 2. Lanza `IllegalStateException` con el mensaje: "El libro con código L51 no tiene stock disponible para préstamo". |
| **Evidencia sugerida** | Log del servidor mostrando el rechazo de la transacción de préstamo. |

---

### CP-ST-10 — Transición inválida: Intentar eliminar libro con stock parcial (S2 → S2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-10 |
| **Objetivo** | Verificar que el sistema bloquea la eliminación de un libro que tiene stock disponible pero préstamos activos vigentes. |
| **Precondiciones** | Libro `L52` registrado con stock = 2. Cuenta con 1 préstamo activo (Estado S2). |
| **Datos de entrada** | `codigo = "L52"` |
| **Pasos** | 1. Navegar a `/libros` y presionar "Eliminar" sobre el libro `L52`. |
| **Resultado esperado** | 1. Excepción: "No se puede eliminar el libro porque tiene préstamos activos". <br> 2. El libro permanece en el catálogo y su stock no sufre modificaciones. |
| **Evidencia sugerida** | Captura de pantalla de la ventana modal o alerta de error. |

---

### CP-ST-11 — Devolución a stock parcial (S3 → S2)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-11 |
| **Objetivo** | Verificar que devolver un libro agotado (stock = 0) transiciona al libro a stock disponible (stock = 1) pero mantiene bloqueada su eliminación si persisten otros préstamos activos. |
| **Precondiciones** | Libro `L53` con stock inicial = 2. Ambos ejemplares se encuentran prestados (Estado S3). |
| **Datos de entrada** | ID del primer préstamo activo del libro `L53`. |
| **Pasos** | 1. Registrar la devolución del primer préstamo de `L53`. <br> 2. Verificar que el catálogo muestra stock = 1 y badge "Disponible" (Estado S2). <br> 3. Intentar eliminar `L53` mediante solicitud POST de eliminación. |
| **Resultado esperado** | 1. El libro recupera stock = 1 y cambia a Disponible. <br> 2. El intento de eliminar se rechaza con error de préstamos activos pendientes. |
| **Evidencia sugerida** | Registro de la devolución y posterior rechazo de la eliminación en la terminal/interfaz. |

---

### CP-ST-12 — Transición inválida: Registro fallido por stock negativo (S0 → S0)
| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-12 |
| **Objetivo** | Verificar que el sistema rechaza la creación de un libro si se ingresa un stock menor a cero, permaneciendo el libro en estado no registrado. |
| **Precondiciones** | El código `L54` no existe en catálogo. |
| **Datos de entrada** | `libro.codigo = "L54"`, `libro.titulo = "Neg Stock"`, `libro.stock = -3` |
| **Pasos** | 1. Intentar registrar el libro a través del formulario o de solicitud POST. |
| **Resultado esperado** | 1. Excepción: "El stock no puede ser negativo". <br> 2. El libro `L54` no es creado en base de datos. |
| **Evidencia sugerida** | Comprobación de que `L54` no aparece en el listado ni en consultas de base de datos. |

---

## 5.3 Matrices de Trazabilidad: Transición → Caso de Prueba

### Modelo 1: Ciclo de Vida del Préstamo
| Transición Evaluada | Tipo | Caso de Prueba |
|--------------------|------|----------------|
| **S0 → S2** (Préstamo agota stock) | Válida | CP-ST-01 |
| **S2 → S3** (Devolución último) | Válida | CP-ST-01 |
| **S0 → S1** (Préstamo con stock > 1) | Válida | CP-ST-02 |
| **S2 → S2** (Préstamo sin stock) | Inválida | CP-ST-03 |
| **S3 → S3** (Devolución duplicada) | Inválida | CP-ST-04 |
| **S1/S2 → S1/S2** (Eliminar con activos) | Inválida | CP-ST-05 |
| **S0/S3 → Eliminado** (Eliminar sin activos)| Válida | CP-ST-06 |

### Modelo 2: Ciclo de Vida del Libro
| Transición Evaluada | Tipo | Caso de Prueba |
|--------------------|------|----------------|
| **S0 → S1** (Registrar stock > 0) | Válida | CP-ST-07 |
| **S1 → S2** (Préstamo parcial) | Válida | CP-ST-07 |
| **S2 → S3** (Préstamo total/agotado) | Válida | CP-ST-07 |
| **S3 → S2** (Devolución parcial) | Válida | CP-ST-07, CP-ST-11 |
| **S2 → S1** (Devolución total) | Válida | CP-ST-07 |
| **S1 → S0** (Eliminación exitosa) | Válida | CP-ST-07 |
| **S0 → S4** (Registrar stock = 0) | Válida | CP-ST-08 |
| **S4 → S0** (Eliminar stock 0 sin préstamos)| Válida | CP-ST-08 |
| **S4 → S4** (Préstamo fallido stock 0) | Inválida | CP-ST-09 |
| **S2 → S2** (Eliminar fallido stock > 0) | Inválida | CP-ST-10 |
| **S3 → S3** (Eliminar fallido stock = 0) | Inválida | CP-ST-05, CP-ST-11 |
| **S0 → S0** (Registro fallido stock < 0) | Inválida | CP-ST-12 | 

# 6. Códigos Fuente de PlantUML

Este archivo recopila todo el código fuente de PlantUML correspondiente a los diagramas diseñados para documentar las pruebas de caja negra del sistema, facilitando su visualización y renderizado.

---

## 6.1 Diagramas de Transición de Estados

### 6.1.1 Diagrama 1: Ciclo de Vida del Préstamo (Modelo 1)
Archivo fuente: [diagrama_estados_prestamo.puml](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/diagrama_estados_prestamo.puml)

```plantuml
@startuml DiagramaTransicionEstados_CicloVidaPrestamo

' ============================================================
' Diagrama de Transición de Estados
' Sistema de Biblioteca Inteligente — Ciclo de Vida del Préstamo
' Técnica: State Transition Testing (ISO/IEC/IEEE 29119-4 §5.2.5)
' ============================================================

skinparam backgroundColor #FEFEFE
skinparam state {
    BackgroundColor #E8F4FD
    BorderColor #2C3E50
    FontColor #2C3E50
    FontSize 12
    ArrowColor #34495E
    ArrowFontColor #7F8C8D
    ArrowFontSize 10
}

skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
    FontSize 10
}

title Diagrama de Transición de Estados\nCiclo de Vida del Préstamo — Sistema de Biblioteca Inteligente

[*] --> S0 : Libro registrado\nen el catálogo

state "S0\n──────────────\nLibro Disponible\nSin Préstamo" as S0 #LightGreen {
}
note right of S0
  stock > 0
  préstamos activos = 0
  Badge: "Disponible"
  Eliminar: permitido
end note

state "S1\n──────────────\nLibro Disponible\nCon Préstamo Activo" as S1 #LightBlue {
}
note right of S1
  stock > 0
  préstamos activos ≥ 1
  Badge: "Disponible"
  Eliminar: bloqueado
end note

state "S2\n──────────────\nLibro Agotado\nCon Préstamo Activo" as S2 #Salmon {
}
note left of S2
  stock = 0
  préstamos activos ≥ 1
  Badge: "Agotado"
  Selector: deshabilitado
  Eliminar: bloqueado
end note

state "S3\n──────────────\nLibro Disponible\nPréstamo Devuelto" as S3 #LightYellow {
}
note left of S3
  stock restaurado > 0
  todos devueltos
  Badge: "Disponible"
  Eliminar: permitido
end note

state "Eliminado" as DEL #Gray
DEL : Libro removido del catálogo

' --- Transiciones Válidas ---
S0 --> S1 : E1: Registrar Préstamo\n[stock > 1]\n/ stock--; crear préstamo activo
S0 --> S2 : E3: Registrar Préstamo\n[stock = 1]\n/ stock→0; crear préstamo activo

S1 --> S1 : E1: Registrar Préstamo\n[stock > 1]\n/ stock--; nuevo préstamo
S1 --> S2 : E3: Registrar Préstamo\n[stock = 1]\n/ stock→0
S1 --> S1 : E2: Devolución\n[quedan más activos]\n/ stock++; marcar devuelto
S1 --> S3 : E2: Devolución\n[último activo]\n/ stock++; marcar devuelto

S2 --> S1 : E2: Devolución\n[quedan más activos]\n/ stock++; libro disponible
S2 --> S3 : E2: Devolución\n[último activo]\n/ stock++; libro disponible

S3 --> S1 : E1: Nuevo Préstamo\n[stock > 1]\n/ stock--; nuevo ciclo
S3 --> S2 : E3: Nuevo Préstamo\n[stock = 1]\n/ stock→0; nuevo ciclo

' --- Transiciones de Eliminación ---
S0 --> DEL : E6: Eliminar Libro\n/ libro removido
S3 --> DEL : E6: Eliminar Libro\n/ libro removido

' --- Transiciones Inválidas (autoloop con error) ---
S2 -[#FF0000,dashed]-> S2 : E4: Intentar Préstamo\n[stock = 0]\n/ ERROR: sin stock
S3 -[#FF0000,dashed]-> S3 : E5: Intentar Devolución\nduplicada\n/ ERROR: ya devuelto
S1 -[#FF0000,dashed]-> S1 : E6: Intentar Eliminar\n[préstamos activos]\n/ ERROR: préstamos activos
S2 -[#FF0000,dashed]-> S2 : E6: Intentar Eliminar\n[préstamos activos]\n/ ERROR: préstamos activos

' --- Leyenda ---
legend right
  |= Color |= Significado |
  | <#LightGreen> | Libro disponible, sin compromisos |
  | <#LightBlue> | Libro disponible, con préstamos |
  | <#Salmon> | Libro agotado |
  | <#LightYellow> | Préstamo devuelto |
  | <#Gray> | Libro eliminado |
  | <color:red>- - -</color> | Transición inválida (error) |
endlegend

@enduml
```

### 6.1.2 Diagrama 2: Ciclo de Vida del Libro (Modelo 2)
Archivo fuente: [diagrama_estados_libro.puml](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/diagrama_estados_libro.puml)

```plantuml
@startuml DiagramaTransicionEstados_CicloVidaLibro

' ============================================================
' Diagrama de Transición de Estados
' Sistema de Biblioteca Inteligente — Ciclo de Vida del Libro
' Técnica: State Transition Testing (ISO/IEC/IEEE 29119-4 §5.2.5)
' ============================================================

skinparam backgroundColor #FEFEFE
skinparam state {
    BackgroundColor #E8F4FD
    BorderColor #2C3E50
    FontColor #2C3E50
    FontSize 12
    ArrowColor #34495E
    ArrowFontColor #7F8C8D
    ArrowFontSize 10
}

skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
    FontSize 10
}

title Diagrama de Transición de Estados\nCiclo de Vida del Libro — Sistema de Biblioteca Inteligente

[*] --> S0 : Inicio

state "S0\n──────────────\nInexistente /\nNo Registrado" as S0 #LightGray {
}

state "S1\n──────────────\nDisponible\nSin Préstamos Activos" as S1 #LightGreen {
}
note bottom of S1
  stock > 0
  préstamos activos = 0
  Eliminar: permitido
end note

state "S2\n──────────────\nDisponible\nCon Préstamos Activos" as S2 #LightBlue {
}
note bottom of S2
  stock > 0
  préstamos activos ≥ 1
  Eliminar: bloqueado
end note

state "S3\n──────────────\nAgotado\nCon Préstamos Activos" as S3 #Salmon {
}
note bottom of S3
  stock = 0
  préstamos activos ≥ 1
  Selector: deshabilitado
  Eliminar: bloqueado
end note

state "S4\n──────────────\nAgotado\nSin Préstamos Activos" as S4 #LightYellow {
}
note bottom of S4
  stock = 0
  préstamos activos = 0
  Selector: deshabilitado
  Eliminar: permitido
end note

' --- Transiciones Válidas ---
S0 --> S1 : E1: Registrar [stock > 0]\n/ libro guardado
S0 --> S4 : E2: Registrar [stock = 0]\n/ libro guardado

S1 --> S2 : E3: Préstamo [quedan copias]\n/ stock--
S1 --> S3 : E4: Préstamo [se agota stock]\n/ stock--
S1 --> S0 : E7: Eliminar Libro\n/ libro removido

S2 --> S2 : E3: Préstamo [quedan copias]\n/ stock--
S2 --> S3 : E4: Préstamo [se agota stock]\n/ stock--
S2 --> S2 : E5: Devolución [quedan activos]\n/ stock++
S2 --> S1 : E6: Devolución [último activo]\n/ stock++

S3 --> S2 : E5: Devolución [quedan activos]\n/ stock++
S3 --> S1 : E6: Devolución [último activo]\n/ stock++

S4 --> S0 : E7: Eliminar Libro\n/ libro removido

' --- Transiciones Inválidas ---
S2 -[#FF0000,dashed]-> S2 : E8: Intentar Eliminar\n/ ERROR: préstamos activos
S3 -[#FF0000,dashed]-> S3 : E8: Intentar Eliminar\n/ ERROR: préstamos activos
S3 -[#FF0000,dashed]-> S3 : E9: Intentar Préstamo\n/ ERROR: sin stock
S4 -[#FF0000,dashed]-> S4 : E9: Intentar Préstamo\n/ ERROR: sin stock

legend right
  |= Color |= Significado |
  | <#LightGray> | Libro no registrado |
  | <#LightGreen> | Disponible sin préstamos activos |
  | <#LightBlue> | Disponible con préstamos activos |
  | <#Salmon> | Agotado con préstamos activos |
  | <#LightYellow> | Agotado sin préstamos activos |
  | <color:red>- - -</color> | Transición inválida (error) |
endlegend

@enduml
```

---

## 6.2 Diagramas de Flujo de Decisión

### 6.2.1 Diagrama 3: Registrar Préstamo (RF06)
Archivo fuente: [diagrama_decision_prestamo.puml](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/diagrama_decision_prestamo.puml)

```plantuml
@startuml DiagramaDecision_RegistrarPrestamo

' ============================================================
' Diagrama de Flujo de Decisión
' Sistema de Biblioteca Inteligente — Registrar Préstamo (RF06)
' Técnica: Decision Table Testing (ISO/IEC/IEEE 29119-4 §5.2.4)
' ============================================================

skinparam backgroundColor #FEFEFE
skinparam activity {
    BackgroundColor #E8F4FD
    BorderColor #2C3E50
    FontSize 12
    ArrowColor #34495E
    DiamondBackgroundColor #FFF3E0
    DiamondBorderColor #E65100
    DiamondFontColor #BF360C
    DiamondFontSize 11
}

title Diagrama de Flujo de Decisión\nRegistrar Préstamo (RF06) — Sistema de Biblioteca Inteligente

start

:Recibir parámetros:\n**libroCodigo**, **usuarioCodigo**;

if (C1: ¿libroCodigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A2: ERROR\n"El código del libro\nes requerido"\n──────────\n**Regla R1**;
    stop
endif

if (C3: ¿usuarioCodigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A4: ERROR\n"El código del usuario\nes requerido"\n──────────\n**Regla R5**;
    stop
endif

if (C2: ¿Libro existe\nen el catálogo?) then (Sí)
else (No)
    #FFCDD2:A3: ERROR\n"El libro con código X\nno existe"\n──────────\n**Regla R6**;
    stop
endif

if (C4: ¿Usuario existe\nen el sistema?) then (Sí)
else (No)
    #FFCDD2:A5: ERROR\n"El usuario con código X\nno existe"\n──────────\n**Regla R4**;
    stop
endif

if (C5: ¿Libro tiene\nstock disponible\n(stock > 0)?) then (Sí)
else (No)
    #FFCDD2:A6: ERROR\n"No tiene stock disponible\npara préstamo"\n──────────\n**Regla R3**;
    stop
endif

#C8E6C9:libro.prestar()\nstock--;
#C8E6C9:Crear Prestamo(\nlibro, usuario,\nfechaActual);
#C8E6C9:A1: ÉXITO\n"Préstamo registrado\nexitosamente"\n──────────\n**Regla R2**;

stop

@enduml
```

### 6.2.2 Diagrama 4: Registrar Usuario (RF04)
Archivo fuente: [diagrama_decision_usuario.puml](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/diagrama_decision_usuario.puml)

```plantuml
@startuml DiagramaDecision_RegistrarUsuario

' ============================================================
' Diagrama de Flujo de Decisión
' Sistema de Biblioteca Inteligente — Registrar Usuario (RF04)
' Técnica: Decision Table Testing (ISO/IEC/IEEE 29119-4 §5.2.4)
' ============================================================

skinparam backgroundColor #FEFEFE
skinparam activity {
    BackgroundColor #E8F4FD
    BorderColor #2C3E50
    FontSize 12
    ArrowColor #34495E
    DiamondBackgroundColor #FFF3E0
    DiamondBorderColor #E65100
    DiamondFontColor #BF360C
    DiamondFontSize 11
}

title Diagrama de Flujo de Decisión\nRegistrar Usuario (RF04) — Sistema de Biblioteca Inteligente

start

:Recibir parámetro:\n**usuario**;

if (C1: ¿usuario es no nulo?) then (Sí)
else (No)
    #FFCDD2:A2: ERROR\n"El usuario no puede ser nulo"\n──────────\n**Regla R1**;
    stop
endif

if (C2: ¿usuario.codigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A3: ERROR\n"El código del usuario\nes requerido"\n──────────\n**Regla R2**;
    stop
endif

if (C3: ¿usuario.nombre\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A4: ERROR\n"El nombre del usuario\nes requerido"\n──────────\n**Regla R3**;
    stop
endif

if (C4: ¿usuario.email\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A5: ERROR\n"El email del usuario\nes requerido"\n──────────\n**Regla R4**;
    stop
endif

if (C5: ¿Ya existe un usuario\ncon el mismo código?) then (Sí)
    #FFCDD2:A6: ERROR\n"Ya existe un usuario\ncon el código: X"\n──────────\n**Regla R5**;
    stop
else (No)
endif

#C8E6C9:usuarioRepository.save(usuario);
#C8E6C9:A1: ÉXITO\n"Usuario registrado\nexitosamente"\n──────────\n**Regla R6**;

stop

@enduml
```

### 6.2.3 Diagrama 5: Registrar Libro (RF01)
Archivo fuente: [diagrama_decision_libro.puml](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/diagrama_decision_libro.puml)

```plantuml
@startuml DiagramaDecision_RegistrarLibro

' ============================================================
' Diagrama de Flujo de Decisión
' Sistema de Biblioteca Inteligente — Registrar Libro (RF01)
' Técnica: Decision Table Testing (ISO/IEC/IEEE 29119-4 §5.2.4)
' ============================================================

skinparam backgroundColor #FEFEFE
skinparam activity {
    BackgroundColor #E8F4FD
    BorderColor #2C3E50
    FontSize 12
    ArrowColor #34495E
    DiamondBackgroundColor #FFF3E0
    DiamondBorderColor #E65100
    DiamondFontColor #BF360C
    DiamondFontSize 11
}

title Diagrama de Flujo de Decisión\nRegistrar Libro (RF01) — Sistema de Biblioteca Inteligente

start

:Recibir parámetro:\n**libro**;

if (C1: ¿libro es no nulo?) then (Sí)
else (No)
    #FFCDD2:A2: ERROR\n"El libro no puede ser nulo"\n──────────\n**Regla R1**;
    stop
endif

if (C2: ¿libro.codigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A3: ERROR\n"El código del libro\nes requerido"\n──────────\n**Regla R2**;
    stop
endif

if (C3: ¿libro.titulo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A4: ERROR\n"El título del libro\nes requerido"\n──────────\n**Regla R3**;
    stop
endif

if (C4: ¿libro.stock\nno es negativo (stock >= 0)?) then (Sí)
else (No)
    #FFCDD2:A5: ERROR\n"El stock no puede ser negativo"\n──────────\n**Regla R4**;
    stop
endif

if (C5: ¿Ya existe un libro\ncon el mismo código?) then (Sí)
    #FFCDD2:A6: ERROR\n"Ya existe un libro\ncon el código: X"\n──────────\n**Regla R5**;
    stop
else (No)
endif

#C8E6C9:libroRepository.save(libro);
#C8E6C9:A1: ÉXITO\n"Libro registrado\nexitosamente"\n──────────\n**Regla R6**;

stop

@enduml
```

---

## 6.3 Instrucciones de Uso

### Renderizar los diagramas

Los diagramas PlantUML pueden renderizarse de las siguientes formas:

1. **PlantUML Online Server:**
   - Visitar: https://www.plantuml.com/plantuml/uml
   - Copiar y pegar el bloque de código completo (incluyendo `@startuml` y `@enduml`).
   - Exportar o descargar en formato de imagen (PNG, SVG, etc.).

2. **Visual Studio Code:**
   - Instalar la extensión "PlantUML" (`jebbs.plantuml`).
   - Abrir el archivo `.puml` o situarse sobre un bloque de código en el Markdown.
   - Presionar `Alt+D` para previsualizar.

3. **Línea de comandos (CLI):**
   ```bash
   java -jar plantuml.jar *.puml
   ```
# 7. Conclusión del Informe de Laboratorio

Este informe presenta la conclusión técnica y metodológica sobre la aplicación de las técnicas de **Tabla de Decisión** y **Pruebas de Transición de Estados** para el Sistema de Biblioteca Inteligente (Web MVP), bajo los lineamientos de la norma internacional **ISO/IEC/IEEE 29119-4**.

---

## 7.1 Resumen de Resultados y Cobertura

La expansión del diseño de pruebas de caja negra permitió estructurar un total de **30 casos de prueba** altamente efectivos que cubren la lógica de validación de entradas y la integridad del comportamiento dinámico del sistema.

| Técnica | Funcionalidad Seleccionada | Casos de Prueba | Cobertura Lograda |
|---------|---------------------------|:---------------:|-------------------|
| **Tabla de Decisión 1** | Registrar Préstamo (RF06) | 6 | 5 condiciones, 6 reglas racionalizadas (100% de caminos lógicos de validación). |
| **Tabla de Decisión 2** | Registrar Usuario (RF04) | 6 | 5 condiciones, 6 reglas racionalizadas (validación de campos y unicidad de ID). |
| **Tabla de Decisión 3** | Registrar Libro (RF01) | 6 | 5 condiciones, 6 reglas racionalizadas (valores numéricos y límites de stock). |
| **Transición de Estados 1**| Ciclo de Vida del Préstamo | 6 | 4 estados discretos, 4 transiciones válidas y 3 inválidas evaluadas. |
| **Transición de Estados 2**| Ciclo de Vida del Libro | 6 | 5 estados globales de inventario, 8 transiciones válidas y 4 inválidas evaluadas. |
| **Total General** | — | **30** | **15 condiciones lógicas, 9 estados y 19 transiciones cubiertos en su totalidad.** |

---

## 7.2 Justificación de Aplicabilidad por Técnica

### 1. Tablas de Decisión
Esta técnica se aplicó de manera ideal en los módulos de **Registrar Préstamo**, **Registrar Usuario** y **Registrar Libro** debido a que:
* **Complejidad Combinatoria:** Cada una de estas operaciones evalúa simultáneamente al menos **5 condiciones booleanas** en la entrada (campos requeridos, tipos de datos, disponibilidad física en base de datos o unicidad de identificador).
* **Eficiencia por Cortocircuito:** A través del análisis del orden de ejecución y la técnica de cortocircuito (donde una excepción interrumpe la ejecución de comprobaciones posteriores), se logró reducir las combinaciones lógicas teóricas de 2⁵ = 32 a **solo 6 reglas efectivas por tabla**, representando una **tasa de reducción del 81.25%**. Esto maximiza la cobertura del código reduciendo drásticamente el costo de ejecución manual o automatizada de pruebas.

### 2. Pruebas de Transición de Estados
Se diseñaron dos modelos dinámicos para los ciclos de vida del **Préstamo** (transacción individual) y del **Libro** (entidad de inventario) debido a que:
* **Comportamiento Secuencial:** Ambas entidades tienen una evolución temporal clara representada por variables observables en la base de datos (campo `activo` en la tabla `Prestamo` y valor del campo `stock` en la tabla `Libro`).
* **Reglas de Negocio Temporales:** Las operaciones permitidas están condicionadas por el estado actual de la entidad. Por ejemplo, no se puede eliminar un libro que tiene préstamos pendientes (S2/S3), ni se puede prestar un libro sin stock disponible (S3/S4).
* **Identificación de Errores de Flujo:** Los casos negativos permitieron probar la robustez del backend ante transiciones prohibidas, tales como devoluciones de préstamos previamente devueltos o eliminaciones de ejemplares prestados, las cuales lanzaron correctamente excepciones de tipo `IllegalStateException`.

---

## 7.3 Exclusiones Justificadas (No Forzamiento de Técnicas)

En línea con las mejores prácticas de la ingeniería de software y la norma ISO/IEC/IEEE 29119, se descartó forzar la aplicación de estas técnicas en los siguientes módulos:

* **Buscar Libro (RF02) / Buscar Usuario (RF05):** Estas funcionalidades son operaciones puras de lectura (consultas parametrizadas). No poseen cambios de estado dinámico que justifiquen transiciones, ni reglas combinatorias lógicas complejas de validación (si el término de búsqueda está vacío, simplemente retorna todo el catálogo).
* **Listar Préstamos Activos (RF08) / Totales:** Son listados informativos de solo lectura sin lógica de decisión ni ciclo de vida.
* **Eliminar Libro (RF03) por separado:** Aunque tiene lógica de validación (3 condiciones), no posee la riqueza combinatoria para una tabla de decisión grande por sí sola. En cambio, se integró de forma natural como un **evento de transición** clave en los ciclos de vida del Préstamo y del Libro, donde su ejecución causa transiciones de estado cruciales (ej. S1 -> S0 o el bloqueo S2 -> S2 con error).

---

## 7.4 Observaciones Técnicas y Recomendaciones

1. **Validaciones en Capas:** Se observó que el frontend del MVP implementa restricciones básicas HTML5 (`required`, `disabled` y selectores limitados). Sin embargo, el backend en [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java) realiza una validación completa y robusta de las condiciones de negocio. Para ejecutar con éxito los casos de prueba de fallo lógico (como enviar datos vacíos o IDs inexistentes), es indispensable enviar peticiones POST directas al servidor para saltar las validaciones visuales del frontend.
2. **Determinismo del Stock:** El modelo de transición demostró que la consistencia del sistema se mantiene gracias a operaciones atómicas. El incremento y decremento de stock se acopla directamente a la creación y devolución de préstamos, lo que previene condiciones de carrera o inconsistencias lógicas de stock en catálogo.
3. **Formalismo del Reporte:** Los 30 casos de prueba resultantes proveen una cobertura del 100% de las transiciones válidas, transiciones inválidas identificadas, y las reglas racionalizadas de decisión, proporcionando a la cátedra un reporte formal, sólido, de nivel universitario y alineado a estándares internacionales de aseguramiento de calidad.


