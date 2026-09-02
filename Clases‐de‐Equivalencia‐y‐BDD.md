# Clases de Equivalencia y BDD

## 1. Clases de equivalencia

Las clases de equivalencia permiten dividir los posibles valores de entrada en grupos que deberían producir un comportamiento equivalente.

Para este proyecto se identificaron las siguientes clases.

---

## 2. Matriz de clases de equivalencia

| Clase | Condición                       |             Representante | Resultado   |
| ----- | -------------------------------- | -------------------------: | ----------- |
| CE1   | Persona nula                     |                     `null` | INVALID     |
| CE2   | ID inválido                      |                        `0` | INVALID     |
| CE3   | ID negativo                      |                       `-1` | INVALID     |
| CE4   | Persona fallecida                |            `alive = false` | DEAD        |
| CE5   | Edad negativa                    |                       `-1` | INVALID_AGE |
| CE6   | Menor de edad                    |                       `17` | UNDERAGE    |
| CE7   | Adulto válido                    |                       `18` | VALID       |
| CE8   | Adulto válido dentro del límite  |                      `120` | VALID       |
| CE9   | Edad superior al límite          |                      `121` | INVALID_AGE |
| CE10  | ID duplicado                     | ID previamente registrado | DUPLICATED  |

---

## 3. Valores límite

El análisis de valores límite se realizó principalmente sobre la edad.

El dominio válido establecido es:

```text
0 <= edad <= 120
```

Sin embargo, para el registro como votante se requiere:

```text
edad >= 18
```

Por lo tanto, los principales límites son:

| Valor | Significado                   | Resultado   |
| ----: | ------------------------------ | ----------- |
|    -1 | Debajo del rango válido         | INVALID_AGE |
|     0 | Límite inferior de edad         | UNDERAGE    |
|    17 | Última edad de menor            | UNDERAGE    |
|    18 | Primera edad de adulto          | VALID       |
|   120 | Límite superior válido          | VALID       |
|   121 | Primera edad fuera del rango    | INVALID_AGE |

---

## 4. Reglas de negocio

Las reglas principales son:

### R1 – Persona nula

```text
Person == null
```

Resultado:

```text
INVALID
```

### R2 – ID inválido

```text
ID <= 0
```

Resultado:

```text
INVALID
```

### R3 – Persona fallecida

```text
alive == false
```

Resultado:

```text
DEAD
```

### R4 – Edad inválida

```text
age < 0 || age > 120
```

Resultado:

```text
INVALID_AGE
```

### R5 – Menor de edad

```text
0 <= age < 18
```

Resultado:

```text
UNDERAGE
```

### R6 – ID duplicado

Si el ID ya fue registrado:

```text
DUPLICATED
```

### R7 – Registro válido

Una persona puede ser registrada cuando:

```text
ID > 0
AND
alive == true
AND
18 <= age <= 120
AND
ID no registrado
```

Resultado:

```text
VALID
```

---

## 5. Escenarios BDD

Los escenarios se expresan mediante el formato:

**Given → When → Then**

---

### Escenario 1: Registrar una persona válida

**Given** una persona viva, con ID válido y edad de 18 años o más.

**When** se intenta registrar la persona.

**Then** el sistema debe devolver `VALID`.

---

### Escenario 2: Registrar una persona fallecida

**Given** una persona con un ID válido pero cuyo estado es `alive = false`.

**When** se intenta registrar.

**Then** el sistema debe devolver `DEAD`.

---

### Escenario 3: Registrar una persona menor de edad

**Given** una persona viva con una edad entre 0 y 17 años.

**When** se intenta registrar.

**Then** el sistema debe devolver `UNDERAGE`.

---

### Escenario 4: Registrar una persona con edad inválida

**Given** una persona cuya edad es menor que 0 o mayor que 120.

**When** se intenta registrar.

**Then** el sistema debe devolver `INVALID_AGE`.

---

### Escenario 5: Registrar una persona dos veces

**Given** una persona válida que ya fue registrada.

**When** se intenta registrar nuevamente utilizando el mismo ID.

**Then** el sistema debe devolver `DUPLICATED`.

---

### Escenario 6: Registrar una persona con ID inválido

**Given** una persona cuyo ID es menor o igual a cero.

**When** se intenta registrar.

**Then** el sistema debe devolver `INVALID`.

---

## 6. Importancia del análisis

Las clases de equivalencia permitieron reducir el número de casos necesarios sin perder cobertura de las reglas principales.

Los valores límite fueron especialmente importantes porque los errores suelen aparecer precisamente en las fronteras entre las clases.

El uso combinado de equivalencia, valores límite y BDD permitió diseñar las pruebas desde el comportamiento esperado del sistema.
