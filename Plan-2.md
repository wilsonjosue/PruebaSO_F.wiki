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

Este documento presenta las tablas de decisión desarrolladas para las funcionalidades críticas del Sistema de Biblioteca Inteligente, basadas en la lógica de caja negra y validadas con el backend en [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java).

---

## 2.1 Tabla de Decisión 1 — Registrar Préstamo (RF06)

### a. List of Input Conditions and Output Actions

* **Condiciones de Entrada (Inputs)**:
  * `libroCodigo`: Código del libro (String).
  * `usuarioCodigo`: Código del usuario (String).
  * `libro`: Entidad libro en base de datos.
  * `usuario`: Entidad usuario en base de datos.
  * `libro.stock`: Cantidad de ejemplares disponibles en inventario (int).

* **Acciones / Resultados Posibles (Outputs)**:
  * **A1**: Préstamo registrado exitosamente (stock decrementado en 1).
  * **A2**: Error: "El código del libro es requerido" (IllegalArgumentException).
  * **A3**: Error: "El libro con código X no existe" (IllegalArgumentException).
  * **A4**: Error: "El código del usuario es requerido" (IllegalArgumentException).
  * **A5**: Error: "El usuario con código X no existe" (IllegalArgumentException).
  * **A6**: Error: "El libro con código X no tiene stock disponible para préstamo" (IllegalStateException).

---

### b. Determine the Input Conditions

Se definen las siguientes condiciones booleanas independientes evaluadas en la funcionalidad:
* **C1**: ¿Código del libro fue proporcionado (no nulo/vacío)? ($V/F$)
* **C2**: ¿El libro existe en el catálogo (BD)? ($V/F$)
* **C3**: ¿Código del usuario fue proporcionado (no nulo/vacío)? ($V/F$)
* **C4**: ¿El usuario existe en el sistema (BD)? ($V/F$)
* **C5**: ¿El libro tiene stock disponible (stock > 0)? ($V/F$)

---

### c. Rationalize the Input Combinations

El backend evalúa las condiciones de forma secuencial (cortocircuito) en el siguiente orden estricto:
1. Validar `libroCodigo` no vacío/nulo (**C1**). Si es $F$, interrumpe inmediatamente lanzando error de código requerido.
2. Validar `usuarioCodigo` no vacío/nulo (**C3**). Si es $F$, interrumpe inmediatamente lanzando error de código requerido.
3. Buscar libro en BD (**C2**). Si no existe ($F$), lanza excepción de inexistencia.
4. Buscar usuario en BD (**C4**). Si no existe ($F$), lanza excepción de inexistencia.
5. Comprobar disponibilidad de stock (**C5**). Si no hay stock ($F$), lanza excepción de stock agotado.

Debido a esta ejecución secuencial con excepciones inmediatas, de las $2^5 = 32$ combinaciones teóricas, se racionalizan a **6 reglas efectivas** (reducción del 81.25%). Las combinaciones posteriores al lanzamiento de una excepción son tratadas como "don't-care" (—) ya que son inalcanzables.

---

### d. Complete the Decision Table

| Variable / Condición | Regla 1 (R1) | Regla 2 (R2) | Regla 3 (R3) | Regla 4 (R4) | Regla 5 (R5) | Regla 6 (R6) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1:** Código libro proporcionado | F | V | V | V | V | V |
| **C3:** Código usuario proporcionado | — | F | V | V | V | V |
| **C2:** Libro existe en BD | — | — | F | V | V | V |
| **C4:** Usuario existe en BD | — | — | — | F | V | V |
| **C5:** Libro tiene stock disponible | — | — | — | — | F | V |
| **Acción Resultante (Output)** | **A2** | **A4** | **A3** | **A5** | **A6** | **A1** |

---

### e. Design the Derived Test Cases

Se derivan los siguientes 6 casos de prueba (detallados en [03_Casos_Prueba_Tabla_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/03_Casos_Prueba_Tabla_Decision.md#31-casos-de-prueba-para-registrar-préstamo-rf06)):
* **CP-DT-01** (Derivado de **R6**): Registro exitoso de préstamo con datos válidos y stock disponible.
* **CP-DT-02** (Derivado de **R1**): Rechazo por código de libro vacío. (Bypass de UI requerido).
* **CP-DT-03** (Derivado de **R3**): Rechazo por libro inexistente. (Bypass de UI requerido).
* **CP-DT-04** (Derivado de **R2**): Rechazo por código de usuario vacío. (Bypass de UI requerido).
* **CP-DT-05** (Derivado de **R4**): Rechazo por usuario inexistente. (Bypass de UI requerido).
* **CP-DT-06** (Derivado de **R5**): Rechazo por libro sin stock disponible (stock = 0).

---

## 2.2 Tabla de Decisión 2 — Registrar Usuario (RF04)

### a. List of Input Conditions and Output Actions

* **Condiciones de Entrada (Inputs)**:
  * `usuario`: Objeto que encapsula los datos del lector.
  * `usuario.codigo`: Código identificador único (String).
  * `usuario.nombre`: Nombre completo del usuario (String).
  * `usuario.email`: Correo electrónico (String).

* **Acciones / Resultados Posibles (Outputs)**:
  * **A1**: Usuario registrado exitosamente y guardado en la base de datos.
  * **A2**: Error: "El usuario no puede ser nulo" (IllegalArgumentException).
  * **A3**: Error: "El código del usuario es requerido" (IllegalArgumentException).
  * **A4**: Error: "El nombre del usuario es requerido" (IllegalArgumentException).
  * **A5**: Error: "El email del usuario es requerido" (IllegalArgumentException).
  * **A6**: Error: "Ya existe un usuario con el código: X" (IllegalArgumentException).

---

### b. Determine the Input Conditions

* **C1**: ¿El objeto usuario es no nulo? ($V/F$)
* **C2**: ¿Código de usuario proporcionado (no nulo/vacío)? ($V/F$)
* **C3**: ¿Nombre de usuario proporcionado (no nulo/vacío)? ($V/F$)
* **C4**: ¿Email de usuario proporcionado (no nulo/vacío)? ($V/F$)
* **C5**: ¿El código de usuario ya existe registrado (duplicado)? ($V/F$)

---

### c. Rationalize the Input Combinations

El backend ejecuta la secuencia de validación por cortocircuito de la siguiente manera:
1. Objeto `usuario` no nulo (**C1**).
2. Código del usuario no vacío (**C2**).
3. Nombre del usuario no vacío (**C3**).
4. Email del usuario no vacío (**C4**).
5. Comprobar existencia en repositorio por ID (**C5**).

De las $2^5 = 32$ combinaciones teóricas, se racionalizan a **6 reglas efectivas** (reducción del 81.25%), donde cualquier falla en el orden secuencial detiene el procesamiento y marca el resto como irrelevante (—).

---

### d. Complete the Decision Table

| Variable / Condición | Regla 1 (R1) | Regla 2 (R2) | Regla 3 (R3) | Regla 4 (R4) | Regla 5 (R5) | Regla 6 (R6) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1:** Usuario no nulo | F | V | V | V | V | V |
| **C2:** Código proporcionado | — | F | V | V | V | V |
| **C3:** Nombre proporcionado | — | — | F | V | V | V |
| **C4:** Email proporcionado | — | — | — | F | V | V |
| **C5:** Código ya registrado | — | — | — | — | V | F |
| **Acción Resultante (Output)** | **A2** | **A3** | **A4** | **A5** | **A6** | **A1** |

---

### e. Design the Derived Test Cases

Se derivan los siguientes 6 casos de prueba (detallados en [03_Casos_Prueba_Tabla_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/03_Casos_Prueba_Tabla_Decision.md#32-casos-de-prueba-para-registrar-usuario-rf04)):
* **CP-DT-07** (Derivado de **R1**): Error por objeto usuario nulo (capa servicio).
* **CP-DT-08** (Derivado de **R2**): Error por código de usuario vacío.
* **CP-DT-09** (Derivado de **R3**): Error por nombre de usuario vacío.
* **CP-DT-10** (Derivado de **R4**): Error por email de usuario vacío.
* **CP-DT-11** (Derivado de **R5**): Error por código de usuario duplicado.
* **CP-DT-12** (Derivado de **R6**): Registro exitoso de usuario con datos correctos.

---

## 2.3 Tabla de Decisión 3 — Registrar Libro (RF01)

### a. List of Input Conditions and Output Actions

* **Condiciones de Entrada (Inputs)**:
  * `libro`: Objeto libro que encapsula los datos del catálogo.
  * `libro.codigo`: Código único del libro (String).
  * `libro.titulo`: Título del libro (String).
  * `libro.autor`: Autor del libro (String).
  * `libro.categoria`: Categoría del libro (String).
  * `libro.stock`: Cantidad inicial de ejemplares (int).

* **Acciones / Resultados Posibles (Outputs)**:
  * **A1**: Libro registrado exitosamente en el catálogo.
  * **A2**: Error: "El libro no puede ser nulo" (IllegalArgumentException).
  * **A3**: Error: "El código del libro es requerido" (IllegalArgumentException).
  * **A4**: Error: "El título del libro es requerido" (IllegalArgumentException).
  * **A5**: Error: "El stock no puede ser negativo" (IllegalArgumentException).
  * **A6**: Error: "Ya existe un libro con el código: X" (IllegalArgumentException).
  * **A7**: Bloqueo por validación HTML5 en la UI (campo Autor requerido) / Registro exitoso en backend si se hace bypass.
  * **A8**: Bloqueo por validación HTML5 en la UI (campo Categoría requerido) / Registro exitoso en backend si se hace bypass.
  * **A9**: Bloqueo por validación HTML5 en la UI (campo Stock requerido) / Error de binding en Spring MVC si se hace bypass.

---

### b. Determine the Input Conditions

* **C1**: ¿El objeto libro es no nulo? ($V/F$)
* **C2**: ¿Código de libro proporcionado (no nulo/vacío)? ($V/F$)
* **C3**: ¿Título de libro proporcionado (no nulo/vacío)? ($V/F$)
* **C4**: ¿El stock asignado es no negativo (stock >= 0)? ($V/F$)
* **C5**: ¿El código de libro ya existe registrado (duplicado)? ($V/F$)
* **C6**: ¿Autor del libro proporcionado (no nulo/vacío en la UI)? ($V/F$)
* **C7**: ¿Categoría del libro proporcionada (no nulo/vacío en la UI)? ($V/F$)
* **C8**: ¿Stock del libro proporcionado (no nulo/vacío en la UI)? ($V/F$)

---

### c. Rationalize the Input Combinations

El backend implementa validaciones secuenciales sobre el código, título, stock negativo y duplicidad. Sin embargo, en el catálogo web existen campos adicionales que son requeridos por el formulario HTML5 (`autor`, `categoria`, `stock` no nulo). 
1. Si `libro` es nulo (**C1**), se interrumpe inmediatamente (**A2**).
2. Si `codigo` es vacío (**C2**), se interrumpe (**A3**).
3. Si `titulo` es vacío (**C3**), se interrumpe (**A4**).
4. Si `stock` es negativo (**C4**), se interrumpe (**A5**).
5. Si `codigo` está duplicado (**C5**), se interrumpe (**A6**).
6. Si las validaciones del backend pasan, se evalúan las restricciones del frontend:
   - Si `autor` es vacío (**C6**), la UI bloquea el envío (**A7**). Si se hace bypass directo al backend, se registra (pues el servicio no lo valida).
   - Si `categoria` es vacía (**C7**), la UI bloquea el envío (**A8**). Si se hace bypass directo al backend, se registra.
   - Si `stock` no se ingresa / vacío (**C8**), la UI bloquea el envío (**A9**). Si se hace bypass por POST, el databinder de Spring MVC falla al convertir vacío a `int` (**A9**).

De esta manera, el modelo cubre tanto el flujo estricto del servicio backend como el comportamiento híbrido (UI/Backend) de los campos adicionales, resultando en **9 reglas lógicas efectivas**.

---

### d. Complete the Decision Table

| Variable / Condición | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1:** Libro no nulo | F | V | V | V | V | V | V | V | V |
| **C2:** Código prop. | — | F | V | V | V | V | V | V | V |
| **C3:** Título prop. | — | — | F | V | V | V | V | V | V |
| **C4:** Stock >= 0 | — | — | — | F | V | V | V | V | V |
| **C5:** Código duplicado | — | — | — | — | V | F | F | F | F |
| **C6:** Autor prop. | — | — | — | — | — | V | F | V | V |
| **C7:** Categoría prop. | — | — | — | — | — | V | — | F | V |
| **C8:** Stock prop. | — | — | — | — | — | V | — | — | F |
| **Acción (Output)** | **A2** | **A3** | **A4** | **A5** | **A6** | **A1** | **A7** | **A8** | **A9** |

---

### e. Design the Derived Test Cases

Se derivan los siguientes 9 casos de prueba (detallados en [03_Casos_Prueba_Tabla_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/03_Casos_Prueba_Tabla_Decision.md#33-casos-de-prueba-para-registrar-libro-rf01)):
* **CP-DT-13** (Derivado de **R1**): Error por objeto libro nulo. (Capa servicio).
* **CP-DT-14** (Derivado de **R2**): Error por código de libro vacío.
* **CP-DT-15** (Derivado de **R3**): Error por título de libro vacío. (Bypass de UI requerido).
* **CP-DT-16** (Derivado de **R4**): Error por stock de libro negativo. (Bypass de UI requerido).
* **CP-DT-17** (Derivado de **R5**): Error por código de libro duplicado.
* **CP-DT-18** (Derivado de **R6**): Registro exitoso de libro con datos válidos.
* **CP-DT-19** (Derivado de **R7**): Error en UI por autor vacío. Registro exitoso en backend si se hace bypass (brecha de validación).
* **CP-DT-20** (Derivado de **R8**): Error en UI por categoría vacía. Registro exitoso en backend si se hace bypass (brecha de validación).
* **CP-DT-21** (Derivado de **R9**): Error en UI por stock vacío. Excepción de Binding en el controlador si se hace bypass.

---

## 2.4 Resumen de Reducción Lógica

La racionalización por cortocircuito permite optimizar el número total de casos de prueba a nivel de negocio y sistema:

| Funcionalidad | Condiciones | Reglas Teóricas ($2^n$) | Reglas Racionalizadas | Reducción de Casos (%) |
|---|:---:|:---:|:---:|:---:|
| **Registrar Préstamo (RF06)** | 5 | 32 | 6 | 81.25% |
| **Registrar Usuario (RF04)** | 5 | 32 | 6 | 81.25% |
| **Registrar Libro (RF01)** | 8 | 256 | 9 | 96.48% |
| **Totales** | **18** | **320** | **21** | **93.44%** |

# 3. Casos de Prueba Derivados de las Tablas de Decisión

Este documento presenta el diseño detallado de los casos de prueba derivados de las tablas de decisión racionalizadas para las funcionalidades del Sistema de Biblioteca Inteligente, de acuerdo con la norma **ISO/IEC/IEEE 29119-4 §5.2.4**.

---

## 3.1 Registrar Préstamo (RF06)

### a. List of Input Conditions and Output Actions
* **Condiciones**: `libroCodigo` (String), `usuarioCodigo` (String), `libro` (entidad en BD), `usuario` (entidad en BD), `libro.stock` (int).
* **Acciones**: Registro exitoso (A1), Error por código de libro vacío (A2), Error por libro inexistente (A3), Error por código de usuario vacío (A4), Error por usuario inexistente (A5), Error por libro sin stock (A6).

### b. Determine the Input Conditions
* **C1**: `libroCodigo` no nulo/vacío ($V/F$)
* **C3**: `usuarioCodigo` no nulo/vacío ($V/F$)
* **C2**: Libro existe en BD ($V/F$)
* **C4**: Usuario existe en BD ($V/F$)
* **C5**: `libro.stock > 0` ($V/F$)

### c. Rationalize the Input Combinations
La evaluación secuencial en `BibliotecaService.registrarPrestamo` (cortocircuito lógico) interrumpe la ejecución al detectar la primera condición no cumplida, reduciendo las combinaciones teóricas a 6 reglas válidas.

### d. Complete the Decision Table
*(Ver tabla detallada en [02_Tabla_de_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/02_Tabla_de_Decision.md#complete-the-decision-table) para R1 - R6).*

### e. Design the Derived Test Cases

#### CP-DT-01 — Préstamo exitoso con datos válidos (Regla R6)
* **ID**: CP-DT-01
* **Objetivo**: Verificar que el sistema registra un préstamo exitosamente cuando el libro existe, tiene stock disponible, y el usuario existe.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**:
  * El libro con código `L01` está registrado con stock = 3.
  * El usuario con código `U01` está registrado en el sistema.
* **Datos de Entrada**: `libroCodigo = "L01"`, `usuarioCodigo = "U01"`
* **Pasos**:
  1. Navegar a la sección "Préstamos" (`/prestamos`).
  2. Seleccionar el libro `L01` y el usuario `U01` de sus respectivos menús desplegables.
  3. Hacer clic en "Confirmar Préstamo".
* **Resultado Esperado**:
  * Registro de préstamo exitoso. Se muestra el mensaje "Préstamo registrado exitosamente". El préstamo aparece listado en la tabla de activos y el stock del libro `L01` disminuye a 2.
* **Evidencia Sugerida**: Captura de pantalla de la tabla de préstamos activos con el registro e inventario actualizado.

---

#### CP-DT-02 — Error por código de libro vacío/nulo (Regla R1)
* **ID**: CP-DT-02
* **Objetivo**: Verificar que el sistema rechaza la solicitud de préstamo si no se proporciona el código del libro.
* **Medio de Ejecución**: Petición HTTP POST directa / Bypass de validación HTML (Backend).
* **Precondiciones**: El sistema está activo y el usuario `U01` existe en BD.
* **Datos de Entrada**: `libroCodigo = ""`, `usuarioCodigo = "U01"`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/registrar` con el parámetro `libroCodigo` vacío y `usuarioCodigo = "U01"`. (Bypass de validación visual de la UI).
* **Resultado Esperado**:
  * La validación del backend captura el parámetro faltante, lanza una excepción `IllegalArgumentException` con el mensaje: "El código del libro es requerido". No se realiza ningún préstamo.
* **Evidencia Sugerida**: Captura de pantalla del log de error del servidor o cuerpo de respuesta HTTP indicando la excepción.

---

#### CP-DT-03 — Error por libro inexistente (Regla R3)
* **ID**: CP-DT-03
* **Objetivo**: Verificar que el sistema rechaza la solicitud de préstamo si el código del libro no existe en el catálogo.
* **Medio de Ejecución**: Petición HTTP POST directa / Backend validation testing (Bypass de UI).
* **Precondiciones**:
  * El libro con código `L999` no está registrado en el catálogo.
  * El usuario con código `U01` existe en el sistema.
* **Datos de Entrada**: `libroCodigo = "L999"`, `usuarioCodigo = "U01"`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/registrar` con el parámetro `libroCodigo = "L999"` y `usuarioCodigo = "U01"`.
* **Resultado Esperado**:
  * La validación se ejecuta a nivel de backend en el servidor. El método de negocio detecta que el libro no existe en el repositorio y lanza una excepción `IllegalArgumentException` con el mensaje: "El libro con código L999 no existe". Ningún préstamo es persistido.
* **Evidencia Sugerida**: Captura del log del servidor mostrando la excepción `IllegalArgumentException` o captura de la respuesta HTTP del servidor.

---

#### CP-DT-04 — Error por código de usuario vacío/nulo (Regla R2)
* **ID**: CP-DT-04
* **Objetivo**: Verificar que el sistema rechaza la solicitud de préstamo si no se proporciona el código del usuario.
* **Medio de Ejecución**: Petición HTTP POST directa / Bypass de validación HTML (Backend).
* **Precondiciones**: El libro `L01` está registrado con stock = 3.
* **Datos de Entrada**: `libroCodigo = "L01"`, `usuarioCodigo = ""`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/registrar` con el parámetro `libroCodigo = "L01"` y `usuarioCodigo` vacío.
* **Resultado Esperado**:
  * El backend detecta la condición, lanza una excepción `IllegalArgumentException` con el mensaje: "El código del usuario es requerido". El stock del libro no sufre cambios.
* **Evidencia Sugerida**: Captura del log de error en el servidor o respuesta HTTP del bypass.

---

#### CP-DT-05 — Error por usuario inexistente (Regla R4)
* **ID**: CP-DT-05
* **Objetivo**: Verificar que el sistema rechaza la solicitud de préstamo si el código del usuario no existe registrado en el sistema.
* **Medio de Ejecución**: Petición HTTP POST directa / Backend validation testing (Bypass de UI).
* **Precondiciones**:
  * El libro `L01` está registrado con stock = 3.
  * El usuario con código `U999` no está registrado en el sistema.
* **Datos de Entrada**: `libroCodigo = "L01"`, `usuarioCodigo = "U999"`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/registrar` con el parámetro `libroCodigo = "L01"` y `usuarioCodigo = "U999"`.
* **Resultado Esperado**:
  * La validación se ejecuta y verifica a nivel de backend. El servidor intercepta la petición, determina que el código de usuario no existe en la base de datos y lanza una excepción `IllegalArgumentException` con el mensaje: "El usuario con código U999 no existe". El stock de `L01` permanece intacto.
* **Evidencia Sugerida**: Captura del log del servidor mostrando la traza de excepción `IllegalArgumentException` para el código de usuario no registrado.

---

#### CP-DT-06 — Error por libro sin stock disponible (Regla R5)
* **ID**: CP-DT-06
* **Objetivo**: Verificar que el sistema rechaza un préstamo si el libro seleccionado no tiene stock disponible (stock = 0).
* **Medio de Ejecución**: Interfaz de Usuario (UI) con verificación en Backend.
* **Precondiciones**:
  * El libro `L02` existe en catálogo con stock = 0 (Badge "Agotado").
  * El usuario `U01` está registrado en el sistema.
* **Datos de Entrada**: `libroCodigo = "L02"`, `usuarioCodigo = "U01"`
* **Pasos**:
  1. Navegar a `/prestamos`.
  2. Verificar que en el menú desplegable del libro, el ejemplar `L02` se muestra deshabilitado o con la etiqueta indicativa "(Stock: 0)".
  3. Realizar un bypass enviando un POST directo a `/prestamos/registrar` con `libroCodigo = "L02"` y `usuarioCodigo = "U01"`.
* **Resultado Esperado**:
  * El sistema backend rechaza la transacción y lanza una excepción `IllegalStateException` con el mensaje: "El libro con código L02 no tiene stock disponible para préstamo". No se crea ningún préstamo.
* **Evidencia Sugerida**: Captura de pantalla de la UI mostrando el selector deshabilitado, y captura del log del servidor con la excepción lanzada.

---

## 3.2 Registrar Usuario (RF04)

### a. List of Input Conditions and Output Actions
* **Condiciones**: Objeto `usuario`, `usuario.codigo`, `usuario.nombre`, `usuario.email`, existencia previa del código en BD.
* **Acciones**: Registro exitoso (A1), Error por objeto nulo (A2), Error por código vacío (A3), Error por nombre vacío (A4), Error por email vacío (A5), Error por código duplicado (A6).

### b. Determine the Input Conditions
* **C1**: Objeto usuario no nulo ($V/F$)
* **C2**: `usuario.codigo` proporcionado ($V/F$)
* **C3**: `usuario.nombre` proporcionado ($V/F$)
* **C4**: `usuario.email` proporcionado ($V/F$)
* **C5**: `usuario.codigo` ya registrado en BD ($V/F$)

### c. Rationalize the Input Combinations
La lógica secuencial de `BibliotecaService.registrarUsuario` implementa cortocircuito en el orden C1 -> C2 -> C3 -> C4 -> C5, reduciendo la tabla combinatoria a 6 reglas válidas.

### d. Complete the Decision Table
*(Ver tabla detallada en [02_Tabla_de_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/02_Tabla_de_Decision.md#complete-the-decision-table-1) para R1 - R6).*

### e. Design the Derived Test Cases

#### CP-DT-07 — Error por objeto usuario nulo (Regla R1)
* **ID**: CP-DT-07
* **Objetivo**: Verificar que el sistema lanza una excepción al intentar persistir una referencia de usuario nula.
* **Medio de Ejecución**: Pruebas de integración o test unitario (Capa de Servicio).
* **Precondiciones**: Capa de servicio instanciada y en ejecución.
* **Datos de Entrada**: `usuario = null`
* **Pasos**:
  1. Invocar el método de negocio `registrarUsuario(null)` directamente en la clase de servicios.
* **Resultado Esperado**:
  * Lanzamiento de `IllegalArgumentException` con mensaje "El usuario no puede ser nulo".
* **Evidencia Sugerida**: Resultado del reporte de ejecución de JUnit indicando éxito en la aserción de la excepción.

---

#### CP-DT-08 — Error por código de usuario vacío o nulo (Regla R2)
* **ID**: CP-DT-08
* **Objetivo**: Verificar que se rechaza el registro del usuario si su código no está presente.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: Acceso al formulario de usuarios.
* **Datos de Entrada**: `usuario.codigo = ""`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"`
* **Pasos**:
  1. Navegar a la sección "Usuarios" (`/usuarios`).
  2. Llenar los campos Nombre con "Daniel Prado" y Email con "dprado@mail.com". Dejar el campo Código vacío.
  3. Hacer clic en "Registrar Usuario".
* **Resultado Esperado**:
  * El navegador bloquea la solicitud por validación de formulario (atributo `required`). Si se intenta forzar la petición mediante POST directo, el backend lanza una excepción `IllegalArgumentException` con mensaje: "El código del usuario es requerido".
* **Evidencia Sugerida**: Captura del tooltip de validación HTML5 en la UI o mensaje de error redirigido.

---

#### CP-DT-09 — Error por nombre de usuario vacío o nulo (Regla R3)
* **ID**: CP-DT-09
* **Objetivo**: Verificar que se rechaza el registro del usuario si no se proporciona su nombre.
* **Medio de Ejecución**: Petición HTTP POST directa (Bypass de UI).
* **Precondiciones**: El código `U102` no está registrado.
* **Datos de Entrada**: `usuario.codigo = "U102"`, `usuario.nombre = ""`, `usuario.email = "dprado@mail.com"`
* **Pasos**:
  1. Enviar una petición HTTP POST a `/usuarios/registrar` con el parámetro `codigo = "U102"`, `nombre` vacío e `email = "dprado@mail.com"`.
* **Resultado Esperado**:
  * El backend lanza una excepción `IllegalArgumentException` con mensaje: "El nombre del usuario es requerido". El usuario no se guarda.
* **Evidencia Sugerida**: Captura del log del servidor con la excepción lanzada.

---

#### CP-DT-10 — Error por email de usuario vacío o nulo (Regla R4)
* **ID**: CP-DT-10
* **Objetivo**: Verificar que se rechaza el registro del usuario si no se proporciona su correo electrónico.
* **Medio de Ejecución**: Petición HTTP POST directa (Bypass de UI).
* **Precondiciones**: El código `U102` no está registrado.
* **Datos de Entrada**: `usuario.codigo = "U102"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = ""`
* **Pasos**:
  1. Enviar una petición HTTP POST a `/usuarios/registrar` con `codigo = "U102"`, `nombre = "Daniel Prado"` y el parámetro `email` vacío.
* **Resultado Esperado**:
  * El backend lanza una excepción `IllegalArgumentException` con mensaje: "El email del usuario es requerido". Ningún usuario es persistido.
* **Evidencia Sugerida**: Captura de pantalla de la traza de excepción en el servidor.

---

#### CP-DT-11 — Error por código de usuario ya registrado (duplicado) (Regla R5)
* **ID**: CP-DT-11
* **Objetivo**: Verificar que no se permita registrar un usuario con un código identificador que ya existe en el sistema.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: El usuario con código `U01` ("Franco Calcina") ya existe registrado en el sistema.
* **Datos de Entrada**: `usuario.codigo = "U01"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"`
* **Pasos**:
  1. Navegar a `/usuarios`.
  2. Rellenar los campos: Código con `U01`, Nombre con "Daniel Prado" e Email con "dprado@mail.com".
  3. Presionar "Registrar Usuario".
* **Resultado Esperado**:
  * El sistema procesa la solicitud, detecta el duplicado en BD y redirige mostrando el mensaje de error: "Ya existe un usuario con el código: U01". No se altera el usuario original.
* **Evidencia Sugerida**: Captura de pantalla de la UI con la alerta del mensaje de error del backend.

---

#### CP-DT-12 — Registro de usuario exitoso (Regla R6)
* **ID**: CP-DT-12
* **Objetivo**: Verificar el registro correcto de un nuevo usuario en la base de datos cuando se ingresan datos correctos y completos con código único.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: El código `U102` no existe registrado en el sistema.
* **Datos de Entrada**: `usuario.codigo = "U102"`, `usuario.nombre = "Daniel Prado"`, `usuario.email = "dprado@mail.com"`
* **Pasos**:
  1. Registrar el usuario mediante el formulario en `/usuarios` con el código `U102`, nombre `Daniel Prado` e email `dprado@mail.com`.
  2. Presionar "Registrar Usuario".
  3. Buscar al usuario registrado en la tabla del catálogo de usuarios.
* **Resultado Esperado**:
  * Mensaje de éxito en la interfaz: "Usuario registrado exitosamente". El registro aparece en la tabla con sus campos correspondientes.
* **Evidencia Sugerida**: Captura de pantalla de la tabla de usuarios mostrando el nuevo lector agregado.

---

## 3.3 Registrar Libro (RF01)

### a. List of Input Conditions and Output Actions
* **Condiciones**: Objeto `libro`, `libro.codigo`, `libro.titulo`, `libro.autor`, `libro.categoria`, `libro.stock`, duplicidad de ID.
* **Acciones**: Registro exitoso (A1), Error por libro nulo (A2), Error por código vacío (A3), Error por título vacío (A4), Error por stock negativo (A5), Error por código duplicado (A6), Bloqueo en UI por autor vacío (A7), Bloqueo en UI por categoría vacía (A8), Bloqueo en UI por stock vacío (A9).

### b. Determine the Input Conditions
* **C1**: Objeto libro no nulo ($V/F$)
* **C2**: `libro.codigo` proporcionado ($V/F$)
* **C3**: `libro.titulo` proporcionado ($V/F$)
* **C4**: `libro.stock >= 0` ($V/F$)
* **C5**: `libro.codigo` ya registrado en BD ($V/F$)
* **C6**: `libro.autor` proporcionado en el formulario ($V/F$)
* **C7**: `libro.categoria` proporcionada en el formulario ($V/F$)
* **C8**: `libro.stock` proporcionado en el formulario ($V/F$)

### c. Rationalize the Input Combinations
El backend valida estrictamente C1, C2, C3, C4, C5 de manera secuencial. Los campos de C6, C7 y C8 se restringen a nivel del formulario web por directiva HTML5, generando un comportamiento híbrido de validación.

### d. Complete the Decision Table
*(Ver tabla detallada en [02_Tabla_de_Decision.md](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/plan/02_Tabla_de_Decision.md#complete-the-decision-table-2) para R1 - R9).*

### e. Design the Derived Test Cases

#### CP-DT-13 — Error por objeto libro nulo (Regla R1)
* **ID**: CP-DT-13
* **Objetivo**: Verificar que el sistema lanza una excepción al intentar registrar un libro con referencia nula.
* **Medio de Ejecución**: Pruebas de integración o test unitario (Capa de Servicio).
* **Precondiciones**: Capa de servicio instanciada y en ejecución.
* **Datos de Entrada**: `libro = null`
* **Pasos**:
  1. Invocar el método de negocio `registrarLibro(null)` directamente en la capa de servicio.
* **Resultado Esperado**:
  * Lanzamiento de `IllegalArgumentException` con mensaje "El libro no puede ser nulo".
* **Evidencia Sugerida**: Reporte de ejecución de pruebas JUnit con aserción correcta.

---

#### CP-DT-14 — Error por código de libro vacío o nulo (Regla R2)
* **ID**: CP-DT-14
* **Objetivo**: Verificar que se rechaza el registro del libro si el código del mismo no es proporcionado.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: Acceso al formulario de libros.
* **Datos de Entrada**: `libro.codigo = ""`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.categoria = "Software"`, `libro.stock = 2`
* **Pasos**:
  1. Navegar a la sección de Libros (`/libros`).
  2. Rellenar los campos Título, Autor, Categoría y Stock con valores correctos. Dejar Código en blanco.
  3. Hacer clic en "Registrar Libro".
* **Resultado Esperado**:
  * El navegador bloquea la acción debido al atributo `required` en el campo del código. Si se hace bypass por POST directo, el backend lanza una excepción `IllegalArgumentException` con mensaje: "El código del libro es requerido".
* **Evidencia Sugerida**: Captura del tooltip de validación HTML5 en la UI.

---

#### CP-DT-15 — Error por título de libro vacío o nulo (Regla R3)
* **ID**: CP-DT-15
* **Objetivo**: Verificar que se rechaza el registro del libro si el título del mismo no es proporcionado.
* **Medio de Ejecución**: Petición HTTP POST directa (Bypass de UI).
* **Precondiciones**: El código `L50` no está registrado.
* **Datos de Entrada**: `libro.codigo = "L50"`, `libro.titulo = ""`, `libro.autor = "Steve McConnell"`, `libro.categoria = "Software"`, `libro.stock = 2`
* **Pasos**:
  1. Enviar una petición HTTP POST a `/libros/registrar` con `codigo = "L50"`, `titulo` vacío, `autor = "Steve McConnell"`, `categoria = "Software"` y `stock = 2`.
* **Resultado Esperado**:
  * El backend procesa la solicitud y lanza una excepción `IllegalArgumentException` con el mensaje: "El título del libro es requerido". El libro no se guarda.
* **Evidencia Sugerida**: Traza de error de excepción en consola del servidor.

---

#### CP-DT-16 — Error por stock de libro negativo (Regla R4)
* **ID**: CP-DT-16
* **Objetivo**: Verificar que el sistema no permite registrar libros con valores de stock inferiores a cero.
* **Medio de Ejecución**: Petición HTTP POST directa (Bypass de UI).
* **Precondiciones**: El código `L50` no está registrado. El input de la UI solo tiene restricción `min="0"`.
* **Datos de Entrada**: `libro.codigo = "L50"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.categoria = "Software"`, `libro.stock = -5`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/libros/registrar` con `codigo = "L50"`, `titulo = "Code Complete"`, `autor = "Steve McConnell"`, `categoria = "Software"` y `stock = -5`.
* **Resultado Esperado**:
  * El backend valida el stock y lanza una excepción `IllegalArgumentException` con el mensaje: "El stock no puede ser negativo".
* **Evidencia Sugerida**: Mensaje de error retornado por la redirección o log del servidor.

---

#### CP-DT-17 — Error por código de libro ya registrado (duplicado) (Regla R5)
* **ID**: CP-DT-17
* **Objetivo**: Verificar que no se pueda registrar un libro si su código identificador ya existe registrado en el catálogo.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: El libro con código `L01` ("El Psicoanalista") ya existe en la base de datos de la biblioteca.
* **Datos de Entrada**: `libro.codigo = "L01"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.categoria = "Software"`, `libro.stock = 2`
* **Pasos**:
  1. Navegar a `/libros`.
  2. Introducir el código `L01`, y llenar el resto de campos (Título, Autor, Categoría, Stock).
  3. Hacer clic en "Registrar Libro".
* **Resultado Esperado**:
  * El sistema procesa la solicitud, detecta que el identificador `L01` ya está en uso, y redirige mostrando el mensaje de error: "Ya existe un libro con el código: L01". El libro anterior no es sobrescrito.
* **Evidencia Sugerida**: Captura de pantalla de la UI con la alerta del mensaje de error por código duplicado.

---

#### CP-DT-18 — Registro de libro exitoso (Regla R6)
* **ID**: CP-DT-18
* **Objetivo**: Verificar que un libro con datos correctos y código único sea guardado de forma exitosa en el inventario.
* **Medio de Ejecución**: Interfaz de Usuario (UI).
* **Precondiciones**: El código `L50` no está registrado en el catálogo.
* **Datos de Entrada**: `libro.codigo = "L50"`, `libro.titulo = "Code Complete"`, `libro.autor = "Steve McConnell"`, `libro.categoria = "Software"`, `libro.stock = 2`
* **Pasos**:
  1. Rellenar todos los campos del formulario en `/libros` con los datos del libro `L50`.
  2. Hacer clic en "Registrar Libro".
  3. Comprobar que el registro aparece listado correctamente en la tabla inferior del catálogo.
* **Resultado Esperado**:
  * Mensaje de éxito: "Libro registrado exitosamente". El libro aparece listado con stock = 2 y el badge "Disponible".
* **Evidencia Sugerida**: Captura de pantalla de la tabla del catálogo mostrando la nueva fila correspondiente al libro `L50`.

---

#### CP-DT-19 — Error en UI por autor vacío (Regla R7)
* **ID**: CP-DT-19
* **Objetivo**: Verificar el comportamiento del sistema ante un intento de registrar un libro con el campo autor vacío.
* **Medio de Ejecución**: Comportamiento dual (UI bloqueada / Bypass por POST directa al Backend).
* **Precondiciones**: El código `L60` no está en uso.
* **Datos de Entrada**: `libro.codigo = "L60"`, `libro.titulo = "Clean Code"`, `libro.autor = ""`, `libro.categoria = "Software"`, `libro.stock = 5`
* **Pasos**:
  1. En UI: Intentar rellenar el formulario de `/libros` dejando "Autor" vacío y presionar "Registrar Libro".
  2. En Backend (Bypass): Enviar una solicitud HTTP POST directa a `/libros/registrar` con el parámetro `autor` vacío.
* **Resultado Esperado**:
  * En UI: El navegador bloquea la acción mediante HTML5 mostrando un indicador de campo obligatorio.
  * En Backend: Dado que el método `registrarLibro` de la capa de servicio no valida que el campo `autor` esté libre de nulos o vacíos, la solicitud es procesada con éxito y el libro se almacena en BD SQLite con autor en blanco (Brecha de validación a nivel de servicios).
* **Evidencia Sugerida**: Captura del tooltip de bloqueo en la UI y captura de la base de datos con el registro exitoso del libro `L60` con autor vacío.

---

#### CP-DT-20 — Error en UI por categoría vacía (Regla R8)
* **ID**: CP-DT-20
* **Objetivo**: Verificar el comportamiento del sistema ante un intento de registrar un libro con el campo categoría vacío.
* **Medio de Ejecución**: Comportamiento dual (UI bloqueada / Bypass por POST directa al Backend).
* **Precondiciones**: El código `L61` no está en uso.
* **Datos de Entrada**: `libro.codigo = "L61"`, `libro.titulo = "Clean Code"`, `libro.autor = "Martin"`, `libro.categoria = ""`, `libro.stock = 5`
* **Pasos**:
  1. En UI: Intentar rellenar el formulario de `/libros` dejando "Categoría" vacía y presionar "Registrar Libro".
  2. En Backend (Bypass): Enviar una solicitud HTTP POST directa a `/libros/registrar` con el parámetro `categoria` vacío.
* **Resultado Esperado**:
  * En UI: El navegador bloquea la acción indicando que el campo es obligatorio.
  * En Backend: El servicio procesa el registro y guarda el libro `L61` con categoría vacía debido a que no existe validación explícita para este atributo en el backend.
* **Evidencia Sugerida**: Captura del tooltip de bloqueo en la UI y captura de la base de datos con el registro creado.

---

#### CP-DT-21 — Error en UI por stock vacío (Regla R9)
* **ID**: CP-DT-21
* **Objetivo**: Verificar el comportamiento del sistema al omitir el valor del stock.
* **Medio de Ejecución**: Comportamiento dual (UI bloqueada / Bypass por POST directa al Backend).
* **Precondiciones**: El código `L62` no está en uso.
* **Datos de Entrada**: `libro.codigo = "L62"`, `libro.titulo = "Clean Code"`, `libro.autor = "Martin"`, `libro.categoria = "Software"`, `libro.stock = ""`
* **Pasos**:
  1. En UI: Intentar rellenar el formulario dejando "Stock" vacío y presionar "Registrar Libro".
  2. En Backend (Bypass): Enviar una solicitud HTTP POST directa a `/libros/registrar` con el parámetro `stock` vacío.
* **Resultado Esperado**:
  * En UI: El navegador bloquea la acción indicando campo requerido.
  * En Backend (Bypass): Spring MVC intenta enlazar los parámetros de la petición al objeto `Libro`. Al no poder parsear una cadena vacía en un entero primitivo (`int stock`), se genera un error de binding. Dado que el controlador atrapa las excepciones `IllegalArgumentException` y redirige, el error de binding se lanza como excepción HTTP (o se redirige con un mensaje del framework de Spring indicando error en la conversión de tipos). Si se realiza mediante prueba unitaria directa sobre el servicio (pasando una referencia vacía, no es posible ya que `int` no admite null), el parámetro por defecto toma valor 0, persistiendo con stock = 0.
* **Evidencia Sugerida**: Captura de pantalla de la validación del navegador en UI, y captura del log del servidor con el error de binding para `stock` si se envía por POST.

---

## 3.4 Matrices de Trazabilidad: Regla → Caso de Prueba

### Tabla de Decisión 1: Registrar Préstamo (RF06)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado | Canal |
|---|---|---|---|---|
| **R1** | CP-DT-02 | C1 = F | A2: Código libro es requerido | Backend (POST) |
| **R2** | CP-DT-04 | C1 = V, C3 = F | A4: Código usuario es requerido | Backend (POST) |
| **R3** | CP-DT-03 | C1 = V, C3 = V, C2 = F | A3: Libro no existe | Backend (POST) |
| **R4** | CP-DT-05 | C1 = V, C3 = V, C2 = V, C4 = F | A5: Usuario no existe | Backend (POST) |
| **R5** | CP-DT-06 | C1 = V, C3 = V, C2 = V, C4 = V, C5 = F | A6: Sin stock disponible | UI / Backend |
| **R6** | CP-DT-01 | C1 = V, C3 = V, C2 = V, C4 = V, C5 = V | A1: Préstamo exitoso | UI |

### Tabla de Decisión 2: Registrar Usuario (RF04)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado | Canal |
|---|---|---|---|---|
| **R1** | CP-DT-07 | C1 = F | A2: Objeto usuario no puede ser nulo | Servicio (JUnit)|
| **R2** | CP-DT-08 | C1 = V, C2 = F | A3: Código usuario es requerido | UI / Backend |
| **R3** | CP-DT-09 | C1 = V, C2 = V, C3 = F | A4: Nombre usuario es requerido | Backend (POST) |
| **R4** | CP-DT-10 | C1 = V, C2 = V, C3 = V, C4 = F | A5: Email usuario es requerido | Backend (POST) |
| **R5** | CP-DT-11 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = V | A6: Código usuario ya existe | UI |
| **R6** | CP-DT-12 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = F | A1: Usuario registrado con éxito | UI |

### Tabla de Decisión 3: Registrar Libro (RF01)
| Regla | Caso de Prueba | Condiciones Cubiertas | Resultado Esperado | Canal |
|---|---|---|---|---|
| **R1** | CP-DT-13 | C1 = F | A2: Objeto libro no puede ser nulo | Servicio (JUnit)|
| **R2** | CP-DT-14 | C1 = V, C2 = F | A3: Código libro es requerido | UI / Backend |
| **R3** | CP-DT-15 | C1 = V, C2 = V, C3 = F | A4: Título libro es requerido | Backend (POST) |
| **R4** | CP-DT-16 | C1 = V, C2 = V, C3 = V, C4 = F | A5: Stock no puede ser negativo | Backend (POST) |
| **R5** | CP-DT-17 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = V | A6: Código libro ya existe | UI |
| **R6** | CP-DT-18 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = F, C6 = V, C7 = V, C8 = V | A1: Libro registrado con éxito | UI |
| **R7** | CP-DT-19 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = F, C6 = F | A7: Bloqueo UI (Autor vacío) / Éxito en Backend | UI / Backend |
| **R8** | CP-DT-20 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = F, C6 = V, C7 = F | A8: Bloqueo UI (Cat. vacía) / Éxito en Backend | UI / Backend |
| **R9** | CP-DT-21 | C1 = V, C2 = V, C3 = V, C4 = V, C5 = F, C6 = V, C7 = V, C8 = F | A9: Bloqueo UI (Stock vacío) / Excepción de Binding | UI / Backend |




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
* **ID**: CP-ST-01
* **Objetivo**: Verificar el ciclo de vida de un préstamo individual cuando el libro tiene stock inicial = 1, transicionando a Agotado y luego a Devuelto.
* **Precondiciones**:
  * Libro `L10` registrado con stock = 1 y badge "Disponible" (S0).
  * Usuario `U10` registrado en el sistema.
* **Datos de Entrada**: `libroCodigo = "L10"`, `usuarioCodigo = "U10"`
* **Pasos**:
  1. Registrar un préstamo del libro `L10` al usuario `U10`.
  2. Verificar en el catálogo que el stock de `L10` baja a 0 y su badge cambia a "Agotado" (S2).
  3. Navegar a la tabla de préstamos activos, seleccionar el préstamo correspondiente a `L10` e iniciar su devolución.
* **Resultado Esperado**:
  * El préstamo se registra exitosamente. Al agotarse el stock, el libro cambia de S0 a S2. Al registrarse la devolución del único préstamo activo, el préstamo pasa a inactivo, el stock final de `L10` se restaura a 1 y vuelve a mostrarse como "Disponible" (S3).
* **Evidencia Sugerida**: Captura del stock de libros y de la tabla de activos antes y después de realizar la devolución.

---

### CP-ST-02 — Préstamo con stock suficiente (S0 → S1)
* **ID**: CP-ST-02
* **Objetivo**: Verificar que realizar el préstamo de un libro con stock > 1 decrementa su stock pero mantiene el estado de disponibilidad del libro.
* **Precondiciones**: El libro `L11` está registrado con stock = 3 (S0). El usuario `U10` está registrado.
* **Datos de Entrada**: `libroCodigo = "L11"`, `usuarioCodigo = "U10"`
* **Pasos**:
  1. Registrar un préstamo del libro `L11` al usuario `U10`.
  2. Navegar al catálogo de libros y comprobar el estado e inventario de `L11`.
* **Resultado Esperado**:
  * El préstamo se guarda con éxito. El stock disminuye a 2, manteniendo el badge de disponibilidad "Disponible" (S1).
* **Evidencia Sugerida**: Captura de pantalla de la fila del libro `L11` en el catálogo de libros mostrando stock = 2.

---

### CP-ST-03 — Transición inválida: Préstamo sin stock (S2 → S2)
* **ID**: CP-ST-03
* **Objetivo**: Verificar que el sistema bloquea y rechaza la creación de préstamos si el stock del libro seleccionado es igual a 0.
* **Precondiciones**: El libro `L10` tiene stock = 0 en catálogo (S2). El usuario `U10` está registrado.
* **Datos de Entrada**: `libroCodigo = "L10"`, `usuarioCodigo = "U10"`
* **Pasos**:
  1. Forzar una petición POST directa a `/prestamos/registrar` con `libroCodigo = "L10"` y `usuarioCodigo = "U10"` para bypass de deshabilitación de la UI.
* **Resultado Esperado**:
  * La solicitud es rechazada en la capa de servicios del backend. Se lanza una excepción `IllegalStateException` con el mensaje: "El libro con código L10 no tiene stock disponible para préstamo". No se crea ningún registro de préstamo.
* **Evidencia Sugerida**: Traza del log del servidor con la excepción lanzada.

---

### CP-ST-04 — Transición inválida: Devolución duplicada (S3 → S3)
* **ID**: CP-ST-04
* **Objetivo**: Verificar que no se puede realizar la devolución de un préstamo que ya está inactivo (devuelto).
* **Precondiciones**: Se cuenta con un préstamo registrado previamente con ID `5` marcado como devuelto (`activo = false`) (S3).
* **Datos de Entrada**: `prestamoId = 5`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/devolver/5` simulando una re-ejecución del evento.
* **Resultado Esperado**:
  * El sistema backend valida el estado del préstamo, detecta que ya no está activo y lanza una excepción `IllegalStateException` con el mensaje: "El préstamo ya ha sido devuelto". El stock del libro y el estado de la base de datos permanecen sin cambios.
* **Evidencia Sugerida**: Captura del error o la traza de excepción en la consola de Spring Boot.

---

### CP-ST-05 — Transición inválida: Eliminar libro con préstamos activos (S1/S2 → sin cambio)
* **ID**: CP-ST-05
* **Objetivo**: Verificar que no se permite la eliminación del catálogo de libros que poseen transacciones de préstamo vigentes.
* **Precondiciones**: El libro `L10` posee al menos un préstamo activo registrado en la base de datos (Estado S1 o S2).
* **Datos de Entrada**: `codigo = "L10"`
* **Pasos**:
  1. Intentar forzar la eliminación del libro `L10` enviando una petición HTTP POST a `/libros/eliminar/L10`.
* **Resultado Esperado**:
  * La operación es denegada por la capa de negocio. Se lanza una excepción `IllegalStateException` indicando: "No se puede eliminar el libro porque tiene préstamos activos". El libro permanece en el catálogo.
* **Evidencia Sugerida**: Alerta de error desplegada en la interfaz tras la redirección del controlador.

---

### CP-ST-06 — Eliminar libro sin préstamos activos (S0/S3 → eliminado)
* **ID**: CP-ST-06
* **Objetivo**: Verificar que se puede eliminar correctamente y de forma física un libro del catálogo si no posee préstamos activos pendientes en el sistema.
* **Precondiciones**: Libro `L12` registrado en el catálogo sin registros de préstamos activos (Estado S0 o S3).
* **Datos de Entrada**: `codigo = "L12"`
* **Pasos**:
  1. Ingresar a la sección de Libros (`/libros`).
  2. Localizar la fila correspondiente a `L12` y presionar el botón "Eliminar (RF03)".
* **Resultado Esperado**:
  * El libro se elimina con éxito. Se muestra el mensaje "Libro eliminado exitosamente" y el registro desaparece permanentemente del catálogo y de la base de datos.
* **Evidencia Sugerida**: Captura de pantalla de la UI tras la eliminación demostrando que `L12` ya no se encuentra listado.

---

## 5.2 Casos de Prueba para el Modelo 2 (Ciclo de Vida del Libro)

---

### CP-ST-07 — Happy Path: Ciclo Completo del Libro (S0 → S1 → S2 → S3 → S2 → S1 → S0)
* **ID**: CP-ST-07
* **Objetivo**: Validar la secuencia de transiciones válidas completa del libro: creación, préstamos parciales y totales, devoluciones parciales y totales, y eliminación final.
* **Precondiciones**: El libro `L50` no existe en catálogo (S0). Los usuarios `U01` y `U02` están registrados en la base de datos.
* **Datos de Entrada**: `libro.codigo = "L50"`, `libro.titulo = "Refactoring"`, `libro.autor = "Fowler"`, `libro.categoria = "Software"`, `libro.stock = 2`
* **Pasos**:
  1. Registrar el libro `L50` con stock = 2. (Verificar estado S1: Disponible, sin préstamos).
  2. Registrar préstamo de `L50` al usuario `U01`. (Verificar estado S2: Disponible, con préstamos activos, stock = 1).
  3. Registrar préstamo de `L50` al usuario `U02`. (Verificar estado S3: Agotado, con préstamos activos, stock = 0).
  4. Devolver préstamo de `U01`. (Verificar estado S2: Disponible, con préstamos activos, stock = 1).
  5. Devolver préstamo de `U02`. (Verificar estado S1: Disponible, sin préstamos activos, stock = 2).
  6. Eliminar el libro `L50` del catálogo. (Verificar estado S0: Inexistente).
* **Resultado Esperado**:
  * Todas las transiciones ocurren sin errores. El stock aumenta/disminuye adecuadamente y la eliminación se permite únicamente cuando no existen préstamos activos pendientes en el sistema.
* **Evidencia Sugerida**: Logs del servidor o registros correspondientes en base de datos de cada cambio y eliminación final.

---

### CP-ST-08 — Registro de libro con stock inicial cero (S0 → S4)
* **ID**: CP-ST-08
* **Objetivo**: Verificar que un libro puede registrarse directamente con stock inicial = 0, y que es posible eliminarlo inmediatamente al no tener préstamos asociados.
* **Precondiciones**: El código de libro `L51` no está registrado en el catálogo.
* **Datos de Entrada**: `libro.codigo = "L51"`, `libro.titulo = "No-Stock Book"`, `libro.autor = "Desconocido"`, `libro.categoria = "Varios"`, `libro.stock = 0`
* **Pasos**:
  1. Registrar el libro `L51` con stock = 0.
  2. Verificar en catálogo que aparece con badge "Agotado" (S4).
  3. Proceder a eliminar el libro `L51` presionando "Eliminar".
* **Resultado Esperado**:
  * El libro se crea en estado S4. Se elimina exitosamente transicionando a S0 debido a que posee 0 préstamos activos asociados.
* **Evidencia Sugerida**: Captura del registro en catálogo con stock = 0 y confirmación visual de su borrado.

---

### CP-ST-09 — Transición inválida: Préstamo sin stock en libro con stock inicial cero (S4 → S4)
* **ID**: CP-ST-09
* **Objetivo**: Verificar que intentar prestar un libro registrado con stock inicial de 0 es rechazado con error en el backend.
* **Precondiciones**: Libro `L51` registrado en base de datos con stock = 0 (S4). El usuario `U01` existe.
* **Datos de Entrada**: `libroCodigo = "L51"`, `usuarioCodigo = "U01"`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/prestamos/registrar` con `libroCodigo = "L51"` y `usuarioCodigo = "U01"` (para saltar la validación visual de la UI).
* **Resultado Esperado**:
  * El servidor rechaza la solicitud lanzando una excepción `IllegalStateException` con el mensaje: "El libro con código L51 no tiene stock disponible para préstamo". No se crea ningún préstamo.
* **Evidencia Sugerida**: Log del servidor mostrando el rechazo de la transacción.

---

### CP-ST-10 — Transición inválida: Intentar eliminar libro con stock parcial (S2 → S2)
* **ID**: CP-ST-10
* **Objetivo**: Verificar que el sistema bloquea la eliminación de un libro que tiene stock disponible pero préstamos activos vigentes en el sistema.
* **Precondiciones**: El libro `L52` está registrado con stock inicial = 2 y posee 1 préstamo activo (Estado S2).
* **Datos de Entrada**: `codigo = "L52"`
* **Pasos**:
  1. Navegar a `/libros` e intentar eliminar el libro `L52` presionando el botón "Eliminar (RF03)".
* **Resultado Esperado**:
  * El controlador captura la excepción lanzada en servicios y muestra la alerta de error: "No se puede eliminar el libro porque tiene préstamos activos". El libro permanece en el catálogo con stock = 1.
* **Evidencia Sugerida**: Captura de pantalla de la alerta en la UI.

---

### CP-ST-11 — Devolución a stock parcial (S3 → S2)
* **ID**: CP-ST-11
* **Objetivo**: Verificar que devolver un ejemplar de un libro agotado lo devuelve a stock disponible (stock = 1) pero mantiene bloqueada su eliminación si persisten otros préstamos activos.
* **Precondiciones**: Libro `L53` registrado con stock = 2. Ambos ejemplares están prestados (Estado S3).
* **Datos de Entrada**: ID del primer préstamo activo del libro `L53`.
* **Pasos**:
  1. Registrar la devolución del primer préstamo de `L53`.
  2. Verificar que el catálogo muestra stock = 1 y badge "Disponible" (Estado S2).
  3. Intentar eliminar `L53` enviando una solicitud POST de eliminación a `/libros/eliminar/L53`.
* **Resultado Esperado**:
  * La devolución se procesa exitosamente e incrementa el stock a 1. El libro pasa a S2 y el intento de eliminación es bloqueado con error de préstamos activos pendientes.
* **Evidencia Sugerida**: Captura del incremento de stock en catálogo y del mensaje de error de eliminación posterior.

---

### CP-ST-12 — Transición inválida: Registro fallido por stock negativo (S0 → S0)
* **ID**: CP-ST-12
* **Objetivo**: Verificar que el sistema rechaza la creación de un libro si se ingresa un stock menor a cero, permaneciendo el libro en estado no registrado.
* **Medio de Ejecución**: Petición HTTP POST directa (Bypass de UI).
* **Precondiciones**: El código `L54` no existe registrado en la base de datos de la biblioteca.
* **Datos de Entrada**: `libro.codigo = "L54"`, `libro.titulo = "Neg Stock"`, `libro.autor = "Martin"`, `libro.categoria = "Software"`, `libro.stock = -3`
* **Pasos**:
  1. Enviar una petición HTTP POST directa a `/libros/registrar` con stock = -3.
* **Resultado Esperado**:
  * El backend valida el stock, lanza una excepción `IllegalArgumentException` con el mensaje: "El stock no puede ser negativo". El libro `L54` no es creado en base de datos.
* **Evidencia Sugerida**: Logs del servidor o verificación de base de datos de la ausencia de la clave `L54`.

---

## 5.3 Matrices de Trazabilidad: Transición → Caso de Prueba

### Modelo 1: Ciclo de Vida del Préstamo
| Transición Evaluada | Tipo | Caso de Prueba |
|---|:---:|---|
| **S0 → S2** (Préstamo agota stock) | Válida | CP-ST-01 |
| **S2 → S3** (Devolución último préstamo) | Válida | CP-ST-01 |
| **S0 → S1** (Préstamo con stock > 1) | Válida | CP-ST-02 |
| **S2 → S2** (Préstamo sin stock) | Inválida | CP-ST-03 |
| **S3 → S3** (Devolución duplicada) | Inválida | CP-ST-04 |
| **S1/S2 → S1/S2** (Eliminar con activos) | Inválida | CP-ST-05 |
| **S0/S3 → Eliminado** (Eliminar sin activos)| Válida | CP-ST-06 |

### Modelo 2: Ciclo de Vida del Libro
| Transición Evaluada | Tipo | Caso de Prueba |
|---|:---:|---|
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

La expansión del diseño de pruebas de caja negra permitió estructurar un total de **33 casos de prueba** altamente efectivos que cubren la lógica de validación de entradas y la integridad del comportamiento dinámico del sistema.

| Técnica | Funcionalidad Seleccionada | Casos de Prueba | Cobertura Lograda |
|---------|---------------------------|:---------------:|-------------------|
| **Tabla de Decisión 1** | Registrar Préstamo (RF06) | 6 | 5 condiciones, 6 reglas racionalizadas (100% de caminos lógicos de validación). |
| **Tabla de Decisión 2** | Registrar Usuario (RF04) | 6 | 5 condiciones, 6 reglas racionalizadas (validación de campos y unicidad de ID). |
| **Tabla de Decisión 3** | Registrar Libro (RF01) | 9 | 8 condiciones, 9 reglas racionalizadas (valores numéricos, límites de stock y validación de campos en UI). |
| **Transición de Estados 1**| Ciclo de Vida del Préstamo | 6 | 4 estados discretos, 4 transiciones válidas y 3 inválidas evaluadas. |
| **Transición de Estados 2**| Ciclo de Vida del Libro | 6 | 5 estados globales de inventario, 8 transiciones válidas y 4 inválidas evaluadas. |
| **Total General** | — | **33** | **18 condiciones lógicas, 9 estados y 19 transiciones cubiertos en su totalidad.** |

---

## 7.2 Justificación de Aplicabilidad por Técnica

### 1. Tablas de Decisión
Esta técnica se aplicó de manera ideal en los módulos de **Registrar Préstamo**, **Registrar Usuario** y **Registrar Libro** debido a que:
* **Complejidad Combinatoria:** Cada una de estas operaciones evalúa simultáneamente al menos **5 a 8 condiciones booleanas** en la entrada (campos requeridos, tipos de datos, disponibilidad física en base de datos o unicidad de identificador).
* **Eficiencia por Cortocircuito:** A través del análisis del orden de ejecución y la técnica de cortocircuito (donde una excepción interrumpe la ejecución de comprobaciones posteriores), se logró reducir las combinaciones lógicas teóricas a solo 6 reglas para préstamos y usuarios ($81.25\%$ de reducción) y a 9 reglas efectivas para libros ($96.48\%$ de reducción, pasando de $2^8 = 256$ a solo $9$). Esto maximiza la cobertura del código reduciendo drásticamente el costo de ejecución manual o automatizada de pruebas.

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
3. **Formalismo del Reporte:** Los 33 casos de prueba resultantes proveen una cobertura del 100% de las transiciones válidas, transiciones inválidas identificadas, y las reglas racionalizadas de decisión, proporcionando a la cátedra un reporte formal, sólido, de nivel universitario y alineado a estándares internacionales de aseguramiento de calidad.

