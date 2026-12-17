NFC Business Card
Advent - Day 3
## Description
This is a credit-card-style NFC business card made as a custom PCB in KiCad.
It uses an NXP NT3H2111 NFC tag chip connected to a printed spiral antenna
(25x48 mm) that runs around the edge of the board, so a phone can read it
(for example to open a link to my portfolio) just by tapping it. The chip is
powered by the phone's NFC field, so the card needs no battery. I added a
220 nF capacitor on the chip's output to smooth the harvested power, and a
LED with a 47 Ω resistor that lights up when a phone powers the card, which
gives clear visual feedback that it is working. I placed the antenna along
the outer edge to get the largest loop area possible, which improves the
read range, and I kept the components in the center so the layout stays
compact. I also added my name on the silkscreen to personalize the card.

## Bill of Materials (BOM)
Total cost to order from JLCPCB: **$44.53 USD** 
(2 assembled boards,
Standard PCBA, 3-4 days assembly, shipping not included).

| Ref | Component   | Value / Part    | JLCPCB part |
|-----|-------------|-----------------|-------------|
| U1  | NFC tag IC  | NT3H2111W0FHKH  | C710403     |
| AE1 | NFC antenna | 25x48 mm PCB coil | (on PCB)  |
| C1  | Capacitor   | 220 nF, 0603    | C21120      |
| R1  | Resistor    | 47 Ω, 0603      | C23182      |
| D1  | LED         | 0805            | C2296       |

Cost breakdown: PCB $2.00 + PCBA $42.53 (setup $25.75, stencil $8.27,
components $1.58, feeders loading $6.20, SMT assembly $0.23, packaging $0.50).


# Tarjeta de presentación NFC

## Descripción
Esta es una tarjeta de presentación NFC con forma de tarjeta de crédito,
diseñada como un PCB personalizado en KiCad. Usa el chip NFC NXP NT3H2111
conectado a una antena impresa en espiral (25x48 mm) que recorre el borde de
la placa, de modo que un celular puede leerla (por ejemplo, para abrir un
enlace a mi portafolio) con solo acercarlo. El chip se alimenta del campo NFC
del celular, así que la tarjeta no necesita batería. Añadí un capacitor de
220 nF en la salida del chip para estabilizar la energía recibida, y un LED
con una resistencia de 47 Ω que se enciende cuando un celular alimenta la
tarjeta, lo que da una señal visual clara de que funciona. Coloqué la antena
en el borde exterior para obtener el área de bucle más grande posible, lo que
mejora el alcance de lectura, y dejé los componentes en el centro para que el
diseño sea compacto. También agregué mi nombre en el silkscreen para
personalizar la tarjeta.

## Lista de materiales (BOM)
Costo total de pedirla en JLCPCB: **$44.53 USD** (2 placas ensambladas,
PCBA Standard, ensamblaje en 3-4 días, envío no incluido).

| Ref | Componente        | Valor / Parte      | Código JLCPCB |
|-----|-------------------|--------------------|---------------|
| U1  | Chip NFC          | NT3H2111W0FHKH     | C710403       |
| AE1 | Antena NFC        | Bobina PCB 25x48 mm| (en el PCB)   |
| C1  | Capacitor         | 220 nF, 0603       | C21120        |
| R1  | Resistencia       | 47 Ω, 0603         | C23182        |
| D1  | LED               | 0805               | C2296         |

Desglose del costo: PCB $2.00 + PCBA $42.53 (configuración $25.75,
stencil $8.27, componentes $1.58, carga de feeders $6.20, ensamblaje SMT
$0.23, empaque $0.50).


### Esquemático
![Esquemático]<img width="564" height="395" alt="Esquema" src="https://github.com/user-attachments/assets/f34b55a7-c120-41b4-9b79-c1ea859430e3" />


### PCB
![PCB]<img width="613" height="398" alt="3D" src="https://github.com/user-attachments/assets/bc60279f-0f5d-4d02-abe6-204811d207d7" />


### Vista 3D
![Vista 3D]<img width="576" height="357" alt="PSB" src="https://github.com/user-attachments/assets/c0b20533-cd65-4b5b-9cd3-2d1a14e2d81d" />
