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




Algoritmo Reservas_Hotel
    Definir i, con_descuento Como Entero
    Definir costo, descuento, total, ingreso Como Real
    Definir noches, tarifas Como Entero
    Definir cumplio_meta Como Logico

    Dimension noches[4]
    Dimension tarifas[4]

    noches[1] = 6
    noches[2] = 2
    noches[3] = 4
    noches[4] = 1

    tarifas[1] = 250000
    tarifas[2] = 180000
    tarifas[3] = 160000
    tarifas[4] = 100000

    ingreso = 0
    con_descuento = 0

    Para i = 1 Hasta 4 Hacer
        costo = noches[i] * tarifas[i]

        Si noches[i] >= 5 Y tarifas[i] > 200000 Entonces
            descuento = costo * 0.15
        SiNo
            Si noches[i] >= 3 O tarifas[i] > 150000 Entonces
                descuento = costo * 0.10
            SiNo
                descuento = 0
            FinSi
        FinSi

        total = costo - descuento
        ingreso = ingreso + total

        Si descuento > 0 Entonces
            con_descuento = con_descuento + 1
        FinSi
    FinPara

    cumplio_meta = (ingreso >= 1000000) Y NO (con_descuento > 2)

    Escribir "Ingreso total: ", ingreso
    Escribir "Con descuento: ", con_descuento

    Si cumplio_meta Entonces
        Escribir "Cumplio la meta"
    SiNo
        Escribir "No cumplio la meta"
    FinSi
FinAlgoritmo
