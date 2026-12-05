# Protección contra polaridad inversa (Q1, D1, R1)

Justificación de diseño de la protección contra polaridad inversa para una placa buck
de 5-12 V (objetivo de diseño) a 3,3 V, hasta 1 A (capacidad del TPS62162).

Fuentes: TSM2307CX (Taiwan Semiconductor, versión F2511) y
TPS62160/61/62/63 (Texas Instruments, SLVSAM2E, mayo 2017).
Todo lo que no sale de un datasheet está marcado como **supuesto**, **decisión** o **pendiente**.

## 0. Alcance y límites

- Este documento justifica **solo Q1, D1 y R1**. El buck (U1, L1, C1, C2) se justifica en `seleccion_componentes.md`.
- La placa protege contra **polaridad invertida**. **No protege contra sobretensión ni contra picos**.
  Con una entrada de 24 V, Q1 se enciende igual y el TPS62162 (máx. absoluto 20 V en VIN) queda fuera de especificación.
- El rango de 5 a 12 V es un **objetivo de diseño**, no una especificación probada. El chip por sí solo admite 3 a 17 V.
- Una protección de sobretensión (fusible + TVS, o corte por sobretensión) queda como candidata para la versión 2.

## 1. Circuito

```
J1 pin 1 (VIN_RAW) ── Q1 drain (3)
Q1 source (2) ── red VIN_PROT ──┬── U1 VIN y EN
                                └── C1 ── GND
Q1 gate (1) ──┬── D1 ánodo   (D1 cátodo ── VIN_PROT)
              └── R1 (100 kΩ) ── GND
J1 pin 2 ── GND
```

El dibujo de texto es una ayuda. La referencia es el esquemático. Ver `esquematico_power_input.svg`
(exportar desde KiCad 7: Archivo → Trazar → SVG).

- Q1: TSM2307CX, P-MOSFET, SOT-23. Pinout del fabricante: 1 = Gate, 2 = Source, 3 = Drain.
- D1: zener entre gate y source, cátodo del lado del source (VIN_PROT).
- R1: del gate a GND.

## 2. Cómo funciona

**Polaridad correcta.** Al conectar, la corriente pasa primero por el diodo interno del MOSFET
(ánodo en el drain, cátodo en el source) y VIN_PROT sube a Vin menos la caída del diodo.
El gate está a 0 V por R1, así que VGS ≈ -(Vin - caída), el canal se enciende y el diodo deja de conducir.
Desde ahí la corriente pasa por el canal, con RDS(on) bajo.

**Polaridad invertida.** El drain queda negativo respecto a GND. El gate está a GND por R1 y el source
queda cerca de 0 V, con VGS ≈ 0: el canal no se enciende y el diodo interno queda polarizado en inversa.
La placa no recibe tensión negativa.

**Zener.** Limita VGS a la tensión del zener. Si el source supera al gate en más de Vz, el zener conduce
y la corriente la limita R1.

## 3. Datos del TSM2307CX (versión F2511)

| Parámetro | Valor | Nota |
|---|---|---|
| VDS | -30 V | |
| VGS | ±20 V | |
| ID continua (25 °C) | -2,6 A | |
| ID pulsada | -10,4 A | pulso ≤ 100 µs |
| PD (25 °C) | 1,04 W | |
| RθJA | 120 °C/W | con 1 in² de cobre de 2 oz, una capa |
| VGS(th) | -1 / -1,5 / -3 V | mín / típ / máx, a ID = -250 µA |
| RDS(on) | 54 mΩ típ, **95 mΩ máx** | VGS = -10 V, ID = -2,6 A |
| RDS(on) | 78 mΩ típ, **140 mΩ máx** | VGS = -4,5 V, ID = -2,2 A |
| Ciss | 272 pF típ | VDS = -15 V, 1 MHz |
| Qg | 6,5 nC típ | VGS = -10 V |
| VSD (diodo interno) | -0,8 V típ, -1,2 V máx | IS = -2,6 A |

Los datos del TPS62162 usados (VIN 3 a 17 V, máximo absoluto 20 V, UVLO 2,7 V típico) salen de su datasheet.

**Aviso de revisiones.** Una versión anterior del datasheet daba ID = -3 A, IDM = -20 A, PD = 1,25 W,
RθJA = 130 °C/W y una corriente de diodo de -1,7 A. Los valores de arriba (F2511) son los más conservadores
y son los que usamos.

## 4. Rango de entrada: por qué 5 a 12 V

- **Mínimo 5 V.** El RDS(on) está garantizado desde VGS = -4,5 V, y el umbral máximo es -3 V.
  Con 5 V de entrada, VGS ≈ -5 V queda dentro de lo especificado. Con 3 V, VGS coincide con el umbral
  máximo y el MOSFET podría no encender.
- **Máximo 12 V.** Decisión de diseño. Deja margen contra los 17 V recomendados y los 20 V absolutos del chip,
  y contra los ±20 V de VGS. No está probado frente a picos al conectar (ver sección 7).

## 5. Pérdidas en Q1

**Supuesto:** eficiencia del buck de 85 %, conservadora, sin medir.

- Pin = 3,3 W / 0,85 ≈ 3,88 W
- A 5 V: Iin ≈ **0,78 A**. A 12 V: Iin ≈ **0,32 A**.

**Peor caso (5 V)**, con RDS(on) = 140 mΩ (valor máximo a -4,5 V, conservador para VGS = -5 V):
- P = I²·R = 0,78² × 0,14 ≈ **85 mW**
- Caída: ≈ **0,11 V**. U1 ve unos 4,9 V, muy por encima del UVLO.
- Subida de temperatura: 120 °C/W × 0,085 W ≈ **10 °C**. Ese RθJA supone 1 in² de cobre:
  con menos cobre en el PCB será mayor. El RDS(on) además sube con la temperatura.

**A 12 V**, con VGS limitado a -12 V y RDS(on) máx. de 95 mΩ: P ≈ 0,32² × 0,095 ≈ **10 mW**.

**Margen de corriente.** El consumo normal (0,78 A) está muy por debajo de -2,6 A. El límite de corriente
del chip (1,45 a 2,45 A) es corriente pico del conmutador, no corriente media de entrada.
El comportamiento ante cortocircuito en la salida no está analizado.

**Arranque.** Antes de que el canal se encienda, la corriente pasa por el diodo interno. Con VSD hasta 1,2 V
serían unos 0,5 a 0,9 W durante un instante. Es aceptable por su corta duración.
Con R1 = 100 kΩ y Ciss = 272 pF, la constante de tiempo del encendido es de unos 27 µs (orden de magnitud),
despreciable frente a la rampa de una fuente.

## 6. Zener D1 y resistencia R1

- **¿Hace falta el zener?** Con 12 V máximo, VGS llega a -12 V y el límite es ±20 V.
  **Para 5-12 V no es estrictamente necesario.**
- **Para qué lo dejamos.** Protege el gate contra picos y deja margen si la entrada sube hacia 17 V.
- **Valor:** 12 V. Debe quedar por encima del VGS de trabajo y por debajo de 20 V, con margen por tolerancia.
- **Corriente por R1** con Vz = 12 V y Vin = 17 V: (17 - 12) / 100 kΩ = **50 µA**. Despreciable.
- **R1 = 100 kΩ:** mantiene el gate a GND con consumo casi nulo.

## 7. Riesgo abierto: picos al conectar en caliente

Al enchufar 12 V con cable largo y capacitores cerámicos, el circuito LC parásito puede dar un sobreimpulso
de hasta unas 2 veces la tensión de entrada (~24 V), por encima de los 20 V absolutos del TPS62162.
Es un riesgo teórico, no una cuenta cerrada. Mitigaciones posibles: diodo TVS (tensión de trabajo ≥ 12 V y
sujeción < 20 V), capacitor electrolítico o de polímero en paralelo con C1. Se confirma con osciloscopio.

## 8. Requisitos mínimos del MOSFET (para aceptar reemplazos)

El diseño no depende de una revisión ni de un fabricante. Cualquier reemplazo debe cumplir:

- Canal P, encapsulado SOT-23.
- |VDS| máx. ≥ 30 V y |VGS| máx. ≥ 20 V.
- |VGS(th)| máx. ≤ 3 V.
- RDS(on) máx. ≤ 140 mΩ a VGS = -4,5 V.
- |ID| continua ≥ 2,6 A.
- Pinout 1 = Gate, 2 = Source, 3 = Drain (**verificar en cada sustituto**: define la orientación de Q1).

Registrar en la lista de materiales el código exacto de compra (TSM2307CX RFG), la revisión del datasheet (F2511)
y la fecha de descarga (2026-11-27). Si el distribuidor muestra otra revisión, repetir este chequeo.

## 9. Pendientes

- [ ] Verificar en el esquemático que el cátodo (K) de D1 toca VIN_PROT.
- [ ] Verificar que los pines del símbolo de Q1 coinciden con los pads de la huella SOT-23.
- [ ] Medir la eficiencia real del buck para reemplazar el supuesto de 85 %.
- [ ] Medir el sobreimpulso al conectar en caliente y decidir si va un TVS.
- [ ] Exportar el esquemático a SVG y agregarlo a `docs/`.
- [ ] Protección contra sobretensión: candidata para la versión 2.

## 10. Conclusión

Con el rango 5-12 V, Q1 disipa como máximo unos 85 mW, con una caída de unos 0,11 V, muy por debajo de sus límites.
La protección contra polaridad invertida funciona por construcción: con la entrada invertida el MOSFET no se enciende.
El zener es un seguro opcional. **No hay protección contra sobretensión** y el sobreimpulso al conectar en caliente
queda como riesgo abierto.

## 10. Huellas 

| Referencia | Huella asignada | Offset X | Offset Y | Alineación X | Alineación Y | Rotación | Escala X | Escala Y |
|---|---|---:|---:|---|---|---:|---:|---:|
| Q1 | Package_TO_SOT_SMD:SOT-23 | 0 | 0 | Centrado | Centrado | 0 | 0 |  |
| R1 | Resistor_SMD:R_0603_1608Metric | 0 | 0 | Centrado | Centrado | 0 | 0 |  |
| D1 | Diode_SMD:D_SOD-123 | 0 | 0 | Centrado | Centrado | 0 | 0 |  |
