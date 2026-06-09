# 1. Funcionalidades Seleccionadas y Justificación

## Laboratorio "Tester War – Parte II"
**Sistema:** Sistema de Biblioteca Inteligente (Web MVP)  
**Técnicas:** Tabla de Decisión · Pruebas de Transición de Estados  
**Norma de referencia:** ISO/IEC/IEEE 29119-4 §5.2.4 (Decision Table Testing) y §5.2.5 (State Transition Testing)

---

## 1.1 Tabla de Decisión → **Registrar Préstamo (RF06)**

### Funcionalidad seleccionada

El método `registrarPrestamo(String libroCodigo, String usuarioCodigo)` del servicio
[BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java#L117-L140).

### Justificación

La operación de registrar un préstamo evalúa **múltiples condiciones lógicas independientes** antes de determinar la acción resultante. Desde la perspectiva de caja negra, las condiciones observables son:

| # | Condición lógica | Origen observable |
|---|-----------------|-------------------|
| C1 | ¿El código del libro fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C2 | ¿El libro existe en el catálogo? | Búsqueda en sistema |
| C3 | ¿El código del usuario fue proporcionado (no nulo/vacío)? | Validación de entrada |
| C4 | ¿El usuario existe en el sistema? | Búsqueda en sistema |
| C5 | ¿El libro tiene stock disponible (stock > 0)? | Verificación de disponibilidad |

Estas **5 condiciones binarias** interactúan para producir diferentes resultados (préstamo exitoso, o mensajes de error específicos), lo que genera un escenario ideal para la técnica de Tabla de Decisión. La evaluación se realiza de forma secuencial (cortocircuito), lo cual permite racionalizar la tabla a un número manejable de reglas.

> **¿Por qué no otra funcionalidad?**  
> - *Registrar Libro (RF01)* posee validaciones similares pero con menos interacción entre condiciones (son mayormente validaciones de campo individuales).  
> - *Eliminar Libro (RF03)* solo tiene 3 condiciones, lo que produce una tabla demasiado trivial.  
> - RF06 combina validaciones de **dos entidades diferentes** (Libro y Usuario) más una **regla de negocio** (disponibilidad de stock), ofreciendo la mayor riqueza lógica con un número razonable de casos.

---

## 1.2 Transición de Estados → **Ciclo de Vida del Préstamo (RF06 + RF07 + RF03)**

### Funcionalidad seleccionada

El ciclo de vida completo de un préstamo, que involucra la interacción entre:
- [Prestamo.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/model/Prestamo.java) — entidad con campo `activo` (boolean) y `fechaDevolucion`
- [Libro.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/model/Libro.java) — entidad con campo `stock` y métodos `prestar()` / `devolver()`
- `registrarPrestamo()` y `registrarDevolucion()` en [BibliotecaService.java](file:///c:/Users/danie/OneDrive/Documentos/Lab_PruebasDeSoftware/TestBlackBoxOtrogrupo/PS_Lab05/src/main/java/biblioteca/service/BibliotecaService.java#L117-L162)

### Justificación

El préstamo de un libro es un **flujo con estados claramente definidos y transiciones verificables**:

```
Libro Disponible → [Registrar Préstamo] → Préstamo Activo (stock decrementado)
                                              ↓
                        [Registrar Devolución] → Préstamo Devuelto (stock restaurado)
```

Los estados reales del sistema son:

| Estado | Evidencia observable |
|--------|---------------------|
| **Libro Disponible** | `stock > 0`, badge "Disponible" en la UI |
| **Libro Agotado** | `stock == 0`, badge "Agotado" en la UI, libro deshabilitado en el selector de préstamos |
| **Préstamo Activo** | Registro visible en la tabla de préstamos activos, botón "Devolver" disponible |
| **Préstamo Devuelto** | Registro desaparece de préstamos activos, `fechaDevolucion` asignada |

Además, existen **transiciones inválidas verificables**:
- Intentar devolver un préstamo ya devuelto → `IllegalStateException`
- Intentar prestar un libro sin stock → `IllegalStateException`
- Intentar eliminar un libro con préstamos activos → `IllegalStateException`

> **¿Por qué no otra funcionalidad?**  
> - *Registrar Usuario / Registrar Libro* son operaciones de **creación sin ciclo de vida posterior** (no cambian de estado después de la creación).  
> - *Buscar Libro / Buscar Usuario* son operaciones de lectura sin estados.  
> - El préstamo es la **única entidad del sistema con un ciclo de vida observable** que transita entre estados discretos (`activo=true` → `activo=false`), lo que lo convierte en el candidato natural y genuino para State Transition Testing.

---

## Resumen de Selección

| Técnica | Funcionalidad | Requisitos cubiertos | Justificación clave |
|---------|--------------|---------------------|---------------------|
| **Tabla de Decisión** | Registrar Préstamo (RF06) | RF06 | 5 condiciones lógicas combinadas, múltiples resultados diferenciados |
| **Transición de Estados** | Ciclo de Vida del Préstamo | RF06, RF07, RF03, RF08 | Estados discretos reales, transiciones válidas e inválidas, ciclo de vida completo |

# 2. Tabla de Decisión — Registrar Préstamo (RF06)

## 2.1 Identificación de Condiciones y Acciones

### Condiciones de Entrada

| ID | Condición | Valores |
|----|-----------|---------|
| C1 | ¿Código del libro proporcionado (no nulo/vacío)? | V / F |
| C2 | ¿El libro existe en el catálogo? | V / F |
| C3 | ¿Código del usuario proporcionado (no nulo/vacío)? | V / F |
| C4 | ¿El usuario existe en el sistema? | V / F |
| C5 | ¿El libro tiene stock disponible (stock > 0)? | V / F |

### Acciones/Resultados Posibles

| ID | Acción/Resultado |
|----|-----------------|
| A1 | Préstamo registrado exitosamente; stock decrementado en 1 |
| A2 | Error: "El código del libro es requerido" |
| A3 | Error: "El libro con código X no existe" |
| A4 | Error: "El código del usuario es requerido" |
| A5 | Error: "El usuario con código X no existe" |
| A6 | Error: "El libro con código X no tiene stock disponible para préstamo" |

---

## 2.2 Tabla de Decisión Racionalizada

Dado que las condiciones se evalúan secuencialmente (cortocircuito), las combinaciones se racionalizan eliminando las que son lógicamente inalcanzables. Por ejemplo, si C1 = F, el sistema lanza error inmediatamente sin evaluar C2–C5.

| | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** | **R7** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **C1:** Código libro proporcionado | F | V | V | F | V | V | V |
| **C2:** Libro existe | — | F | V | — | V | V | V |
| **C3:** Código usuario proporcionado | — | — | F | V | V | V | V |
| **C4:** Usuario existe | — | — | — | F | F | V | V |
| **C5:** Libro tiene stock disponible | — | — | — | — | — | F | V |
| | | | | | | | |
| **A1:** Préstamo exitoso, stock−1 | | | | | | | ✓ |
| **A2:** Error código libro requerido | ✓ | | | | | | |
| **A3:** Error libro no existe | | ✓ | | | | | |
| **A4:** Error código usuario requerido | | | ✓ | | | | |
| **A5:** Error usuario no existe | | | | ✓ | ✓ | | |
| **A6:** Error sin stock disponible | | | | | | ✓ | |

> **Nota:** El símbolo "—" indica que la condición no es evaluada debido al cortocircuito. La regla R4 captura el caso donde el código del libro es inválido pero el de usuario es válido; sin embargo, dado el orden de evaluación del servicio (`libroCodigo` se valida primero), R1 y R4 producen el mismo error. Se incluyen ambas para documentar la distinción de entradas.

### Orden de evaluación en el servicio (evidencia del código fuente)

```
1. Validar libroCodigo (no null/vacío)     → si falla → A2
2. Validar usuarioCodigo (no null/vacío)    → si falla → A4  
3. Buscar libro por código                  → si no existe → A3
4. Buscar usuario por código                → si no existe → A5
5. Verificar libro.disponible()             → si stock=0 → A6
6. Ejecutar préstamo                        → A1
```

---

## 2.3 Tabla de Decisión Corregida (Eliminando Redundancias)

Aplicando la racionalización por cortocircuito, las reglas efectivas y no redundantes son:

| | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **C1:** Código libro proporcionado | F | V | V | V | V | V |
| **C2:** Libro existe | — | V | V | V | V | F |
| **C3:** Código usuario proporcionado | — | V | V | V | F | — |
| **C4:** Usuario existe | — | V | V | F | — | — |
| **C5:** Libro tiene stock disponible | — | V | F | — | — | — |
| | | | | | | |
| **Resultado** | A2 | A1 | A6 | A5 | A4 | A3 |

**6 reglas** cubren todas las combinaciones relevantes de condiciones, mapeando cada una a un resultado esperado único y verificable.

---

## 2.4 Análisis de Cobertura

| Métrica | Valor |
|---------|-------|
| Total de condiciones | 5 |
| Combinaciones teóricas (2⁵) | 32 |
| Reglas racionalizadas | 6 |
| Tasa de reducción | 81.25% |
| Resultados únicos cubiertos | 6 de 6 (100%) |

Cada regla genera un resultado observable diferente, lo que garantiza una cobertura completa de los caminos de decisión con el mínimo número de casos de prueba.
# 3. Casos de Prueba Derivados de la Tabla de Decisión

## Funcionalidad: Registrar Préstamo (RF06)

---

### CP-DT-01 — Préstamo exitoso con datos válidos (Regla R2)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-01 |
| **Objetivo** | Verificar que el sistema registra un préstamo exitosamente cuando el libro existe, tiene stock disponible, y el usuario existe. |
| **Precondiciones** | 1. El libro con código `L01` está registrado en el catálogo con stock ≥ 1 (ej. stock = 3). <br> 2. El usuario con código `U01` está registrado en el sistema. <br> 3. No existen restricciones que impidan el préstamo. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Seleccionar el libro `L01` del desplegable "Seleccionar Libro". <br> 3. Seleccionar el usuario `U01` del desplegable "Seleccionar Usuario". <br> 4. Hacer clic en el botón "Confirmar Préstamo". |
| **Resultado esperado** | 1. Se muestra el mensaje de éxito: "Préstamo registrado exitosamente". <br> 2. El préstamo aparece en la tabla de "Préstamos Activos" con la fecha actual. <br> 3. El stock del libro `L01` se decrementa en 1 (ej. de 3 a 2). |
| **Evidencia sugerida** | Captura de pantalla del mensaje de éxito, tabla de préstamos activos con el nuevo registro, y catálogo de libros mostrando el stock actualizado. |

---

### CP-DT-02 — Error por código de libro vacío/nulo (Regla R1)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-02 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el código del libro no es proporcionado. |
| **Precondiciones** | 1. El sistema está operativo y accesible. <br> 2. Existen libros y usuarios registrados. |
| **Datos de entrada** | `libroCodigo = ""` (vacío), `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Enviar el formulario mediante solicitud POST directa a `/prestamos/registrar` con `libroCodigo` vacío y `usuarioCodigo = "U01"` (ya que el formulario HTML tiene `required`, se requiere bypass vía herramienta o envío directo). <br> 3. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. Se muestra el mensaje de error: "El código del libro es requerido". <br> 2. No se crea ningún registro de préstamo. <br> 3. El stock de ningún libro es modificado. |
| **Evidencia sugerida** | Captura de pantalla del mensaje de error en la interfaz, o log de la respuesta HTTP mostrando el mensaje de `IllegalArgumentException`. |

---

### CP-DT-03 — Error por libro inexistente (Regla R6)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-03 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el libro especificado no existe en el catálogo. |
| **Precondiciones** | 1. No existe un libro con código `L999` en el catálogo. <br> 2. Existe el usuario con código `U01`. |
| **Datos de entrada** | `libroCodigo = "L999"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Enviar solicitud POST directa a `/prestamos/registrar` con `libroCodigo = "L999"` y `usuarioCodigo = "U01"` (el código `L999` no aparecerá en el desplegable, por lo que se requiere envío directo). <br> 3. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. Se muestra el mensaje de error: "El libro con código L999 no existe". <br> 2. No se crea ningún registro de préstamo. |
| **Evidencia sugerida** | Captura de pantalla del mensaje de error mostrado en la interfaz tras la redirección. |

---

### CP-DT-04 — Error por código de usuario vacío/nulo (Regla R5)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-04 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el código del usuario no es proporcionado. |
| **Precondiciones** | 1. Existe el libro con código `L01` con stock ≥ 1. <br> 2. El sistema está operativo. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = ""` (vacío) |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Enviar solicitud POST directa a `/prestamos/registrar` con `libroCodigo = "L01"` y `usuarioCodigo` vacío (bypass de validación HTML `required`). <br> 3. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. Se muestra el mensaje de error: "El código del usuario es requerido". <br> 2. No se crea ningún registro de préstamo. <br> 3. El stock del libro `L01` no es modificado. |
| **Evidencia sugerida** | Captura de pantalla del mensaje de error y verificación de que el stock del libro no cambió. |

---

### CP-DT-05 — Error por usuario inexistente (Regla R4)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-05 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el usuario especificado no existe en el sistema. |
| **Precondiciones** | 1. Existe el libro con código `L01` con stock ≥ 1. <br> 2. No existe un usuario con código `U999`. |
| **Datos de entrada** | `libroCodigo = "L01"`, `usuarioCodigo = "U999"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Enviar solicitud POST directa a `/prestamos/registrar` con `libroCodigo = "L01"` y `usuarioCodigo = "U999"` (el usuario no aparecerá en el desplegable). <br> 3. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. Se muestra el mensaje de error: "El usuario con código U999 no existe". <br> 2. No se crea ningún registro de préstamo. <br> 3. El stock del libro `L01` no es modificado. |
| **Evidencia sugerida** | Captura de pantalla del mensaje de error en la interfaz. |

---

### CP-DT-06 — Error por libro sin stock disponible (Regla R3)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-DT-06 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el libro existe pero tiene stock = 0. |
| **Precondiciones** | 1. Existe el libro con código `L02` con stock = 0 (agotado). <br> 2. Existe el usuario con código `U01`. |
| **Datos de entrada** | `libroCodigo = "L02"`, `usuarioCodigo = "U01"` |
| **Pasos** | 1. Navegar a la sección "Préstamos" (`/prestamos`). <br> 2. Verificar que el libro `L02` aparece deshabilitado (gris) en el desplegable con indicación "Stock: 0". <br> 3. Enviar solicitud POST directa a `/prestamos/registrar` con `libroCodigo = "L02"` y `usuarioCodigo = "U01"` (bypass del atributo `disabled` del select). <br> 4. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. Se muestra el mensaje de error: "El libro con código L02 no tiene stock disponible para préstamo". <br> 2. No se crea ningún registro de préstamo. <br> 3. En el catálogo, el libro `L02` muestra badge "Agotado". |
| **Evidencia sugerida** | Captura de pantalla del desplegable mostrando el libro deshabilitado, y captura del mensaje de error tras el intento de envío directo. |

---

## Matriz de Trazabilidad: Reglas → Casos de Prueba

| Regla | Caso de Prueba | Condiciones | Resultado |
|-------|---------------|-------------|-----------|
| R1 | CP-DT-02 | C1=F | A2: Código libro requerido |
| R2 | CP-DT-01 | C1=V, C2=V, C3=V, C4=V, C5=V | A1: Préstamo exitoso |
| R3 | CP-DT-06 | C1=V, C2=V, C3=V, C4=V, C5=F | A6: Sin stock disponible |
| R4 | CP-DT-05 | C1=V, C2=V, C3=V, C4=F | A5: Usuario no existe |
| R5 | CP-DT-04 | C1=V, C2=V, C3=F | A4: Código usuario requerido |
| R6 | CP-DT-03 | C1=V, C2=F | A3: Libro no existe |

# 4. Pruebas de Transición de Estados — Ciclo de Vida del Préstamo

## 4.1 Identificación de Estados del Sistema

Los estados se identifican desde la perspectiva de caja negra, basándose en el comportamiento observable del sistema a través de la interfaz web.

| ID | Estado | Descripción | Evidencia observable en la UI |
|----|--------|-------------|-------------------------------|
| S0 | **Libro Disponible, Sin Préstamo** | El libro tiene stock > 0 y no tiene préstamos activos asociados. | Badge "Disponible" en catálogo; libro habilitado en selector de préstamos; botón "Eliminar" funcional. |
| S1 | **Libro Disponible, Con Préstamo Activo** | El libro tiene stock > 0 y al menos un préstamo activo. | Badge "Disponible" en catálogo; préstamo visible en tabla de activos; eliminación del libro bloqueada. |
| S2 | **Libro Agotado, Con Préstamo Activo** | El libro tiene stock = 0 y al menos un préstamo activo. | Badge "Agotado" en catálogo; libro deshabilitado en selector; préstamo visible en tabla de activos; eliminación bloqueada. |
| S3 | **Libro Disponible, Préstamo Devuelto** | El libro tiene stock restaurado y todos los préstamos han sido devueltos. | Badge "Disponible" en catálogo; préstamo desaparece de tabla de activos; botón "Eliminar" funcional. |

---

## 4.2 Identificación de Eventos/Transiciones

| ID | Evento | Descripción |
|----|--------|-------------|
| E1 | **Registrar Préstamo** | Se ejecuta `POST /prestamos/registrar` con libro y usuario válidos. |
| E2 | **Registrar Devolución** | Se ejecuta `POST /prestamos/devolver/{id}` con un préstamo activo. |
| E3 | **Registrar Préstamo (último stock)** | Se ejecuta un préstamo cuando el libro tiene stock = 1 (agota el stock). |
| E4 | **Intentar Préstamo sin stock** | Se intenta prestar un libro con stock = 0. |
| E5 | **Intentar Devolución duplicada** | Se intenta devolver un préstamo ya devuelto. |
| E6 | **Intentar Eliminar Libro** | Se ejecuta `POST /libros/eliminar/{codigo}`. |

---

## 4.3 Tabla de Transición de Estados

| Estado actual | Evento | Estado siguiente | Acción/Resultado |
|---------------|--------|-----------------|------------------|
| S0 (Disponible, sin préstamo) | E1: Registrar Préstamo (stock > 1) | S1 | Préstamo creado; stock−1; préstamo aparece en activos |
| S0 (Disponible, sin préstamo) | E3: Registrar Préstamo (stock = 1) | S2 | Préstamo creado; stock→0; libro cambia a "Agotado" |
| S0 (Disponible, sin préstamo) | E6: Eliminar Libro | — (eliminado) | Libro eliminado exitosamente del catálogo |
| S1 (Disponible, con préstamo) | E1: Registrar Préstamo (stock > 1) | S1 | Nuevo préstamo creado; stock−1 |
| S1 (Disponible, con préstamo) | E3: Registrar Préstamo (stock = 1) | S2 | Nuevo préstamo creado; stock→0; libro cambia a "Agotado" |
| S1 (Disponible, con préstamo) | E2: Devolver (quedan más activos) | S1 | Préstamo devuelto; stock+1 |
| S1 (Disponible, con préstamo) | E2: Devolver (último activo) | S3 | Préstamo devuelto; stock+1; todos devueltos |
| S1 (Disponible, con préstamo) | E6: Eliminar Libro | S1 (sin cambio) | **Error:** "No se puede eliminar el libro porque tiene préstamos activos" |
| S2 (Agotado, con préstamo) | E4: Intentar Préstamo | S2 (sin cambio) | **Error:** "No tiene stock disponible para préstamo" |
| S2 (Agotado, con préstamo) | E2: Devolver (quedan más activos) | S1 | Préstamo devuelto; stock+1; libro vuelve a "Disponible" |
| S2 (Agotado, con préstamo) | E2: Devolver (último activo) | S3 | Préstamo devuelto; stock+1; libro disponible; todos devueltos |
| S2 (Agotado, con préstamo) | E6: Eliminar Libro | S2 (sin cambio) | **Error:** "No se puede eliminar el libro porque tiene préstamos activos" |
| S3 (Disponible, devuelto) | E1: Registrar Nuevo Préstamo | S1 | Nuevo ciclo de préstamo inicia |
| S3 (Disponible, devuelto) | E5: Intentar Devolver otra vez | S3 (sin cambio) | **Error:** "El préstamo ya ha sido devuelto" |
| S3 (Disponible, devuelto) | E6: Eliminar Libro | — (eliminado) | Libro eliminado exitosamente |

---

## 4.4 Secuencia del Camino Feliz (Happy Path)

```
S0 ──[E3: Préstamo (stock=1)]──→ S2 ──[E2: Devolución]──→ S3 ──[E1: Nuevo Préstamo]──→ S1
```

**Descripción narrativa:**

1. **Estado Inicial (S0):** Un libro con código `L01` existe con stock = 1, usuario `U01` registrado. El libro muestra badge "Disponible".
2. **Evento E3 — Registrar Préstamo:** Se presta `L01` a `U01`. El stock cae a 0.
3. **Estado S2:** El libro muestra badge "Agotado", el préstamo aparece en la tabla de activos.
4. **Evento E2 — Registrar Devolución:** Se devuelve el préstamo. El stock sube a 1.
5. **Estado S3:** El libro vuelve a "Disponible", el préstamo desaparece de la tabla de activos.
6. **Evento E1 — Nuevo Préstamo:** Se puede iniciar un nuevo ciclo de préstamo.
7. **Estado S1:** El libro tiene stock reducido pero sigue disponible si tenía más de 1.

---

## 4.5 Secuencias de Transiciones Inválidas/Negativas

### Secuencia Inválida 1: Préstamo sobre libro agotado

```
S2 ──[E4: Intentar Préstamo sin stock]──→ S2 (sin cambio, ERROR)
```

- **Precondición:** Libro con stock = 0 (ya prestado completamente).
- **Resultado:** `IllegalStateException` — "No tiene stock disponible para préstamo".

### Secuencia Inválida 2: Devolución duplicada

```
S3 ──[E5: Intentar Devolución de préstamo ya devuelto]──→ S3 (sin cambio, ERROR)
```

- **Precondición:** El préstamo ya fue devuelto (`activo = false`).
- **Resultado:** `IllegalStateException` — "El préstamo ya ha sido devuelto".

### Secuencia Inválida 3: Eliminar libro con préstamos activos

```
S1/S2 ──[E6: Intentar Eliminar]──→ S1/S2 (sin cambio, ERROR)
```

- **Precondición:** El libro tiene al menos un préstamo activo.
- **Resultado:** `IllegalStateException` — "No se puede eliminar el libro porque tiene préstamos activos".

---

## 4.6 Cobertura Mínima Requerida

### Cobertura de Estados

| Estado | Cubierto por secuencia |
|--------|----------------------|
| S0 | Happy Path (inicio) |
| S1 | Happy Path (final), Secuencia Inválida 3 |
| S2 | Happy Path (paso intermedio), Secuencia Inválida 1, Secuencia Inválida 3 |
| S3 | Happy Path (paso intermedio), Secuencia Inválida 2 |

**4 de 4 estados cubiertos (100%).**

### Cobertura de Transiciones

| Transición | Tipo | Cubierta |
|-----------|------|----------|
| S0 → S2 (E3) | Válida | ✓ Happy Path |
| S0 → S1 (E1) | Válida | ✓ Caso adicional |
| S2 → S3 (E2, último) | Válida | ✓ Happy Path |
| S2 → S1 (E2, quedan más) | Válida | ✓ Caso adicional |
| S3 → S1 (E1) | Válida | ✓ Happy Path |
| S2 → S2 (E4) | Inválida | ✓ Secuencia Inválida 1 |
| S3 → S3 (E5) | Inválida | ✓ Secuencia Inválida 2 |
| S1 → S1 (E6, error) | Inválida | ✓ Secuencia Inválida 3 |
| S0 → eliminado (E6) | Válida | ✓ Caso adicional |
| S3 → eliminado (E6) | Válida | ✓ Caso adicional |

### Número mínimo de casos de prueba

Para lograr cobertura de todos los estados y las transiciones más relevantes (válidas e inválidas):

| Métrica | Valor |
|---------|-------|
| Casos para Happy Path | 1 secuencia (3 pasos) |
| Casos para transiciones inválidas | 3 |
| Casos complementarios (S0→S1, eliminación) | 2 |
| **Total mínimo de casos de prueba** | **6** |

# 5. Casos de Prueba de Transición de Estados

## Funcionalidad: Ciclo de Vida del Préstamo (RF06, RF07, RF03)

---

### CP-ST-01 — Happy Path: Ciclo completo Préstamo → Agotado → Devolución (S0 → S2 → S3)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-01 |
| **Objetivo** | Verificar el ciclo de vida completo de un préstamo: desde un libro disponible con stock = 1, pasando por el estado de agotado, hasta la devolución completa. |
| **Precondiciones** | 1. Existe un libro con código `L10` ("Design Patterns"), stock = 1, badge "Disponible". <br> 2. Existe un usuario con código `U10` ("Ana García"). <br> 3. No hay préstamos activos para este libro. |
| **Datos de entrada** | `libroCodigo = "L10"`, `usuarioCodigo = "U10"` |
| **Pasos** | **Fase 1 — Transición S0 → S2 (Préstamo que agota stock):** <br> 1. Navegar a `/libros` y verificar que `L10` muestra stock = 1 y badge "Disponible". <br> 2. Navegar a `/prestamos`. <br> 3. Seleccionar libro `L10` y usuario `U10`. <br> 4. Hacer clic en "Confirmar Préstamo". <br> 5. Verificar mensaje "Préstamo registrado exitosamente". <br> 6. Navegar a `/libros` y verificar que `L10` muestra stock = 0 y badge "Agotado". <br> 7. Verificar que `L10` aparece deshabilitado en el selector de préstamos. <br> <br> **Fase 2 — Transición S2 → S3 (Devolución):** <br> 8. En la tabla de préstamos activos, localizar el préstamo de `L10` a `U10`. <br> 9. Hacer clic en el botón "Devolver (RF07)". <br> 10. Verificar mensaje "Devolución registrada exitosamente". <br> 11. Verificar que el préstamo desaparece de la tabla de préstamos activos. <br> 12. Navegar a `/libros` y verificar que `L10` muestra stock = 1 y badge "Disponible". |
| **Resultado esperado** | 1. Fase 1: Stock pasa de 1 a 0; estado cambia de "Disponible" a "Agotado"; préstamo aparece en activos. <br> 2. Fase 2: Stock se restaura de 0 a 1; estado cambia de "Agotado" a "Disponible"; préstamo desaparece de activos. |
| **Evidencia sugerida** | Capturas de pantalla en cada paso: (a) catálogo antes del préstamo, (b) mensaje de préstamo exitoso, (c) catálogo mostrando "Agotado", (d) mensaje de devolución exitosa, (e) catálogo mostrando "Disponible" restaurado. |

---

### CP-ST-02 — Préstamo con stock suficiente (S0 → S1)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-02 |
| **Objetivo** | Verificar que un préstamo de un libro con stock > 1 reduce el stock pero mantiene el estado "Disponible". |
| **Precondiciones** | 1. Existe un libro con código `L11` con stock = 3, badge "Disponible". <br> 2. Existe un usuario con código `U10`. |
| **Datos de entrada** | `libroCodigo = "L11"`, `usuarioCodigo = "U10"` |
| **Pasos** | 1. Navegar a `/libros` y verificar que `L11` muestra stock = 3 y badge "Disponible". <br> 2. Navegar a `/prestamos`, seleccionar `L11` y `U10`. <br> 3. Hacer clic en "Confirmar Préstamo". <br> 4. Verificar mensaje de éxito. <br> 5. Navegar a `/libros` y verificar que `L11` muestra stock = 2 y badge sigue siendo "Disponible". <br> 6. Verificar que el préstamo aparece en la tabla de activos. |
| **Resultado esperado** | 1. Stock decrementado de 3 a 2. <br> 2. El libro mantiene badge "Disponible" (stock > 0). <br> 3. Préstamo registrado y visible en tabla de activos. |
| **Evidencia sugerida** | Capturas de pantalla del catálogo antes y después, mostrando el decremento de stock sin cambio de badge. |

---

### CP-ST-03 — Transición inválida: Préstamo de libro agotado (S2 → S2, error)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-03 |
| **Objetivo** | Verificar que el sistema rechaza un préstamo cuando el libro tiene stock = 0 y permanece en el mismo estado. |
| **Precondiciones** | 1. Existe un libro con código `L10` con stock = 0, badge "Agotado". <br> 2. Existe un usuario con código `U10`. <br> 3. El libro `L10` tiene al menos un préstamo activo. |
| **Datos de entrada** | `libroCodigo = "L10"`, `usuarioCodigo = "U10"` |
| **Pasos** | 1. Navegar a `/prestamos` y verificar que `L10` aparece deshabilitado (gris) en el desplegable con texto "(Stock: 0)". <br> 2. Enviar solicitud POST directa a `/prestamos/registrar` con `libroCodigo = "L10"` y `usuarioCodigo = "U10"`. <br> 3. Observar la respuesta del sistema. <br> 4. Navegar a `/libros` y verificar que `L10` sigue con stock = 0 y badge "Agotado". |
| **Resultado esperado** | 1. El sistema muestra el mensaje de error: "El libro con código L10 no tiene stock disponible para préstamo". <br> 2. No se crea ningún préstamo nuevo. <br> 3. El estado del libro no cambia (stock sigue = 0). |
| **Evidencia sugerida** | Captura del desplegable mostrando libro deshabilitado y captura del mensaje de error. |

---

### CP-ST-04 — Transición inválida: Devolución duplicada (S3 → S3, error)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-04 |
| **Objetivo** | Verificar que el sistema rechaza una devolución de un préstamo que ya fue devuelto. |
| **Precondiciones** | 1. Existe un préstamo con ID conocido que ya fue devuelto (activo = false, fechaDevolucion ≠ null). <br> 2. Se conoce el ID del préstamo devuelto (ej. ID = 5). |
| **Datos de entrada** | `prestamoId = 5` (préstamo ya devuelto) |
| **Pasos** | 1. Verificar que el préstamo con ID 5 no aparece en la tabla de préstamos activos (confirma que está devuelto). <br> 2. Enviar solicitud POST directa a `/prestamos/devolver/5`. <br> 3. Observar la respuesta del sistema. <br> 4. Verificar que el stock del libro asociado no se incrementó. |
| **Resultado esperado** | 1. El sistema muestra el mensaje de error: "El préstamo ya ha sido devuelto". <br> 2. No se modifica el estado del préstamo ni el stock del libro. |
| **Evidencia sugerida** | Captura del mensaje de error y verificación del stock del libro inalterado en el catálogo. |

---

### CP-ST-05 — Transición inválida: Eliminar libro con préstamo activo (S1/S2 → sin cambio, error)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-05 |
| **Objetivo** | Verificar que el sistema impide la eliminación de un libro que tiene préstamos activos. |
| **Precondiciones** | 1. Existe un libro con código `L10` que tiene al menos un préstamo activo. <br> 2. El libro aparece en el catálogo de libros. |
| **Datos de entrada** | `codigo = "L10"` |
| **Pasos** | 1. Navegar a `/libros`. <br> 2. Localizar el libro `L10` en la tabla del catálogo. <br> 3. Hacer clic en el botón "Eliminar (RF03)" del libro `L10`. <br> 4. Confirmar la eliminación en el cuadro de diálogo JavaScript. <br> 5. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. El sistema muestra el mensaje de error: "No se puede eliminar el libro porque tiene préstamos activos". <br> 2. El libro sigue apareciendo en el catálogo sin cambios. <br> 3. Los préstamos activos asociados no se ven afectados. |
| **Evidencia sugerida** | Captura del mensaje de error y verificación de que el libro sigue en el catálogo y los préstamos activos persisten. |

---

### CP-ST-06 — Eliminar libro sin préstamos activos (S0/S3 → eliminado)

| Campo | Detalle |
|-------|---------|
| **ID** | CP-ST-06 |
| **Objetivo** | Verificar que el sistema permite eliminar un libro que no tiene préstamos activos (todos devueltos o nunca prestado). |
| **Precondiciones** | 1. Existe un libro con código `L12` sin préstamos activos (estado S0 o S3). <br> 2. El libro aparece en el catálogo. |
| **Datos de entrada** | `codigo = "L12"` |
| **Pasos** | 1. Navegar a `/libros`. <br> 2. Verificar que el libro `L12` aparece en el catálogo. <br> 3. Hacer clic en el botón "Eliminar (RF03)" del libro `L12`. <br> 4. Confirmar la eliminación en el cuadro de diálogo JavaScript. <br> 5. Observar la respuesta del sistema. |
| **Resultado esperado** | 1. El sistema muestra el mensaje de éxito: "Libro eliminado exitosamente". <br> 2. El libro `L12` desaparece del catálogo. <br> 3. El libro `L12` ya no aparece en el selector de préstamos. |
| **Evidencia sugerida** | Captura del mensaje de éxito y captura del catálogo sin el libro `L12`. |

---

## Matriz de Trazabilidad: Transiciones → Casos de Prueba

| Transición | Tipo | Caso de Prueba |
|-----------|------|---------------|
| S0 → S2 (E3: préstamo, stock=1) | Válida | CP-ST-01 (Fase 1) |
| S2 → S3 (E2: devolución, último) | Válida | CP-ST-01 (Fase 2) |
| S0 → S1 (E1: préstamo, stock>1) | Válida | CP-ST-02 |
| S2 → S2 (E4: préstamo sin stock) | Inválida | CP-ST-03 |
| S3 → S3 (E5: devolución duplicada) | Inválida | CP-ST-04 |
| S1/S2 → S1/S2 (E6: eliminar con activos) | Inválida | CP-ST-05 |
| S0/S3 → eliminado (E6: eliminar sin activos) | Válida | CP-ST-06 |

**Total: 6 casos de prueba cubren 4 estados, 4 transiciones válidas y 3 transiciones inválidas.**
# 6. Código PlantUML

## 6.1 Diagrama de Transición de Estados — Ciclo de Vida del Préstamo

```plantuml
@startuml DiagramaTransicionEstados_CicloVidaPrestamo

' ============================================================
' Diagrama de Transición de Estados
' Sistema de Biblioteca Inteligente — Ciclo de Vida del Préstamo
' Técnica: State Transition Testing (ISO/IEC/IEEE 29119-4 §5.2.5)
' Funcionalidades: RF06 (Registrar Préstamo), RF07 (Devolución), RF03 (Eliminar Libro)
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

' --- Estados ---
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

---

## 6.2 Diagrama de Decisión/Flujo — Registrar Préstamo (RF06)

```plantuml
@startuml DiagramaDecision_RegistrarPrestamo

' ============================================================
' Diagrama de Flujo de Decisión
' Sistema de Biblioteca Inteligente — Registrar Préstamo (RF06)
' Técnica: Decision Table Testing (ISO/IEC/IEEE 29119-4 §5.2.4)
' Corresponde a las Reglas R1–R6 de la Tabla de Decisión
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

' --- C1: Validar código del libro ---
if (C1: ¿libroCodigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A2: ERROR\n"El código del libro\nes requerido"\n──────────\n**Regla R1**;
    stop
endif

' --- C3: Validar código del usuario ---
' Nota: En el servicio, la validación del código de usuario
' ocurre ANTES de buscar el libro en la BD
if (C3: ¿usuarioCodigo\nproporcionado\n(no null/vacío)?) then (Sí)
else (No)
    #FFCDD2:A4: ERROR\n"El código del usuario\nes requerido"\n──────────\n**Regla R5**;
    stop
endif

' --- C2: Buscar libro en BD ---
if (C2: ¿Libro existe\nen el catálogo?) then (Sí)
else (No)
    #FFCDD2:A3: ERROR\n"El libro con código X\nno existe"\n──────────\n**Regla R6**;
    stop
endif

' --- C4: Buscar usuario en BD ---
if (C4: ¿Usuario existe\nen el sistema?) then (Sí)
else (No)
    #FFCDD2:A5: ERROR\n"El usuario con código X\nno existe"\n──────────\n**Regla R4**;
    stop
endif

' --- C5: Verificar disponibilidad ---
if (C5: ¿Libro tiene\nstock disponible\n(stock > 0)?) then (Sí)
else (No)
    #FFCDD2:A6: ERROR\n"No tiene stock disponible\npara préstamo"\n──────────\n**Regla R3**;
    stop
endif

' --- Flujo exitoso ---
#C8E6C9:libro.prestar()\nstock--;
#C8E6C9:Crear Prestamo(\nlibro, usuario,\nfechaActual);
#C8E6C9:A1: ÉXITO\n"Préstamo registrado\nexitosamente"\n──────────\n**Regla R2**;

stop

legend right
  |= Regla |= Condiciones |= Resultado |
  | R1 | C1=F | A2: Código libro requerido |
  | R2 | Todas=V | A1: Préstamo exitoso |
  | R3 | C1-C4=V, C5=F | A6: Sin stock |
  | R4 | C1-C3=V, C4=F | A5: Usuario no existe |
  | R5 | C1=V, C3=F | A4: Código usuario req. |
  | R6 | C1=V, C2=F | A3: Libro no existe |
endlegend

@enduml
```

---

## 6.3 Instrucciones de Uso

### Renderizar los diagramas

Los diagramas PlantUML pueden renderizarse de las siguientes formas:

1. **PlantUML Online Server:**
   - Visitar: https://www.plantuml.com/plantuml/uml
   - Pegar el código entre `@startuml` y `@enduml`
   - Descargar la imagen generada en formato PNG o SVG

2. **Visual Studio Code:**
   - Instalar la extensión "PlantUML" (jebbs.plantuml)
   - Abrir el archivo `.puml` o `.md`
   - Usar `Alt+D` para previsualizar

3. **IntelliJ IDEA:**
   - Instalar el plugin "PlantUML Integration"
   - Crear archivo `.puml` y visualizar en panel lateral

4. **Línea de comandos:**
   ```bash
   java -jar plantuml.jar DiagramaTransicionEstados.puml
   ```

### Archivos sugeridos

Para uso directo, se recomienda guardar cada diagrama en archivos separados:

- `diagrama_estados_prestamo.puml` → Diagrama 6.1
- `diagrama_decision_prestamo.puml` → Diagrama 6.2

# 7. Conclusión para el Informe de Laboratorio

## 7.1 Resumen de Resultados

El presente laboratorio "Tester War – Parte II" aplicó exitosamente las técnicas de **Tabla de Decisión** y **Pruebas de Transición de Estados** sobre el Sistema de Biblioteca Inteligente (Web MVP), complementando las pruebas de Partición de Equivalencia (PE) y Análisis de Valores Límite (AVL) realizadas anteriormente.

### Técnicas aplicadas y cobertura alcanzada

| Técnica | Funcionalidad | Casos de prueba | Cobertura |
|---------|--------------|-----------------|-----------|
| **Tabla de Decisión** | Registrar Préstamo (RF06) | 6 | 5 condiciones, 6 resultados únicos (100% de reglas racionalizadas) |
| **Transición de Estados** | Ciclo de Vida del Préstamo (RF06, RF07, RF03) | 6 | 4 estados, 4 transiciones válidas, 3 transiciones inválidas |
| **Total** | — | **12** | — |

---

## 7.2 Análisis de Aplicabilidad

### Tabla de Decisión — Registrar Préstamo (RF06)

La funcionalidad `registrarPrestamo` demostró ser el candidato óptimo para la técnica de Tabla de Decisión debido a la interacción de **cinco condiciones lógicas** que determinan el resultado de la operación. A partir de las 32 combinaciones teóricas (2⁵), se racionalizaron **6 reglas** mediante el análisis de cortocircuito en la evaluación secuencial de condiciones, logrando una **reducción del 81.25%** en el número de casos necesarios sin pérdida de cobertura funcional.

Cada regla mapea a un resultado observable y verificable en la interfaz web, lo que permite su ejecución como prueba de caja negra pura.

### Transición de Estados — Ciclo de Vida del Préstamo

El préstamo de libros es la **única entidad del sistema con un ciclo de vida observable** que transita entre estados discretos. Se identificaron 4 estados y 7 transiciones (4 válidas, 3 inválidas), cubriendo el flujo completo desde la disponibilidad del libro hasta su posible eliminación.

Las transiciones inválidas fueron especialmente valiosas para verificar la robustez del sistema:
- El intento de prestar un libro agotado es correctamente rechazado.
- La devolución duplicada es detectada y bloqueada.
- La eliminación de libros con préstamos activos es impedida apropiadamente.

---

## 7.3 Observaciones Técnicas

1. **Validación dual (frontend + backend):** La interfaz web utiliza atributos HTML (`required`, `disabled`) como primera barrera de validación, pero el servicio implementa validaciones completas a nivel de backend. Los casos de prueba de las reglas R1, R5, R6 y R4 de la Tabla de Decisión requieren bypass de la validación HTML para probar la lógica del servidor.

2. **Consistencia del modelo de datos:** El campo `activo` (boolean) del modelo `Prestamo` y el campo `stock` (int) del modelo `Libro` son las variables de estado que determinan las transiciones. La ausencia de un estado formal enumerado no impide la aplicación de State Transition Testing, ya que los estados son derivables de la combinación de estos campos.

3. **Independencia de las técnicas:** Las dos técnicas seleccionadas son complementarias:
   - La Tabla de Decisión cubre la **lógica de validación** en el punto de entrada del préstamo.
   - La Transición de Estados cubre el **comportamiento temporal** del ciclo de vida posterior.

---

## 7.4 Conclusiones

1. La selección de funcionalidades fue guiada por el análisis del código fuente y los requisitos documentados (REQUIREMENTS.md), eligiendo las funcionalidades que genuinamente presentan la estructura lógica adecuada para cada técnica.

2. Se evitó forzar técnicas sobre funcionalidades inadecuadas. Las operaciones de registro simple (Registrar Libro, Registrar Usuario) no presentan ciclos de vida de estados, y las operaciones de búsqueda no involucran múltiples condiciones combinadas relevantes.

3. Con **12 casos de prueba** en total (6 por cada técnica), se logra una cobertura significativa de la lógica de negocio crítica del sistema, demostrando que un enfoque de caja negra bien diseñado no requiere un volumen excesivo de casos para ser efectivo.

4. Todos los casos de prueba son ejecutables directamente contra la interfaz web del sistema o mediante solicitudes HTTP directas, sin necesidad de acceso al código fuente, cumpliendo con el principio fundamental de las pruebas de caja negra según la norma ISO/IEC/IEEE 29119.

---

**Autores del análisis de pruebas:**  
Curso: Pruebas de Software  
Laboratorio: "Tester War – Parte II"  
Universidad Nacional de San Agustín (UNSA)




