# Selección del convertidor Buck y dimensionamiento de sus componentes (U1, L1, C1, C2, R2)

Selección y justificación de la etapa buck con el TPS62162: salida nominal de 3,3 V,
hasta 1 A (capacidad del chip), con entrada de 5-12 V (objetivo de diseño; el chip admite 3-17 V).
Cada valor está respaldado por un datasheet o marcado como decisión de diseño o supuesto.
El propio datasheet aclara que su capítulo de aplicación no forma parte de la especificación,
así que todos los valores deben validarse con pruebas.

> **Estado: borrador.** > **Estado: borrador.** Faltan las secciones de capacitores, pull-up de PG y huellas.

Fuentes:
- TPS62160/61/62/63, "3-V to 17-V, 1-A Step-Down Converters with DCS-Control"
  (Texas Instruments, SLVSAM2E, mayo 2017). Consultado el 2026-11-27.
  Secciones usadas: 7.5 (características eléctricas), 9.2.2.3 a 9.2.2.7 (selección de componentes).
- STM32F411xC/xE (STMicroelectronics, DS10314): rango de alimentación y consumo del núcleo.
- Nota: la lista de componentes (tabla 4) y la figura 7 del datasheet de TI corresponden al TPS62160 (ajustable).
  Se aplican al TPS62162 (3,3 V fijo) por pertenecer a la misma familia; queda por validar con pruebas.

## 1. Requisitos

| Requisito | Valor | Origen |
|---|---|---|
| Tensión de entrada | 5 a 12 V | Decisión de diseño (el chip admite 3 a 17 V; el piso de 5 V viene de Q1) |
| Tensión de salida | 3,3 V nominal | Versión fija del TPS62162 |
| Precisión de salida | ±3 % en PWM; -3,5 % / +4 % en ahorro de energía | Datasheet TI, tabla 7.5 |
| Corriente de salida | hasta 1 A | Capacidad del chip; no verificada en la placa |
| Carga | STM32F411, VDD de 1,7 a 3,6 V | Datasheet ST |
| Consumo del núcleo | ~10 mA a 100 MHz, periféricos apagados (100 µA/MHz) | Datasheet ST |
| Corriente total estimada | 100 mA | **Supuesto de uso** (estimación del diseño, sin medir) |
| Consumo total | a definir | Depende de periféricos, sensores y LEDs |
| Ripple máximo | a definir; cuanto menor, mejor | Sensibilidad de IMU, barómetro y magnetómetro |
| Inductor | apantallado (shielded) | Decisión de diseño: magnetómetro cercano |
| Isat del inductor | ≥ IL(max) + 20 % | Criterio del datasheet TI, sec. 9.2.2.4 |
| Filtro L-C | dentro de las combinaciones probadas | Datasheet TI, tabla 2 |

Notas de la tabla:
- La precisión de ±3 % se mide con VIN ≥ VOUT + 1 V. El rango de ahorro de energía se mide con Cout = 22 µF.
  Ninguna de las dos incluye la regulación de línea y de carga.
- En la salida, el rango resultante es 3,20 a 3,40 V en PWM y 3,18 a 3,43 V en ahorro de energía,
  dentro del rango de 1,7 a 3,6 V del STM32F411.
- Se diseña para 1 A porque el consumo futuro es incierto. El consumo real será mucho menor (contar con este margen no representa un inconveniente, sino una ventaja para escalar el diseño en futuras versiones)
- A partir de qué corriente el chip pasa a modo de ahorro de energía lo da la ecuación 9 del datasheet, queda como pendiente (esto es fundamental para saber en que modo está trabajando el TPS62162) Continuous Conduction Mode (CCM) para carga elevada y Power Save Mode (PSM para cargas ligeras)
  
## 1.1 Componentes

| Pieza | Valor | Tamaño | Origen |
|---|---|---|---|
| U1 | TPS62162 | WSON-8 con pad térmico, cuerpo de 2,00 × 2,00 mm (DSG) | Datasheet TI |
| L1 | 2,2 µH (o 3,3 µH) | De 2,0 × 2,5 a 3,0 × 3,0 mm y de 1,2 a 1,5 mm de alto (familias tipo "3012" y "3015") | Datasheet TI, tabla 3 |
| C1 | 10 µF, 25 V, cerámico | 0805 | Datasheet TI, tabla 4 |
| C2 | 22 µF, 6,3 V, cerámico X7R o X5R | 0805 | Datasheet TI, tabla 4 y sec. 9.2.2.5.1 |

## 2. Inductor

L1 = 2,2 µH nominal (combinación estándar con Cout = 22 µF, tabla 2 del datasheet).
Alternativa: 3,3 µH, que el datasheet recomienda para tensiones de entrada bajas.
Pendiente: confirmar con la figura 23 si 2,2 µH entrega 1 A completo con 5 V de entrada.
Las cuentas usan L mínima = 2,2 µH − 20 % = 1,76 µH (tolerancia indicada por el datasheet).

Combinaciones de la tabla 2 (valores nominales, con ±20 % de variación asumida):
- 2,2 µH: válido con 10, 22, 47, 100 y 200 µF.
- 3,3 µH: válido con 10, 22, 47 y 100 µF.

## 2.1 ¿Qué necesitamos saber para elegir el inductor?

- Vin: tensión de entrada. Nuestro objetivo contempla hasta 12V
- Vout: 3,3 V.
- FSW: frecuencia nominal de conmutación.
- Vout: corriente máxima que esperamos consumir.
- (Aun estamos construyendo un modelo de alimentación general, no significa que cometimos un error en usar el TPS62162, queremos simplemente que un diseño solido son acompañe en futuras versiones)

## 3. Pendientes

- [ ] Figura 23 (corriente máxima de salida): confirmar 2,2 µH contra 3,3 µH con 5 V de entrada.
- [ ] Ecuación 9 y figuras 24, 25 y 32: punto de entrada al modo de ahorro de energía.
- [ ] Figuras 20 y 21: frecuencia de conmutación real (el datasheet da 2,25 MHz típica).
- [ ] Inductor concreto: la tabla 3 y la tabla 4 del datasheet dan corrientes distintas
      para el mismo VLF3012ST-2R2M1R4 (1,9 A contra 1,4 A). Ir a la hoja del fabricante.
- [ ] Capacitores: curvas de DC bias de los modelos concretos de C1 y C2.
- [ ] Modelo de los sensores (barómetro, IMU, magnetómetro) y consumo de cada uno *(en desarrollo)*
- [ ] Cantidad de LEDs y corriente de cada uno.
- [ ] Origen de la alimentación de 5-12 V (una batería 3S llega a 12,6 V cargada).
- [ ] Ambiente de trabajo (temperatura ambiente, caja cerrada o abierta).
- [ ] Medir la eficiencia real (hoy es un supuesto de 85 %).
- [ ] Sumar R2 a la lista de piezas de la sección 0 de `proteccion_entrada.md`.


## 3.1 Modelo de analisis y primera resolucion de "3. Pendientes"

### A. IMU de 6 ejes — ICM-42688-P

**Candidato seleccionado:** ICM-42688-P (TDK InvenSense).

**Justificación:** Se considera un buen candidato por su documentación técnica, mapa de registros, las especificaciones de ruido y la disponibilidad de información sobre sus interfaces SPI e I2C.

**Consumo energético:** Vamos a investigar el consumo del sensor en sus distintos modos de funcionamiento.

Vamos a desarrolarlo en breve, no necesariamente acá.

### B. Barómetro — BMP388

**Candidato seleccionado:** BMP388 (Bosch Sensortec).

**Justificación:** Cuenta con documentación técnica detallada, especificaciones de precisión y resolución, medición de presión y temperatura, y compatibilidad con interfaces I2C y SPI.

**Consumo energético:** Se analizará su consumo durante las mediciones.

Vamos a desarrolarlo en breve, no necesariamente acá.

B. Barómetro — BMP388 

Candidato seleccionado: BMP388 (Bosch Sensortec).

Justificación:

Documentación técnica y especificaciones de funcionamiento disponibles.

Mediciones de presión y temperatura.

Información sobre precisión, resolución y ruido.

Posibilidad de integración con el STM32 mediante I2C o SPI.

Aspectos por investigar:

-**(El desarrollo e investigación detallada de cada componente se abordarán en apartados independientes)**

Consumo durante mediciones y en modo de reposo.

Frecuencia de muestreo y tiempos de conversión.

Configuración de sobremuestreo y filtrado.

Requisitos de alimentación y desacoplamiento.


## 4. Próximos conceptos

- **A.** Corriente de saturación del inductor: IL(max) = Iout + ΔIL/2, más 20 % de margen.
- **B.** Capacitores C1 y C2: valor, tensión y DC bias.
- **C.** Pull-up de PG (R2).
- **D.** Requisitos mínimos de cada pieza, para aceptar reemplazos.
- **E.** Huellas.

## 5. Conclusión sobre la elección TPS62162 (hay que verificarlo en la placa)

(*suposición*)
 Aunque usemos el modo de ahorro automático (PSM - Power Save Mode) El TPS62162 pasa automáticamente a modo PFM (modulación por frecuencia de pulsos) cuando la corriente de salida baja de unos 100 mA.
 En ese régimen reduce la frecuencia de conmutación y mantiene una corriente de reposo de apenas 17 µA, evitando desperdiciar energía y manteniendo estable la tensión de 3,3 V incluso sin carga.
 
(*suposición*)
No tiene carga mínima requerida: A diferencia de reguladores antiguos o fuentes lineales específicas, un buck síncrono moderno con modo PSM no pierde regulación si el circuito consume 50 µA o 50 mA.


Podemos considerar que nuestra decisión de elegir el **TPS62162 como convertidor Buck** está técnicamente fundamentada y resulta adecuada para los requisitos que tenemos actualmente.

**No obstante, todavía nos encontramos en una etapa temprana del desarrollo.** Si por algún motivo necesitamos cambiar el regulador, eso no significa que hayamos perdido el tiempo ni que el trabajo realizado deje de ser útil. Así funciona el proceso de diseño: las decisiones se evalúan, se validan y, cuando es necesario, se revisan.

Además, todo el conocimiento adquirido durante este proceso puede trasladarse a otras aplicaciones y futuros proyectos. Incluso podríamos reutilizar el mismo regulador en diseños con especificaciones similares, pero con una demanda de corriente mayor, siempre que se mantenga dentro de sus límites eléctricos y térmicos.

**Por ejemplo, una aplicación futura podría incorporar dos microcontroladores que compartan el mismo riel de alimentación de 3,3 V, junto con sus respectivos periféricos y sensores.**

**El objetivo no es acertar a la primera con cada componente, sino desarrollar criterios de diseño que nos permitan justificar, evaluar y validar nuestras decisiones.**
