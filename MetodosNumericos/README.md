# Métodos Numéricos - Unidad 6

## Resolución Numérica de Ecuaciones Diferenciales Ordinarias

Este proyecto implementa en **Java** dos métodos numéricos para la resolución de Ecuaciones Diferenciales Ordinarias (EDOs):

- Método de Euler.
- Método de Runge-Kutta de cuarto orden (RK4).

El proyecto permite comparar los resultados numéricos con las soluciones analíticas exactas y calcular el error absoluto.

---

## 1. Requisitos

Para ejecutar el proyecto se necesita:

- Java JDK 8 o superior.
- Terminal o línea de comandos.
- Git, para clonar el repositorio.

Se recomienda utilizar **JDK 17** o superior.

Para verificar que Java está instalado:

```bash
java -version
```

Para verificar el compilador:

```bash
javac -version
```

---

## 2. Estructura del proyecto

El proyecto está organizado de la siguiente manera:

```text
MetodosNumericos/
│
├── Main.java
├── MetodoEuler.java
├── MetodoRungeKutta.java
└── README.md
```

### Descripción de los archivos

| Archivo | Descripción |
|---|---|
| `Main.java` | Programa principal que ejecuta los métodos numéricos. |
| `MetodoEuler.java` | Implementación modular del Método de Euler. |
| `MetodoRungeKutta.java` | Implementación modular del método Runge-Kutta de cuarto orden. |
| `README.md` | Documentación e instrucciones del proyecto. |

---

## 3. Problema 1: Método de Euler

Se resuelve la siguiente EDO:

\[
y' = x-y
\]

con la condición inicial:

\[
y(0)=1
\]

y:

\[
x_{final}=0.3
\]

La solución analítica utilizada para comparar los resultados es:

\[
y(x)=x-1+2e^{-x}
\]

El método de Euler se ejecuta utilizando diferentes tamaños de paso:

- \(h=0.1\)
- \(h=0.05\)
- \(h=0.01\)

Esto permite analizar cómo influye la reducción del tamaño de paso en la precisión del resultado.

---

## 4. Problema 2: Runge-Kutta de cuarto orden

Se resuelve la siguiente EDO:

\[
y' = x+y
\]

con la condición inicial:

\[
y(0)=1
\]

y:

\[
x_{final}=0.3
\]

La solución analítica utilizada para la comparación es:

\[
y(x)=2e^x-x-1
\]

El algoritmo calcula las cuatro pendientes:

\[
k_1,\quad k_2,\quad k_3,\quad k_4
\]

y posteriormente realiza la actualización de la solución mediante la combinación ponderada de dichas pendientes.

---

## 5. Error absoluto

Para comparar los resultados numéricos con la solución exacta se utiliza el error absoluto:

\[
E_a=|y_{exacta}(x_n)-y_n|
\]

donde:

- \(y_{exacta}(x_n)\) es el valor obtenido mediante la solución analítica.
- \(y_n\) es el valor obtenido mediante el método numérico.

El programa muestra en pantalla el valor numérico, el valor exacto y el error absoluto para cada paso.

---

## 6. Clonar el repositorio

Para obtener el proyecto desde GitHub, abrir una terminal y ejecutar:

```bash
git clone URL_DEL_REPOSITORIO
```

Después entrar al directorio:

```bash
cd NOMBRE_DEL_REPOSITORIO
```

> Sustituir `URL_DEL_REPOSITORIO` por la URL del repositorio de GitHub.

Por ejemplo:

```bash
git clone https://github.com/USUARIO/metodos-numericos.git
```

y posteriormente:

```bash
cd metodos-numericos
```

---

## 7. Compilar el proyecto

Desde la carpeta del proyecto ejecutar:

```bash
javac Main.java MetodoEuler.java MetodoRungeKutta.java
```

Si la compilación es correcta, no se mostrará ningún mensaje de error y se generarán los archivos `.class`.

---

## 8. Ejecutar el proyecto

Para ejecutar el programa principal:

```bash
java Main
```

El programa ejecutará automáticamente:

1. Método de Euler con \(h=0.1\).
2. Método de Euler con \(h=0.05\).
3. Método de Euler con \(h=0.01\).
4. Método Runge-Kutta de cuarto orden con \(h=0.1\).

Los resultados se muestran directamente en la terminal.

---

## 9. Ejemplo de salida

La salida tendrá una estructura similar a:

```text
==========================================
       METODOS NUMERICOS - UNIDAD 6
       RESOLUCION NUMERICA DE EDOs
==========================================

==========================================
          METODO DE EULER
==========================================

METODO DE EULER
h = 0.1

n     x          Euler           Exacta          Error
0     0.0000     1.00000000     1.00000000     0.00000000
1     0.1000     ...
2     0.2000     ...
3     0.3000     ...
```

Posteriormente se muestran los resultados correspondientes a \(h=0.05\), \(h=0.01\) y al método RK4.

---

## 10. Comparación de los métodos

El Método de Euler es un método de primer orden, por lo que su error global disminuye aproximadamente de acuerdo con:

\[
O(h)
\]

El método Runge-Kutta de cuarto orden presenta un orden de convergencia:

\[
O(h^4)
\]

Por lo tanto, al utilizar un tamaño de paso suficientemente pequeño, RK4 generalmente proporciona una aproximación más precisa que Euler.

La actividad contempla realizar esta comparación mediante tablas, errores y gráficas.

---

## 11. Autores

**Alumno:** [Francisco Javier Hernandez Suarez]

**Materia:** Métodos Numéricos

**Unidad:** 6 - Resolución Numérica de EDOs

**Institución:** Instituto Tecnológico Superior de Xalapa

---

## 12. Licencia

Proyecto realizado con fines académicos para la actividad correspondiente a la Unidad 6 de Métodos Numéricos.