# ADSO-Requisitos-Software
Repositorio de actividades, talleres y evidencias de la competencia Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.

## Contenido
- [Taller 1](taller1/README.md): Fundamentos de programación y algoritmia
- [Taller 2](taller2/README.md): Ejercicios básicos e intermedios con diagramas
- [Taller 3](taller3/README.md): Arreglos (vectores y matrices)
- [Taller 4](taller4/README.md): Tipos de datos
- [Taller 5](taller5/README.md): Pruebas de escritorio
- [Taller 6](taller6/00_Taller6.md): Tablas de verdad y operadores lógicos

Las versiones en Word y PDF de cada taller están en la carpeta [exportaciones](exportaciones/).

https://github.com/diehercasvan/Programming_logic/blob/main/Algorithms/PARCIALES%20%E2%80%94%20120%20MIN.md



Paso	i	noches	tarifa	costo	¿(n>=5)Y(t>200k)?	¿(n>=3)O(t>150k)?	desc	costo_final	ingreso_total	con_desc	Pantalla
1	-	-	-	-	-	-	-	-	0	0	Vacía
2	1	6	250000	1500000	V Y V = V	No se evalúa	225000	1275000	1275000	1	Ana Costo:1500000 Desc:225000 Final:1275000
3	2	2	180000	360000	F Y F = F	F O V = V	36000	324000	1599000	2	Luis Costo:360000 Desc:36000 Final:324000
4	3	4	160000	640000	F Y F = F	V O V = V	64000	576000	2175000	3	Pedro Costo:640000 Desc:64000 Final:576000
5	4	1	100000	100000	F Y F = F	F O F = F	0	100000	2275000	3	María Costo:100000 Desc:0 Final:100000
6	-	-	-	-	-	-	-	-	2275000	3	Ingreso total: 2275000; Con descuento: 3
7	-	-	-	-	-	-	-	-	2275000	3	cumplio_meta = V Y NO(V) = V Y F = F
8	-	-	-	-	-	-	-	-	2275000	3	El hotel NO cumplió la meta.



Tabla A: Descuento 15% (Y)
noches ≥ 5 tarifa > 200000 Resultado (Y)
F F F
F V F
V F F
V V V
Tabla B: Descuento 10% (O)
noches ≥ 3 tarifa > 150000 Resultado (O)
F F F
F V V
V F V
V V V
Tabla C: Meta cumplida
ingreso ≥ 1000000 con_desc > 2 NO (con_desc > 2) Resultado (Y)
F F V F
F V F F
V F V V
V V F F
