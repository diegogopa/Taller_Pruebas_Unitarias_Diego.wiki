# Reflexión y Gestión de Defectos

## 1. Defectos encontrados

Durante el desarrollo mediante TDD se identificaron varios defectos reales en la implementación inicial.

Estos defectos aparecieron como fallos de las pruebas antes de realizar la implementación correspondiente.

---

## 2. Defecto: edad inválida

### Caso

Se intentó registrar una persona con:

```text
age = 121
```

### Resultado esperado

```text
INVALID_AGE
```

### Resultado obtenido inicialmente

```text
VALID
```

### Causa

La implementación inicial no tenía una validación para impedir edades superiores a 120 años.

### Corrección

Se agregó la regla:

```text
age < 0 || age > 120
```

Después de la corrección, la prueba pasó correctamente.

### Estado

**Corregido**

---

## 3. Defecto: persona menor de edad

### Caso

Se intentó registrar una persona de:

```text
age = 17
```

### Resultado esperado

```text
UNDERAGE
```

### Resultado obtenido inicialmente

```text
VALID
```

### Causa

La implementación inicial no diferenciaba correctamente a los menores de edad.

### Corrección

Se agregó la validación:

```text
age < 18
```

### Estado

**Corregido**

---

## 4. Defecto: ID duplicado

### Caso

Se registró dos veces una persona con el mismo ID.

### Resultado esperado

```text
Primer intento → VALID
Segundo intento → DUPLICATED
```

### Resultado obtenido inicialmente

```text
Primer intento → VALID
Segundo intento → VALID
```

### Causa

La implementación inicial no almacenaba los IDs que ya habían sido registrados.

### Corrección

Se agregó un conjunto:

```java
private final Set<Integer> registrados = new HashSet<>();
```

Antes de registrar una persona se verifica:

```java
registrados.contains(p.getId())
```

Después del registro válido se almacena el ID.

### Estado

**Corregido**

---

## 5. Importancia de TDD en la detección de defectos

Estos defectos demuestran la utilidad del enfoque TDD.

En lugar de implementar todas las reglas y probarlas al final, cada nueva regla fue acompañada por una prueba.

El patrón fue:

```text
Crear prueba
      ↓
La prueba falla
      ↓
Implementar solución mínima
      ↓
La prueba pasa
      ↓
Refactorizar
```

Esto permitió detectar rápidamente cuando el comportamiento real no coincidía con el comportamiento esperado.

---

## 6. Reflexión sobre las pruebas

Uno de los principales aprendizajes fue que una prueba no debe limitarse a comprobar que el código actual funciona.

También debe intentar demostrar que el código **no funciona incorrectamente** ante entradas diferentes.

Por esta razón se utilizaron varias técnicas:

* Clases de equivalencia.
* Valores límite.
* JUnit 5.
* jqwik.
* JaCoCo.
* PIT.
* TDD.
* BDD.

Cada técnica aporta una perspectiva diferente.

---

## 7. Escenarios descubiertos

Los valores límite fueron especialmente útiles.

Por ejemplo, no es suficiente comprobar que:

```text
17 → UNDERAGE
```

También es necesario comprobar:

```text
18 → VALID
```

De igual manera, no es suficiente probar:

```text
120 → VALID
```

También debe verificarse:

```text
121 → INVALID_AGE
```

Esto permite detectar errores en los operadores utilizados en las condiciones.

---

## 8. Mejora de la testabilidad

El servicio `Registry` puede mantenerse fácilmente testeable porque:

* Tiene una responsabilidad clara.
* Recibe directamente un objeto `Person`.
* Devuelve un resultado explícito mediante `RegisterResult`.
* No depende de entrada/salida por consola.
* No depende de bases de datos.
* No utiliza servicios externos.
* Su estado está contenido en la instancia.

Esto permite crear pruebas rápidas y aisladas.

---

## 9. Posibles mejoras futuras

Aunque el proyecto cumple las reglas establecidas, podría mejorarse en diferentes aspectos.

### Validaciones separadas

Las diferentes reglas podrían extraerse a componentes independientes si el dominio creciera.

### Mayor parametrización

Se podrían utilizar pruebas parametrizadas de JUnit para reducir repetición en algunos casos.

### Más propiedades

jqwik podría utilizarse para comprobar propiedades adicionales relacionadas con IDs, nombres y estados.

### Integración continua

El proyecto podría configurarse en GitHub Actions para ejecutar automáticamente:

```text
mvn clean test
```

cada vez que se realice un cambio.

---

## 10. Conclusión

El proyecto permitió comprobar que una estrategia de pruebas completa requiere más que ejecutar casos individuales.

El proceso TDD ayudó a detectar y corregir defectos durante el desarrollo.

JUnit permitió comprobar casos concretos, jqwik permitió probar propiedades generales, JaCoCo permitió medir la cobertura y PIT permitió comprobar la capacidad real de las pruebas para detectar cambios incorrectos.

El resultado final fue un sistema con:

* 21 pruebas exitosas.
* 8 propiedades jqwik.
* 95% de cobertura aproximada con JaCoCo.
* 92% de mutation score con PIT.
* 0 mutaciones sobrevivientes.

En conclusión, las diferentes técnicas utilizadas permitieron aumentar la confianza en la calidad y comportamiento del servicio `Registry`.
