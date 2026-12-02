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





