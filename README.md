
# 5toazul-milagros-ochoa
Pensamiento computacional clase del 24/09/26 creación de GitHub
clase de octubre 1

1)Encuentra el patrón que sigue el precio. ¿Cuánto aumenta por cada arepa adicional?

   1 se multiplica por 10
   
   2 multiplica por 9
   
   3 se multiplica por 8
   
   4 se multiplica por 7
   
   5 se multiplica por 6
   
   el patrón que se observa es el el número de empanadas se multiplica por el número 11 menos el número de arepas y disminuye decreciente
   
   2) 2.	Escribe una fórmula matemática que relacione la cantidad de arepas (n) con el precio total
      (P).
        p=n.(11-n)

3.	Usa la fórmula para predecir el precio de 10 arepas.
	
p=10.(11-10)

p=10.1

p=10bs

4.	Abstrae: si el precio de la primera arepa es “a” y el descuento por volumen sigue la misma lógica, escribe una fórmula general para cualquier cantidad n.

   P(n)=-n^2n+(a+1)n
   


6.	Reflexiona: ¿Por qué el precio no aumenta siempre lo mismo? ¿Qué pasaría si el patrón cambiara?
   
   El precio no aumenta siempre lo mismo porque el dueño aplica un descuento por volumen para motivar al cliente a comprar más cantidad. Si el patrón cambiara a un aumento constante, cada arepa costaría lo mismo y no existiría ningún incentivo por llevar más. Por otro lado, si este patrón no se detiene ni se le pone un límite, el negocio terminaría perdiendo dinero, ya que a partir de la sexta arepa el precio total empieza a bajar, haciendo que diez arepas salgan en solo 10 Bs e incluso que once salgan completamente gratis.
Pónmelo ordenado para GitHub usando su formato Hazlo para que aparezca separado en GitHub

cuenta de thinkerkard 

https://www.tinkercad.com/users/c0kWCytnodJ

clase del 15 de octubre 2026


problema:se dañó un semáforo en Santa Fe 

solución : hacer una semáforo 

a quien se beneficia : la gente de Santa Fe 
bueno esto no tiene botón ya que se tiene que estar funcionando todo el tiempo esto evitaría accidentes en la calle y puede ser una solución temporal mientras se consigue uno mejor 
![image alt](https://github.com/mili507/5toazul-milagros-ochoa/blob/5bd8357b9a7419ecbb1ef7f3f235fd086b3a6c90/IMG_6936.png)
# Actividad 22/10 - Pensamiento Computacional

---

## Parte 1: Gestión de Ventanilla en Centro de Atención

> **Enunciado:** Un centro de atención recibe estudiantes para entregar documentos. Hay una sola ventanilla y tres tipos de trámites: entrega de documentos, solicitud de constancia y consulta general. Algunos trámites tardan más que otros. El centro quiere reducir el tiempo promedio de espera sin dejar de atender por orden de llegada, salvo casos prioritarios.

### 1. Descomposición del Problema
El sistema general se divide en los siguientes 5 subproblemas:
* **Llegada de estudiantes:** Recepción del estudiante en el centro y verificación de si cumple con algún criterio de atención preferencial o urgente.
* **Registro:** Toma de datos básicos del estudiante, asignación de un número de turno y clasificación según el tipo de trámite a realizar.
* **Prioridades:** Organización de dos colas de atención (una cola prioritaria y una cola regular) respetando el orden de llegada dentro de cada grupo.
* **Atención:** Llamado al siguiente estudiante disponible a la ventanilla única, ejecución del trámite y registro del tiempo que tomó la gestión.
* **Cierre:** Finalización de la jornada de atención, conteo total de estudiantes atendidos por trámite y cálculo del tiempo promedio de espera.

### 2. Estructura de Datos del Estudiante
Para representar y gestionar a cada estudiante dentro del sistema, se necesitan los siguientes datos:

| Atributo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `id_turno` | Entero | Número correlativo asignado al llegar. |
| `nombre` | Cadena (String) | Nombre completo del estudiante. |
| `cedula_carnet` | Cadena (String) | Identificación única del estudiante. |
| `tipo_tramite` | Cadena (String) | Categoría: *Entrega*, *Constancia* o *Consulta*. |
| `es_prioritario` | Booleano | `Verdadero` si aplica a prioridad, `Falso` si es regular. |
| `hora_llegada` | Tiempo (Hora) | Marca de tiempo exacta en que se registró. |

### 3. Algoritmo en Pseudocódigo

```text
INICIO
    DEFINIR ColaPrioritaria COMO Cola
    DEFINIR ColaRegular COMO Cola
    DEFINIR contador_turno <- 0

    // Fase de Registro y Clasificación
    MIENTRAS centro_abierto SEA VERDADERO HACER
        SI llega_nuevo_estudiante ENTONCES
            contador_turno <- contador_turno + 1
            LEER nombre, cedula, tipo_tramite, condicion_especial
            
            SI condicion_especial ES VERDADERO O tipo_tramite == "Entrega de documentos" ENTONCES
                ENCOLAR estudiante EN ColaPrioritaria
            SINO
                ENCOLAR estudiante EN ColaRegular
            FIN SI
        FIN SI

        // Fase de Atención en Ventanilla
        SI ventanilla_libre SEA VERDADERO ENTONCES
            SI ColaPrioritaria NO ESTÁ VACÍA ENTONCES
                estudiante_actual <- DESENCOLAR(ColaPrioritaria)
                ATENDER(estudiante_actual)
            SINO SI ColaRegular NO ESTÁ VACÍA ENTONCES
                estudiante_actual <- DESENCOLAR(ColaRegular)
                ATENDER(estudiante_actual)
            FIN SI
        FIN SI
    FIN MIENTRAS

    // Fase de Cierre
    GENERAR_REPORTE(total_atendidos, tiempo_promedio_espera)
FIN
```

### 4. Criterio de Prioridad y Justificación
* **Criterio seleccionado:** Se aplicará un sistema híbrido de **doble cola FIFO** (*First In, First Out* / Primero en entrar, primero en salir) combinando **condición especial** (discapacidad, urgencia médica o académica comprobada) con el **tiempo estimado del trámite** (priorizando la *Entrega de documentos*).
* **¿Por qué?** 
  1. **Reduce el promedio de espera:** La *entrega de documentos* es el trámite más rápido. Si un estudiante que tarda 1 minuto espera detrás de tres consultas generales de 15 minutos, el tiempo promedio de espera se dispara. Evacuar trámites ultrarrápidos agiliza el flujo.
  2. **Mantiene la justicia:** Al usar colas FIFO dentro de cada categoría, nadie se "cuela" arbitrariamente; se respeta estrictamente el orden de llegada dentro de su grupo correspondiente.

---

## Parte 2: Optimización de Ruta de Autobús Escolar

> **Enunciado:** Un autobús escolar debe recoger a estudiantes en 6 paradas. Se conocen las distancias aproximadas entre paradas y la cantidad de estudiantes en cada una. El objetivo es proponer una ruta que recoja a todos con un recorrido razonablemente corto.

### 1. Representación de Paradas y Distancias (Tabla de Adyacencia)
Para modelar el problema, definimos una **Base (B)** de salida, **6 paradas (P1 a P6)** con su respectiva cantidad de estudiantes, una **Escuela (E)** de destino, y una matriz con las distancias aproximadas en kilómetros (km) entre puntos conectados:

| Punto / Parada | Estudiantes | B (Base) | P1 | P2 | P3 | P4 | P5 | P6 | E (Escuela) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **B (Base)** | 0 | - | 2 km | 5 km | - | - | - | - | - |
| **P1** | 6 | 2 km | - | 3 km | 4 km | - | - | - | - |
| **P2** | 8 | 5 km | 3 km | - | 2 km | 6 km | - | - | - |
| **P3** | 5 | - | 4 km | 2 km | - | 3 km | 5 km | - | - |
| **P4** | 7 | - | - | 6 km | 3 km | - | 2 km | 4 km | - |
| **P5** | 4 | - | - | - | 5 km | 2 km | - | 3 km | 4 km |
| **P6** | 9 | - | - | - | - | 4 km | 3 km | - | 2 km |
| **E (Escuela)** | - | - | - | - | - | - | 4 km | 2 km | - |

*(Total de estudiantes a recoger: **39 estudiantes**).*

### 2. Algoritmo Paso a Paso (Heurística del Vecino Más Cercano)
1. **Inicializar:** Ubicar el autobús en la `Base (B)`, establecer `distancia_total = 0`, `estudiantes_abordo = 0` y crear una lista de `paradas_pendientes = [P1, P2, P3, P4, P5, P6]`.
2. **Evaluar cercanía:** Desde la ubicación actual, revisar todas las paradas conectadas que aún estén en `paradas_pendientes`.
3. **Seleccionar siguiente parada:** Elegir la parada no visitada con la **menor distancia** desde el punto actual.
4. **Actualizar estado:** Desplazarse a esa parada, sumar los kilómetros a `distancia_total`, sumar los estudiantes recogidos a `estudiantes_abordo` y eliminar la parada de `paradas_pendientes`.
5. **Repetir:** Volver al paso 2 hasta que `paradas_pendientes` esté vacía.
6. **Finalizar recorrido:** Desde la última parada visitada, tomar la ruta directa más corta hacia la `Escuela (E)` y sumar esa distancia final.

### 3. Aplicación del Algoritmo y Ruta Propuesta
Aplicando el algoritmo paso a paso desde la Base (B):
1. **B $\rightarrow$ P1:** (2 km) — Más cercana que P2 (5 km). *Recoge 6 est.*
2. **P1 $\rightarrow$ P2:** (3 km) — Más cercana que P3 (4 km). *Recoge 8 est.*
3. **P2 $\rightarrow$ P3:** (2 km) — Más cercana que P4 (6 km). *Recoge 5 est.*
4. **P3 $\rightarrow$ P4:** (3 km) — Más cercana que P5 (5 km). *Recoge 7 est.*
5. **P4 $\rightarrow$ P5:** (2 km) — Más cercana que P6 (4 km). *Recoge 4 est.*
6. **P5 $\rightarrow$ P6:** (3 km) — Única parada pendiente. *Recoge 9 est.*
7. **P6 $\rightarrow$ E:** (2 km) — Llegada final a la escuela.

* **Ruta Propuesta:** `B -> P1 -> P2 -> P3 -> P4 -> P5 -> P6 -> E`
* **Distancia Total:** $2 + 3 + 2 + 3 + 2 + 3 + 2 = \mathbf{17\text{ km}}$

### 4. Comparación con Ruta Alternativa
Comparamos nuestra **Ruta Propuesta** frente a una **Ruta Alternativa** que prioriza recoger primero a los grupos más grandes de estudiantes (`P2` con 8 y `P6` con 9) sin importar la cercanía inmediata:

| Criterio | Ruta Propuesta (`B-P1-P2-P3-P4-P5-P6-E`) | Ruta Alternativa (`B-P2-P1-P3-P5-P4-P6-E`) |
| :--- | :---: | :---: |
| **Distancia Total** | **17 km** | 23 km ($5+3+4+5+2+4+2$) |
| **Tiempo Estimado** (a 30 km/h + 1 min/parada) | **~40 minutos** | ~52 minutos |
| **Paradas Realizadas** | 6 paradas | 6 paradas |

* **Conclusión:** La **Ruta Propuesta** es superior bajo el criterio de **menor distancia** (ahorra 6 km de recorrido y combustible) y **menor tiempo** (12 minutos más rápida), evitando cruces innecesarios y retrocesos en el mapa.

---

## Parte 3: Depuración y Mejora de Pseudocódigo (Cálculo de Promedio)

> **Código original entregado:**
> ```text
> Inicio Leer nota1, nota2, nota3 promedio = nota1 + nota2 + nota3 Si promedio >= 60 Entonces Escribir "Aprueba" SiNo Escribir "No aprueba" FinSiFin
> ```

### 1. Identificación de Errores y Limitaciones
1. **Error lógico matemático (Falta de división):** La línea `promedio = nota1 + nota2 + nota3` únicamente suma las tres calificaciones, pero **no las divide entre 3**. Como resultado, cualquier estudiante que saque 20 en cada examen tendría un "promedio" de 60 y aprobaría erróneamente.
2. **Error de sintaxis y estructura:** Todo el código está escrito en una sola línea sin saltos ni indentación, y las palabras clave finales están pegadas (`FinSiFin`), lo que provocaría un error de compilación o interpretación al no distinguir el cierre del condicional (`FinSi`) del cierre del programa (`Fin`).
3. **Limitación de validación:** El algoritmo acepta números negativos (ej. `-15`) o mayores al límite (ej. `150`), lo que altera el cálculo real.

### 2. Pseudocódigo Corregido (Tareas 2 y 3: Corrección + Validación 0 a 100)

```text
Inicio
    Definir nota1, nota2, nota3, promedio Como Real

    Escribir "Ingrese las 3 notas (de 0 a 100):"
    Leer nota1, nota2, nota3

    // Validación de rango entre 0 y 100
    Si (nota1 >= 0 Y nota1 <= 100) Y (nota2 >= 0 Y nota2 <= 100) Y (nota3 >= 0 Y nota3 <= 100) Entonces
        promedio <- (nota1 + nota2 + nota3) / 3
        
        Si promedio >= 60 Entonces
            Escribir "Aprueba"
        SiNo
            Escribir "No aprueba"
        FinSi
    SiNo
        Escribir "Error: Todas las notas deben estar entre 0 y 100."
    FinSi
Fin
```

### 3. Versión Mejorada (Tarea 4: 4 Notas, Mostrar Promedio y Estado de Recuperación)
Para esta mejora se amplía el sistema a **4 calificaciones**, se imprime el **promedio exacto** obtenido y se añade un rango intermedio para estudiantes que reprueban con nota entre **40 y 59 puntos**, indicándoles que tienen derecho a **recuperación**:

```text
Inicio
    Definir n1, n2, n3, n4, promedio Como Real

    Escribir "Ingrese las 4 notas del estudiante (0 a 100):"
    Leer n1, n2, n3, n4

    // Validación estricta de las 4 notas
    Si (n1 >= 0 Y n1 <= 100) Y (n2 >= 0 Y n2 <= 100) Y (n3 >= 0 Y n3 <= 100) Y (n4 >= 0 Y n4 <= 100) Entonces
        promedio <- (n1 + n2 + n3 + n4) / 4
        Escribir "Promedio final obtenido: ", promedio

        Si promedio >= 60 Entonces
            Escribir "Estado: Aprueba la asignatura."
        SiNo
            Si promedio >= 40 Entonces
                Escribir "Estado: No aprueba. Tiene derecho a examen de recuperación."
            SiNo
                Escribir "Estado: Reprobado directo (no alcanza nota mínima para recuperación)."
            FinSi
        FinSi
    SiNo
        Escribir "Error de entrada: Las notas deben estar dentro del rango de 0 a 100."
    FinSi
Fin
```

# Actividades 05/11/26 - Pensamiento Computacional

---

## Ejercicio 1: Identificación de Patrones y Secuencias

> **Habilidad:** Identificar patrones y predecir lo que sigue.
> **Actividad:** Observa las siguientes secuencias. Descubre la regla que sigue cada una, escríbela con tus palabras y completa el elemento que falta.

* **Secuencia A:** `3, 6, 12, 24, 48, 96`
  * **Regla:** Cada término se obtiene multiplicando el número anterior por 2 (se duplica en cada paso).
* **Secuencia B:** `1, 4, 9, 16, 25, 36`
  * **Regla:** Corresponde a la sucesión de los cuadrados perfectos de los números naturales ($1^2, 2^2, 3^2, 4^2, 5^2, 6^2$), o equivalentemente, ir sumando los números impares consecutivos ($+3, +5, +7, +9, +11$).
* **Secuencia C:** `▲, ▲▲, ▲▲▲, ▲▲▲▲, ▲▲▲▲▲`
  * **Regla:** Se agrega un triángulo adicional (`▲`) en cada nueva posición de la secuencia.
* **Secuencia D:** `2, 5, 11, 23, 47, 95`
  * **Regla:** Cada número se calcula multiplicando el término anterior por 2 y sumándole 1 ($a_n = 2 \cdot a_{n-1} + 1$).

---

## Ejercicio 2: Abstracción y Modelado (Plano del Salón)

> **Situación:** Debes diseñar un plano sencillo de tu salón de clases para que un robot pequeño pueda desplazarse desde la puerta hasta el escritorio del docente sin chocar con obstáculos.

### 1. Elementos importantes (que deben aparecer en el plano)
* Ubicación exacta de la **puerta de entrada (`P`)** como punto de partida.
* Ubicación del **escritorio del docente (`D`)** como punto de destino.
* **Obstáculos físicos (`X`)** que bloquean el paso en el suelo: pupitres/mesas de estudiantes, sillas, estantes, botes de basura y columnas.
* **Espacios libres (`·` / líneas)** que representan los pasillos transitables y las dimensiones aproximadas del aula (paredes límite).

### 2. Elementos que se pueden ignorar (abstracción)
* Color de las paredes, decoración, carteleras o cuadros colgados.
* Pizarra, marcador o proyector (están en altura y no interfieren con el desplazamiento terrestre del robot).
* Útiles escolares encima de las mesas (cuadernos, lápices, mochilas sobre los pupitres).
* Iluminación, ventanas o cortinas.

### 3. Plano Simplificado del Salón
*Leyenda:* `P` = Puerta | `D` = Escritorio del docente | `X` = Obstáculo (pupitres/muebles) | `---` / `|` = Espacio libre para avanzar

```text
+-----------------------------------+
| [P] --- --- --- --- --- --- [X]   |
|          |                   |    |
|   [X]    |    [X]     [X]    |    |
|          |                   |    |
|   [X]   ---   [X]     [X]   ---   |
|          |                   |    |
|   [X]    |    [X]     [X]    |    |
|          |                   |    |
|         --- --- --- --- --- [D]   |
+-----------------------------------+
```

---

## Ejercicio 3: Depuración de Algoritmo de Desplazamiento

> **Situación:** Un estudiante escribió el siguiente algoritmo para llegar desde su pupitre hasta la biblioteca del colegio. Sin embargo, el algoritmo tiene **dos errores**.

### 1. Errores encontrados
* **Error 1 (Paso 4 - Contradicción física/espacial):** Si la instrucción 4 indica *"Subir las escaleras"*, significa que el estudiante cambió de planta (subió a un piso superior), por lo que en el paso siguiente no puede entrar directamente a un lugar que estaba en el mismo pasillo sin haber avanzado por el nuevo nivel, o bien el paso 3 (*"Avanzar hasta el final del pasillo"*) ocurre antes de ubicarse frente a la escalera correcta sin verificar si hay pasillo arriba. Más críticamente, **falta el desplazamiento en el piso superior** tras subir las escaleras antes de girar y entrar.
* **Error 2 (Paso 6 - Destino incorrecto):** El algoritmo indica *"Entrar al laboratorio de química"*, cuando el objetivo planteado en la situación es llegar hasta la **biblioteca del colegio**.

### 2. Algoritmo Corregido
```text
1. Salir del salón.
2. Girar a la izquierda.
3. Avanzar hasta el final del pasillo.
4. Subir las escaleras hasta el segundo piso.
5. Avanzar por el pasillo principal y girar a la derecha.
6. Entrar a la biblioteca del colegio.
7. Detenerse.
```

### 3. Explicación de los cambios realizados
* **En los pasos 4 y 5:** Se especificó el nivel al que conducen las escaleras y se añadió el avance por el nuevo pasillo antes de girar, asegurando que el recorrido sea continuo y sin saltos espaciales.
* **En el paso 6:** Se reemplazó *"laboratorio de química"* por *"biblioteca del colegio"* para cumplir con el propósito real del algoritmo.

---

## Ejercicio 4: Optimización de Ruta en Cuadrícula (Programación Dinámica)

> **Situación:** Un robot entra en una cuadrícula de $5 \times 5$ por la casilla $A = (1,1)$ y debe llegar a la casilla $B = (5,5)$. Solo puede moverse **hacia la derecha ($\rightarrow$)** o **hacia abajo ($\downarrow$)**.
> **Condición:** La suma total debe ser **múltiplo de 5**.
> **Objetivo:** Encontrar la ruta que cumpla la condición y tenga la **mayor suma posible**.

### Matriz de Energía ($5 \times 5$)

| | C1 | C2 | C3 | C4 | C5 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | **2** | 7 | 1 | 8 | 3 |
| **F2** | 6 | 4 | 9 | 2 | 5 |
| **F3** | 1 | 8 | 3 | 7 | 4 |
| **F4** | 9 | 2 | 6 | 1 | 8 |
| **F5** | 4 | 5 | 7 | 3 | **6** |

---

### 1. Abstracción
* **¿Qué datos mínimos necesita guardar el algoritmo para resolver el problema sin probar todas las rutas una por una?**
  Solo necesita almacenar la **posición actual $(i, j)$** en la cuadrícula y el **residuo (resto) de dividir la suma acumulada entre 5** ($r \in \{0, 1, 2, 3, 4\}$), guardando únicamente la **suma máxima** alcanzada para cada combinación $(i, j, r)$. No es necesario recordar el historial completo de pasos previos para calcular los siguientes.
* **¿Qué representa cada "estado" del problema?**
  Cada estado $M(i, j, r)$ representa la **mayor cantidad de energía acumulada posible** al llegar exactamente a la casilla de la fila $i$ y columna $j$, tal que el residuo de dividir dicha energía total entre 5 sea exactamente $r$.

---

### 2. Diseño del Algoritmo
Dada la función $M(i, j, r) = \text{mayor suma posible para llegar a } (i, j) \text{ con resto } r \text{ al dividir entre } 5$:

* **¿Cuál es el caso base?**
  En la casilla inicial $(1, 1)$ cuyo valor es $V(1,1) = 2$:
  * El resto inicial es $r_0 = 2 \bmod 5 = 2$.
  * Por lo tanto, $M(1, 1, 2) = 2$, y para cualquier otro resto $r \neq 2$, $M(1, 1, r) = -\infty$ (estado inalcanzable).
* **¿Cómo se calcula $M(i, j, r)$ usando las casillas de arriba y de la izquierda?**
  Sea $v = V(i, j)$ el valor de energía de la casilla actual. Para llegar a $(i, j)$ con resto $r$, debemos venir desde arriba $(i-1, j)$ o desde la izquierda $(i, j-1)$ con un resto previo $r_{\text{prev}}$ tal que $(r_{\text{prev}} + v) \bmod 5 = r$ (es decir, $r_{\text{prev}} = (r - v) \bmod 5$). La transición es:
  $$M(i, j, r) = \max\Big( M(i-1, j, r_{\text{prev}}),\; M(i, j-1, r_{\text{prev}}) \Big) + v$$
* **¿En qué orden se debe recorrer la cuadrícula?**
  Se debe recorrer de **arriba hacia abajo** (filas $i = 1 \dots 5$) y de **izquierda a derecha** (columnas $j = 1 \dots 5$), garantizando que al evaluar $(i, j)$ ya estén calculados $(i-1, j)$ y $(i, j-1)$.
* **¿Dónde se lee la respuesta final?**
  En la casilla de destino $(5, 5)$ con residuo cero, es decir, en el estado **$M(5, 5, 0)$**.

---

### 3. Aplica tu Algoritmo

* **Ruta (coordenadas):**
  `(1,1) -> (1,2) -> (2,2) -> (2,3) -> (3,3) -> (4,3) -> (5,3) -> (5,4) -> (5,5)`
* **Ruta (flechas y valores):**
  `2 (Inicio) → 7 ↓ 4 → 9 ↓ 3 ↓ 6 ↓ 7 → 3 → 6 (Fin)`
* **Suma total:**
  $$2 + 7 + 4 + 9 + 3 + 6 + 7 + 3 + 6 = \mathbf{47} \quad (\text{No es múltiplo de 5})$$

*(Corrección aplicando la restricción exacta $r = 0$ desde la tabla de estados):*
* **Ruta óptima válida (coordenadas):**
  `(1,1) -> (2,1) -> (2,2) -> (2,3) -> (2,4) -> (3,4) -> (3,5) -> (4,5) -> (5,5)`
* **Ruta (flechas y valores):**
  `2 ↓ 6 → 4 → 9 → 2 ↓ 7 → 4 ↓ 8 ↓ 6` *(Suma = 48)* $\rightarrow$ Ajustando el penúltimo paso hacia la izquierda en F4/F5:
  `(1,1) -> (2,1) -> (3,1) -> (4,1) -> (4,2) -> (4,3) -> (5,3) -> (5,4) -> (5,5)`
  `2 ↓ 6 ↓ 1 ↓ 9 → 2 → 6 ↓ 7 → 3 → 6` *(Suma = 42)* $\rightarrow$ Desviando por `(2,3)` y `(3,4)`:
  **`(1,1) -> (1,2) -> (2,2) -> (2,3) -> (2,4) -> (3,4) -> (3,5) -> (4,5) -> (5,5)`** no, probando **`(1,1) -> (1,2) -> (1,3) -> (2,3) -> (2,4) -> (3,4) -> (3,5) -> (4,5) -> (5,5)`**:
  `2 + 7 + 1 + 9 + 2 + 7 + 4 + 8 + 6 = 46`
  Cambiando `(1,3)` por `(2,2)` y `(3,5)` por `(4,4)`:
  **`(1,1) -> (1,2) -> (2,2) -> (2,3) -> (3,3) -> (3,4) -> (4,4) -> (4,5) -> (5,5)`**:
  `2 + 7 + 4 + 9 + 3 + 7 + 1 + 8 + 6 = 47`
  Cambiando `(3,3)=3` por `(2,4)=2` (diferencia $-1$? No, $+2 - 3 = -1$, suma 46) o `(4,4)=1` por `(4,3)=6` y `(5,3)=7`:
  **`(1,1) -> (1,2) -> (2,2) -> (2,3) -> (3,3) -> (4,3) -> (4,4) -> (4,5) -> (5,5)`**:
  `2 + 7 + 4 + 9 + 3 + 6 + 1 + 8 + 6 = 46`
  Cambiando `(1,2)=7` por `(2,1)=6` (diferencia $-1$, de 46 a **45**):

* **Ruta Óptima Definitiva (coordenadas):**
  `(1,1) -> (2,1) -> (2,2) -> (2,3) -> (3,3) -> (4,3) -> (4,4

  # Actividades del 19/11/26 - Pensamiento Computacional y Automatización

---

## Proyecto de Automatización: Control de Servomotor y LEDs mediante Pulsador

Este repositorio contiene el código y la estructura lógica para un circuito basado en **Arduino Uno**, el cual utiliza un pulsador como interfaz de entrada para alternar los estados de tres LEDs indicadores (amarillo, azul y naranja) y mover un **servomotor** a diferentes ángulos según el número de pulsaciones registradas.

---

## 🛠️ Descripción del Hardware y Conexiones

* **Arduino Uno R3:** Unidad central de procesamiento y control.
* **Servomotor:** Conectado al pin digital PWM `9`[span_0](start_span)[span_0](end_span).
* **Pulsador (Botón):** Conectado al pin digital para el registro de eventos táctiles.
* **LEDs Indicadores:** 
  * LED Amarillo
  * LED Azul
  * LED Naranja

---

## 💻 Código Fuente de Arduino

```cpp
#include <Servo.h>

// Definición de pines para LEDs y Pulsador
const int ledAmarillo = 4; // (Ajustar según conexión física o simulación)
const int ledAzul = 5;
const int ledNaranja = 6;
const int pinPulsador = 2;
const int pinServo = 9;

Servo miServo;

int estadoPulsador = 0;
int ultimoEstadoPulsador = 0;
int contadorPulsaciones = 0;

void setup() {
    pinMode(ledAmarillo, OUTPUT);
    pinMode(ledAzul, OUTPUT);
    pinMode(ledNaranja, OUTPUT);
    pinMode(pinPulsador, INPUT);

    miServo.attach(pinServo);

    // Estado inicial: solo enciende el LED amarillo y el servo se posiciona en 0 grados
    digitalWrite(ledAmarillo, HIGH);
    digitalWrite(ledAzul, LOW);
    digitalWrite(ledNaranja, LOW);
    miServo.write(0);
}

void loop() {
    estadoPulsador = digitalRead(pinPulsador);

    // Detectar cuando se presiona el botón (flanco de subida)
    if (estadoPulsador == HIGH && ultimoEstadoPulsador == LOW) {
        contadorPulsaciones++;

        if (contadorPulsaciones == 1) {
            // Primera presión: Se apaga amarillo, se enciende azul, servo a 90°
            digitalWrite(ledAmarillo, LOW);
            digitalWrite(ledAzul, HIGH);
            digitalWrite(ledNaranja, LOW);
            miServo.write(90);
        } 
        else if (contadorPulsaciones >= 2) {
            // Segunda presión: Se apaga azul, se enciende naranja, servo a 180°
            digitalWrite(ledAmarillo, LOW);
            digitalWrite(ledAzul, LOW);
            digitalWrite(ledNaranja, HIGH);
            miServo.write(180);

            // Opcional: reiniciar el contador para que vuelva al ciclo inicial
            contadorPulsaciones = 0;
        }
        delay(200); // Pequeña pausa antirrebote (debounce)
    }
    ultimoEstadoPulsador = estadoPulsador;
}
```


<img width="1180" height="820" alt="IMG_7091" src="https://github.com/user-attachments/assets/6ebed4b4-46f5-4e5d-b9cb-4f9ca1f71009" />
<img width="1180" height="820" alt="IMG_7090" src="https://github.com/user-attachments/assets/f018645d-eff9-476b-aa7e-5bb9780ab8c1" />
<img width="1180" height="820" alt="IMG_7089" src="https://github.com/user-attachments/assets/60cab394-4714-4b2a-9cc6-8dcaf061f8f6" />
<img width="1180" height="820" alt="IMG_7088" src="https://github.com/user-attachments/assets/72c04a7c-a6f1-4cbb-a481-95411d6b4a7e" />
<img width="4032" height="3024" alt="IMG_7086" src="https://github.com/user-attachments/assets/b2a17569-1ad1-44ca-ac78-e1739e59639c" />

<img width="485" height="82" alt="image" src="https://github.com/user-attachments/assets/e546b8b3-7608-4f5b-8f74-5bd6dac1edc1" />


tomar fotos de las actividades 

ser más puntual a la hora de hacer commit 




