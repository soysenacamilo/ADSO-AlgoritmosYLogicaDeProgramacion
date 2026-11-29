<p align="center"><img src="media/image1.png" width="140" alt="Logo SENA"></p>

# Taller 1: Fundamentos de Programación, Algoritmia y Primeros Algoritmos

**Análisis y Desarrollo de Software (ADSO)**  
**Aprendiz:** Juan Camilo Jimenez Albor  
**Centro de Formación:** Servicio Nacional de Aprendizaje (SENA)  
**Instructor:** Diego Hernando Casallas Vanegas  
**Ficha:** 3601847  
**Fecha:** 30/10/2026

---

# PARTE 1. TEORÍA

## 1.1 ¿Qué es la programación?

La programación es el proceso de crear instrucciones que le indican a un computador qué debe hacer para resolver un problema o realizar una tarea. Para programar, primero debemos entender el problema, organizar los pasos para solucionarlo y después escribir las instrucciones utilizando un lenguaje de programación.

### Diferencia entre Programación y Lógica de Programación según Omar Trejos

Según Omar Iván Trejos, la diferencia fundamental es que la lógica de programación consiste en pensar, analizar y organizar los pasos necesarios para solucionar un problema, mientras que la programación consiste en utilizar un lenguaje de programación para convertir esa solución en instrucciones que pueda ejecutar un computador.

### Cuadro comparativo

| Concepto | Definición | ¿Qué involucra? | ¿Requiere un lenguaje específico? |
| --- | --- | --- | --- |
| **Programación** | Proceso de crear instrucciones para que un computador realice tareas. | Escribir código, utilizar instrucciones y solucionar problemas mediante programas. | Sí, utiliza un lenguaje de programación como Python, Java o C++. |
| **Lógica de Programación** | Forma de analizar y organizar los pasos para solucionar un problema. | Razonamiento, algoritmos, secuencias, decisiones y ciclos. | No, se puede desarrollar sin utilizar un lenguaje específico. |

### Reflexión

El autor afirma que la Lógica de Programación no exige ningún conocimiento previo de computadores porque se basa principalmente en la capacidad para pensar, razonar, analizar problemas y organizar pasos para encontrar soluciones. O sea, podemos desarrollar la lógica sin necesidad de saber programar o utilizar un computador.

Sí, estoy de acuerdo, porque utilizamos la lógica en nuestra vida cotidiana, como cuando seguimos instrucciones para preparar una comida, organizamos nuestro horario o buscamos la manera de resolver un problema y hallarle una solución.

## 1.2 ¿Qué es la algoritmia?

Un algoritmo es un conjunto de pasos o instrucciones que se realizan para resolver un problema o alcanzar un objetivo. Estos pasos deben ser claros y seguir una secuencia para obtener el resultado esperado.

### Según el autor, un algoritmo es:

- **Secuencial:** los pasos se deben realizar uno después del otro, siguiendo una secuencia.
- **Ordenado:** las instrucciones deben tener una organización lógica y estar ubicadas en el orden correcto para lograr el objetivo.

### Características de un algoritmo

| Característica | ¿Qué significa? | Ejemplo (de la vida real) |
| --- | --- | --- |
| **Preciso** | Las instrucciones deben ser claras y no generar confusiones. | Agarrar plato, dejar plato en la mesa, servir comida en el plato. |
| **Definido** | Si se realizan los mismos pasos con los mismos datos, se obtiene el mismo resultado. | Si sigues la misma receta con los mismos ingredientes, obtienes el mismo plato. |
| **Finito** | Debe tener un inicio y terminar después de una cantidad determinada de pasos. | Preparar un sándwich y terminar cuando esté listo para comer. |
| **Entrada** | Son los datos o elementos que se necesitan para comenzar el proceso. | Pan, jamón, queso, lechuga, tomate. |
| **Salida** | Es el resultado que se obtiene después de realizar todos los pasos. | Un sándwich perfecto. |

### Metodología para solucionar un problema computable

1. **Objetivo:** definir claramente qué problema queremos solucionar y qué resultado esperamos conseguir.
2. **Algoritmo:** organizar los pasos y las instrucciones necesarias para alcanzar el objetivo.
3. **Prueba de escritorio:** simular manualmente cada paso del algoritmo para comprobar que funciona correctamente.
4. **Transcripción o codificación:** escribir el algoritmo utilizando un lenguaje de programación para que el computador pueda ejecutarlo.
5. **Verificación de resultados:** comprobar que el programa funciona y que el resultado obtenido corresponde al objetivo planteado.

### Explicación breve de cada paso

**Objetivo: ¿por qué el autor dice que es "el faro que ilumina el camino"?**  
Porque el objetivo nos indica hacia dónde queremos llegar y qué queremos conseguir. Sin un objetivo claro, no sabríamos qué problema solucionar ni qué resultado esperar.

**Algoritmo: ¿qué relación tiene con el objetivo?**  
El algoritmo es el conjunto de pasos que debemos seguir para cumplir el objetivo. Es decir, el objetivo indica qué queremos lograr y el algoritmo explica cómo hacerlo.

**Prueba de escritorio: ¿para qué sirve y qué pasa si no se hace?**  
Sirve para revisar y simular los pasos del algoritmo antes de convertirlo en código. Si no se realiza, podemos pasar por alto errores y obtener resultados incorrectos.

**Transcripción: ¿qué es y por qué depende del lenguaje?**  
Es convertir el algoritmo en instrucciones escritas en un lenguaje de programación, como Python, Java o C++. Depende del lenguaje porque cada uno tiene sus propias reglas y sintaxis.

**Verificación: ¿qué se compara al final?**  
Se compara el resultado obtenido al ejecutar el programa con el objetivo y el resultado que esperábamos conseguir.

### Diferencia entre algoritmo informal y computacional

**A. Tres ejemplos de algoritmos informales** (actividades que podemos realizar sin necesitar un computador)

- **Preparar un café:** calentar agua, agregar café, mezclar y servir.
- **Empacar un regalo:** conseguir una caja, introducir el regalo, envolverlo y colocarle una cinta.
- **Encender un vehículo:** ingresar al vehículo, introducir la llave o presionar el botón de encendido y arrancar.

**B. Tres ejemplos de algoritmos computacionales** (procedimientos diseñados para que un computador procese información y realice tareas)

- **Calcular un promedio:** ingresar varias notas, sumarlas y dividirlas por la cantidad de notas.
- **Calcular una factura:** ingresar los productos, multiplicar cantidades por precios y sumar el total.
- **Iniciar sesión:** ingresar usuario y contraseña, comprobar los datos y permitir o rechazar el acceso.

### ¿Cuál es la diferencia principal según el autor?

La diferencia principal es que un algoritmo informal está diseñado para realizar actividades de la vida cotidiana sin necesidad de un computador, mientras que un algoritmo computacional está pensado para ser ejecutado por un computador y necesita convertirse en instrucciones de un lenguaje de programación.

---

# PARTE 2. EJERCICIOS: ALGORITMOS DE LA VIDA REAL

Para cada actividad se sigue este proceso:

1. Escribir el objetivo de forma clara y concisa.
2. Desarrollar el algoritmo informal con pasos numerados, secuenciales y ordenados, con la estructura Inicio ... Fin.
3. Realizar la prueba de escritorio (simulación paso a paso) y comprobar si se cumple el objetivo.
4. Identificar las estructuras básicas usadas: secuencia, decisión (Si...) y ciclo (Mientras...).


# Ejercicio 1: Fritar un huevo

## 1. Objetivo

Obtener un huevo frito listo para comer.

## 2. Algoritmo informal

**Inicio**

1. Preguntar si tienes huevos en el refrigerador.
2. Si tienes huevos, sacar uno del refrigerador.
3. Preguntar si tienes una sartén.
4. Si tienes una sartén, colocarla en la estufa.
5. Preguntar si tienes acceso al gas de la estufa.
6. Si tienes gas, encender la estufa a fuego medio.
7. Preguntar si tienes aceite para fritar.
8. Si tienes aceite, poner un poco en la sartén.
9. Esperar mientras el aceite se calienta.
10. Romper el huevo y verter su contenido en la sartén.
11. Esperar hasta que la clara del huevo esté blanca.
12. Apagar la estufa.
13. Servir el huevo en un plato.
14. Disfrutar el huevo frito.

- **Si no tienes huevos:** no puedes preparar el desayuno
- **Si no tienes sartén:** no tienes con qué fritar el huevo
- **Si no tienes gas:** no puedes encender la estufa
- **Si no tienes aceite:** no puedes continuar preparando el huevo

**Fin**

## 3. Prueba de escritorio

- Paso 1: Tomo el huevo. ✔️
- Paso 2: Tomo la sartén y el aceite. ✔️
- Paso 3: Vierto un poco de aceite en la sartén. ✔️
- Paso 4: Enciendo la estufa a fuego medio. ✔️
- Paso 5: Espero que el aceite caliente. ✔️
- Paso 6: El aceite humea, está caliente. Salgo del ciclo. ✔️
- Paso 7: El huevo cae en la sartén. ✔️
- Paso 8: La clara se pone blanca. Salgo del ciclo. ✔️
- Paso 9: Apago la estufa. ✔️
- Paso 10: Sirvo el huevo. ✔️

**Resultado:** Tengo un huevo frito en el plato. El objetivo se cumple.

## 4. Estructuras identificadas

- **Secuencia:** pasos 1 al 5, 7, 9 y 10
- **Ciclo (Mientras):** pasos 6 y 8 (esperar hasta que se cumpla una condición)
- **Decisión (implícita en el ciclo):** "Si el aceite no está caliente, esperar"


---

# Ejercicio 2: Tomar una ducha

## 1. Objetivo

Tener una ducha agradable y óptima.

## 2. Algoritmo informal

**Inicio**

1. Preguntar si tienes una toalla limpia para usar.
2. Si tienes una toalla, dirigirte al baño.
3. Preguntar si encendiste la luz del baño.
4. Si la luz está encendida, quitarte la ropa para entrar a la ducha.
5. Preguntar si ya te quitaste la ropa.
6. Si te quitaste la ropa, abrir la llave del agua.
7. Preguntar si el agua está tibia para ducharte.
8. Si el agua está tibia, entrar a la ducha.
9. Preguntar si tienes shampoo, jabón y productos para bañarte.
10. Si tienes los productos, aplicar shampoo en el cabello y masajear.
11. Usar jabón en todo el cuerpo.
12. Asegurarte de no dejar espuma en el cuerpo.
13. Lavar bien el cabello.
14. Limpiar la cara con un producto adecuado.
15. Asegurarte de estar limpio.
16. Cerrar la llave de la ducha.
17. Secarte con la toalla.
18. Ponerte ropa limpia.
19. Apagar la luz del baño.

- **Si no tienes toalla:** buscar una limpia
- **Si no está encendida la luz:** encenderla antes de entrar al baño
- **Si todavía tienes la ropa puesta:** quitártela antes de entrar a la ducha
- **Si el agua no está tibia:** esperar un poco
- **Si no tienes cosméticos:** no puedes continuar con el procedimiento de lavado indicado

**Fin**

## 3. Prueba de escritorio

- Paso 1: Tomar toalla. ✔️
- Paso 2: Ir al baño. ✔️
- Paso 3: Encender la luz del baño. ✔️
- Paso 4: Desvestirse. ✔️
- Paso 5: Abrir la llave del agua. ✔️
- Paso 6: Esperar que el agua esté caliente o tibia. ✔️
- Paso 7: Meterse a la ducha. ✔️
- Paso 8: Aplicar cosméticos. ✔️
- Paso 9: Estar seguro de que ya estás limpio. ✔️
- Paso 10: Cerrar la llave del agua. ✔️

**Resultado:** Tener un buen baño. El objetivo se cumple.

## 4. Estructuras identificadas

- **Secuencia:** pasos 1 al 5, 7, 9 y 10
- **Ciclo (Mientras):** paso 6 (esperar hasta que se cumpla una condición)
- **Decisión (implícita en el ciclo):** "Si el agua no está caliente, esperar"


---

# Ejercicio 3: Encender una vela

## 1. Objetivo

Poder encender una vela.

## 2. Algoritmo informal

**Inicio**

1. Preguntar si tienes la bolsa que contiene las velas.
2. Si tienes la bolsa, sacar una vela.
3. Preguntar si tienes un mechero o encendedor.
4. Si tienes un mechero, intentar encender la vela.
5. Comprobar si lograste encender la vela.
6. Si la vela está encendida, felicitarte porque ya tienes una vela encendida.
7. Ubicarla o utilizarla en algún lugar seguro.

- **Si no tienes la bolsa de velas:** buscarla
- **Si no tienes un mechero o encendedor:** buscar uno para poder encender la vela
- **Si la vela sigue apagada:** intentar encenderla nuevamente

**Fin**

## 3. Prueba de escritorio

- Paso 1: Seleccionar bolsa de velas. ✔️
- Paso 2: Tomar una vela. ✔️
- Paso 3: Tomar un mechero. ✔️
- Paso 4: Encender el encendedor. ✔️
- Paso 5: Apuntar el fuego del encendedor en la punta de la vela. ✔️
- Paso 6: La vela está encendida, está prendida. Salgo del ciclo. ✔️
- Paso 7: La vela está encendida. ✔️
- Paso 8: Usar la vela para alguna tarea. ✔️

**Resultado:** Tengo una vela encendida. El objetivo se cumple.

## 4. Estructuras identificadas

- **Secuencia:** pasos 1 al 5, 7 y 8
- **Ciclo (Mientras):** paso 6 (esperar hasta que se cumpla una condición)
- **Decisión (implícita en el ciclo):** "Si la vela no prende, intentar encenderla y esperar"


---

# Ejercicio 4: Apagar una vela

## 1. Objetivo

Poder apagar una vela.

## 2. Algoritmo informal

**Inicio**

1. Preguntar si ves alguna vela encendida.
2. Si encuentras una vela encendida, tomarla con cuidado.
3. Colocar la vela en una de tus manos.
4. Preguntar si tienes la vela en tu mano.
5. Si tienes la vela en tu mano, acercarla a una distancia segura de tu boca.
6. Soplar hacia la llama para apagarla.
7. Preguntar si la vela sigue encendida.
8. Si la vela está apagada, comprobar que ya no tenga llama.

- **Si no tienes la vela en tu mano:** tomarla y colocarla en una mano desocupada
- **Si la vela sigue encendida:** intentar soplarla nuevamente
- **Si no encuentras una vela encendida:** buscar una que esté encendida

**Fin**

## 3. Prueba de escritorio

- Paso 1: Tomar una vela encendida. ✔️
- Paso 2: Ubicar la vela cerca de tu boca. ✔️
- Paso 3: Soplar en la punta de la vela. ✔️
- Paso 4: La vela está apagada. Salgo del ciclo. ✔️
- Paso 5: La vela está apagada. ✔️

**Resultado:** Tengo una vela apagada. El objetivo se cumple.

## 4. Estructuras identificadas

- **Secuencia:** pasos 1 al 5
- **Ciclo (Mientras):** paso 5 (esperar hasta que se cumpla una condición)
- **Decisión (implícita en el ciclo):** "Si la vela no se apaga, intentar soplar más fuerte hasta apagarla"


---

# Ejercicio 5: Comprar algo en una tienda

## 1. Objetivo

Comprar algo en una tienda.

## 2. Algoritmo informal

**Inicio**

1. Preguntar si vas a ir a la tienda.
2. Si vas a ir, buscar el objeto que deseas comprar.
3. Preguntar si encontraste el objeto.
4. Si encontraste el objeto, preguntar su precio.
5. Revisar si tienes suficiente dinero para comprarlo.
6. Si tienes suficiente dinero, pagar el objeto.
7. Comprobar si el pago se realizó correctamente.
8. Si el pago fue exitoso, confirmar que compraste el objeto.

- **Si no vas a ir a la tienda:** debes dirigirte a una tienda para comprar
- **Si no encuentras el objeto:** buscarlo en otra tienda
- **Si no tienes suficiente dinero:** no puedes comprar el objeto
- **Si no se puede realizar el pago:** no se completa la compra

**Fin**

## 3. Prueba de escritorio

- Paso 1: Ir a una tienda. ✔️
- Paso 2: Tomar algún objeto. ✔️
- Paso 3: Averiguar el precio. ✔️
- Paso 4: Si el objeto se puede comprar. Salgo del ciclo. ✔️
- Paso 5: Comprar el objeto. ✔️
- Paso 6: Disfrutar. ✔️

**Resultado:** Se compra algo en una tienda. El objetivo se cumple.

## 4. Estructuras identificadas

- **Secuencia:** pasos 1 al 6
- **Ciclo (Mientras):** paso 5 (esperar hasta que se cumpla una condición)
- **Decisión (implícita en el ciclo):** "Si no te alcanza para comprar, intentar buscar algo más barato"
