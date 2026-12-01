# TPS62162 Buck Converter

5-12 V to 3.3 V / 1 A DC-DC buck converter board based on the TI TPS62162,
with P-MOSFET reverse polarity protection. Designed in KiCad 7.

## Esquemático
![Schematic](docs/esquematico.svg)

## Estructura
- `hardware/`: KiCad 7 projects
- `docs/`: design justification
  - `proteccion_entrada.md`: Protección contra polaridad inversa (Q1, D1, R1)
  - `seleccion_componentes.md`: Convertidor Buck y dimensionamiento de sus componentes  (borrador)

## Estado
Solo es un esquema. No está terminado, no está validado. Los valores provienen de datasheets o se indican como suposiciones (en docs/).


