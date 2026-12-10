README.md
# FRM Reservas — Hotel Brisas del Este

**Nombre:** (Victor M. Mejia)  
**Matrícula:** (VM2025-1491)

## Descripción
Aplicación Windows Forms en C# (Visual Studio Community 2026, .NET 10) de un solo formulario (FRM Reservas) que calcula el costo de cada reserva del Hotel Brisas del Este (habitaciones 101–120). Usa validación tipo *ErrorProvider* (ícono rojo junto a cada campo inválido) y cuadros *MessageBox* (Error, Warning, Question, Information).

## fue un tema un poco inquietante al principio pero luego me adapte muy bien aunque si me pasaron errore y luego se logro el objetivo

## Datos de entrada
- Cliente
- Número de habitación (101–120)
- Tipo: Sencilla RD$2,000 · Doble RD$3,200 · Suite RD$5,500 por noche
- Noches (entero ≥ 1)

## Procesos
- Importe = tarifa × noches (10% de descuento desde 5 noches)
- ITBIS = 18% del importe
- Total = importe + ITBIS
- Contador de reservas y acumulador de ingresos
- **Registrar:** valida, muestra importe/ITBIS/total, actualiza contador y acumulador, y se desactiva
- **Nueva reserva:** limpia campos y activa Registrar sin borrar acumulados
- **Salir:** pregunta (Sí/No) para confirmar y salir

## Mensajes
1. Error: hay campos inválidos
2. Warning: estadía de más de 15 noches, requiere confirmación de gerencia
3. Question (Sí/No): confirmar la reserva y salir
4. Information: reserva registrada, con habitación y total

## Salida
Importe, ITBIS, Total, cantidad de reservas e ingresos acumulados.

## Caso de prueba
| Habitación | Tipo | Noches | Total |
|---|---|---|---|
| 101 | Sencilla | 2 | RD$4,720.00 |
| 105 | Doble | 5 | RD$16,992.00 |

Acumulado: **2 reservas, ingresos RD$21,712.00**

##Muchas gracias por su tiempo##
