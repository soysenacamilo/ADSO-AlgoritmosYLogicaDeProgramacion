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

Variables
    Caracter nombres[4]
    Entero noches[4], i, con_descuento
    Real tarifas[4], costo, descuento, costo_final, ingreso_total
    Logico cumplio_meta

Inicio
    ingreso_total = 0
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

        costo_final = costo - descuento
        ingreso_total = ingreso_total + costo_final

        Si descuento > 0 Entonces
            con_descuento = con_descuento + 1
        FinSi
    FinPara

    cumplio_meta = ingreso_total >= 1000000 Y NO(con_descuento > 2)

    Escribir ingreso_total
    Escribir con_descuento
    Escribir cumplio_meta

Fin
