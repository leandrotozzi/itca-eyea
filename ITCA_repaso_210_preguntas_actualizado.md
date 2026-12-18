# ITCA — Guía de repaso del segundo parcial

**Electricidad y electrónica del automotor · Inyección naftera, encendido y diagnóstico**

210 preguntas de ocho simulacros (20 + 30 + 20 + 30 + 20 + 30 + 30 + 30), con cuatro opciones, respuesta correcta y explicación. El cuarto simulacro incluye ejercicios de refuerzo y el quinto se centra en siglas, sensores, lambda y correcciones de combustible. Las 11 preguntas adicionales anunciadas anteriormente no fueron generadas como una tanda independiente; en su lugar se incorpora el nuevo simulacro de 30 preguntas.

Material de práctica, no examen oficial de ITCA. Se conserva el orden original de las opciones redactadas; el cuestionario interactivo pudo mostrar las alternativas en otro orden. Las explicaciones están condensadas para facilitar el repaso.

## Prioridad de repaso: errores identificados

| Simulacro | Pregunta | Tema | Concepto correcto |
| --- | ---: | --- | --- |
| 1 | 18 | STFT positivo y fuga de vacío | La ECU agrega combustible; si la corrección disminuye al subir las RPM, sospechar aire no medido. |
| 3 | 5 | Intervalo entre encendidos | 720° / 4 cilindros = 180°. |
| 3 | 7 | Avance por vacío | A carga parcial y con depresión suficiente se añade avance, no dwell. |
| 3 | 17 | PWM | 100 Hz → 10 ms de período; 3 ms / 10 ms = 30 %. |
| 3 | 19 | STFT negativo | La ECU retira combustible; una presión excesiva puede enriquecer la mezcla. |
| 4 | 5 (global 75) | Mezcla rica / EVAP / STFT | La purga EVAP aporta vapor de combustible a la admisión, no aumenta por sí misma la presión de rampa. Si la mezcla resulta rica, la ECU acorta el aporte de los inyectores: STFT negativo. |
| 4 | 9 (global 79) | Bujía resistiva | La resistencia suprime interferencias eléctricas; el grado térmico depende de la capacidad de transferir calor a la tapa de cilindros. |
| 4 | 10 (global 80) | Fuga de alta tensión | Humedad y rastros de carbón sobre el aislador apuntan a una fuga eléctrica superficial. No son evidencia de baja presión de combustible. |
| 4 | 11 (global 81) | Tiempo entre chispas COP | 3000 RPM / 60 = 50 vueltas/s. Una vuelta dura 20 ms; una COP con una chispa cada dos vueltas dispara cada 40 ms. |
| 4 | 14 (global 84) | Balance de inyectores | En un balance con iguales condiciones iniciales, una caída de presión menor sugiere menor volumen descargado por el inyector. No prueba una falla de encendido. |
| 4 | 17 (global 87) | Factor lambda | Lambda = AFR real / AFR estequiométrica = 12,5 / 14,7 ≈ 0,85. No invertir el cociente; lambda menor que 1 indica mezcla rica. |
| 4 | 20 (global 90) | Frecuencia CKP | 1000 RPM / 60 × 36 pulsos/vuelta = 600 Hz. Convertir siempre RPM a vueltas por segundo antes de multiplicar. |
| 4 | 22 (global 92) | Masa de referencia | La señal se encuentra 2,0 V por encima de la masa local, que a su vez está 0,5 V por encima de la masa ECU: 2,0 + 0,5 = 2,5 V. |
| 4 | 27 (global 97) | Relé inversor | 85 y 86 son los terminales de bobina. El 30 es común; 87a es normalmente cerrado y 87 normalmente abierto. |
| 5 | 1 (global 101) | STFT | Short Term Fuel Trim: corrección de combustible a corto plazo, no avance de encendido. |
| 5 | 4 (global 104) | LTFT negativo | Corrección aprendida para retirar combustible ante una tendencia rica. |
| 5 | 5 (global 105) | AFR | Air Fuel Ratio: relación de masas de aire y combustible. |
| 5 | 20 (global 120) | STFT y aire no medido | Una tendencia pobre detectada en lazo cerrado requiere agregar combustible: STFT positivo. |
| 6 | 11 (global 131) | Tiempo entre chispas COP | 120.000 / 4000 = 30 ms; dos vueltas por ciclo, no cuatro. |
| 6 | 19 (global 139) | Masa de referencia | 3 + (−0,4) = 2,6 V. La masa local está por debajo de la referencia ECU. |
| 6 | 22 (global 142) | Corriente de bobina de relé | 12 / 80 = 0,15 A = 150 mA. |
| 7 | 13 (global 163) | Oscilograma del secundario | Pico de ruptura seguido de una tensión menor de mantenimiento del arco. |
| 7 | 25 (global 175) | P0172 | Sistema demasiado rico, banco 1; P0302 es falla de combustión del cilindro 2. |
| 8 | 7 (global 187) | P0172 vs. P0171 | P0172 = rico, banco 1; P0171 = pobre, banco 1. |
| 8 | 11 (global 191) | Borne 1 de la bobina | Borne 15: positivo bajo contacto. Borne 1: comando por negativo del primario. |
| 8 | 17 (global 197) | Identificación del banco 1 | Es el banco que contiene el cilindro 1; no tiene un lado universal. |

## Resultados y evolución — 17/12/2026

| Simulacro | Aciertos | Porcentaje | Nota proporcional / 10 |
| --- | ---: | ---: | ---: |
| 1 (resumen previo) | 19/20 | 95 % | 9,5 |
| 2 | Sin registro | — | — |
| 3 | 16/20 | 80 % | 8,0 |
| 4 | 21/30 | 70 % | 7,0 |
| 5 | 16/20 | 80 % | 8,0 |
| 6 | 27/30 | 90 % | 9,0 |
| 7 | 28/30 | 93,3 % | 9,3 |
| 8 | 27/30 | 90 % | 9,0 |

**Simulacro 4:** 9 errores. La nota es proporcional, no un criterio oficial de aprobación de ITCA. No se dispone de los resultados individuales del simulacro 2. El resultado y error del simulacro 1 proceden del resumen previo, no de un registro detallado.

| Bloque del simulacro 4 | Aciertos |
| --- | ---: |
| Refuerzo de errores anteriores (1–5) | 4/5 |
| Encendido electrónico (6–12) | 4/7 |
| Inyección y sensores (13–22) | 6/10 |
| Emisiones, electricidad y diagnóstico (23–30) | 7/8 |

**Progreso:** en los nuevos ejercicios de intervalo angular, avance por vacío y PWM respondiste correctamente. También acertaste la interpretación del LTFT positivo. El signo del STFT ante mezcla rica sigue siendo una dificultad recurrente. No hace falta volver a empezar todos los temas: conviene concentrarse en las nueve preguntas falladas.

## Repaso dirigido del simulacro 8 — 27/30 (90 %)

**Nota proporcional: 9/10.** Tres errores. Acertaste el ejercicio sobre el pico de ruptura y el mantenimiento de la chispa que habías fallado en el simulacro 7. El principal punto pendiente es la codificación OBD-II, además de distinguir los bornes de comando y alimentación de la bobina.

| Bloque | Aciertos |
| --- | ---: |
| Bornes DIN y relés | 7/8 |
| Encendido y bobinas | 5/5 |
| Inyección y sensores | 9/9 |
| Lambda, emisiones y mezcla | 6/6 |
| Códigos OBD-II | 0/2 |

### Prioridad alta: códigos OBD-II y bancos (preguntas globales 187 y 197)

| Código | Mezcla | Banco |
| --- | --- | --- |
| P0171 | Pobre | 1 |
| P0172 | Rica | 1 |
| P0174 | Pobre | 2 |
| P0175 | Rica | 2 |

**Banco 1:** grupo de cilindros que incluye al cilindro número 1. No necesariamente es el lado derecho ni izquierdo: depende de la numeración del fabricante. El banco 2 es el otro grupo en un motor con dos bancos. P0302 se refiere a una falla de combustión detectada en el cilindro 2, no al banco 2.

### Prioridad alta: bornes DIN (pregunta global 191)

| Borne | Función |
| --- | --- |
| 15 | Positivo bajo contacto |
| 1 | Comando del primario por negativo, en la bobina convencional |
| 4 | Salida de alta tensión |
| 30 | Positivo directo; común de potencia en el relé convencional |
| 31 | Masa |
| 50 | Comando de arranque |
| 85 | Negativo de bobina del relé (designación convencional) |
| 86 | Positivo de bobina del relé (designación convencional) |
| 87 | Contacto normalmente abierto |
| 87a | Contacto normalmente cerrado |

En una bobina convencional con conexión primaria-secundaria común al borne 1, el primario se encuentra entre 15 y 1 y el secundario entre 4 y 1. El transistor conecta el borne 1 a masa durante el dwell y lo desconecta para generar la chispa. En bobinas modernas COP, el pinout específico depende del fabricante.

**Recordatorio de relé inversor:** reposo = 30–87a; activado = 30–87. Si incorpora diodo de protección, respetar la polaridad indicada.

**Práctica recomendada:** volver a responder las preguntas globales 187, 191 y 197. En particular, memorizar la diferencia entre P0171 y P0172; no confundir la condición de mezcla detectada con la acción correctiva de la ECU.

## Repaso dirigido del simulacro 7 — 28/30 (93,3 %)

**Nota proporcional: 9,3/10.** Dos errores. Mejoraste respecto de los simulacros 5 (80 %) y 6 (90 %). Acertaste los tres ejercicios de refuerzo de los errores del simulacro 6: período COP, masa de referencia y corriente de bobina del relé. Nuevamente, todas las preguntas de mezcla fueron correctas.

| Bloque | Aciertos |
| --- | ---: |
| Electricidad, mediciones y relés | 6/6 |
| Encendido electrónico | 5/6 |
| Mezcla, lambda y emisiones | 6/6 |
| Sensores, inyección y diagnóstico | 7/8 |
| Siglas y terminología | 4/4 |

### Prioridad 1: oscilograma del secundario de encendido (pregunta global 163)

- Al abrir el circuito primario, el colapso del campo magnético induce alta tensión en el secundario.
- Antes de que exista un camino conductor entre los electrodos, la tensión sube hasta el pico de ruptura (ionización del gas).
- Una vez establecido el arco, la tensión cae a un nivel más bajo, suficiente para mantener la chispa. Esta etapa se denomina línea de combustión o tensión de mantenimiento.
- Al agotarse la energía de la bobina, el arco termina y pueden observarse oscilaciones amortiguadas.
- La forma, polaridad, amplitud y duración exactas dependen del sistema y del método de medición.

Esquema conceptual de la magnitud de tensión secundaria (no a escala):

```text
Tensión
   ^         Pico de ruptura
   |          /\
   |         /  \
   |        /    \____ Línea de mantenimiento
   |       /          \________
   |______/                    \_~_~___
   +-----------------------------------> tiempo
                               Fin de chispa
```

Recordatorio: iniciar un arco requiere más tensión que sostenerlo. Esto explica por qué la tensión no aumenta continuamente durante la chispa.

### Prioridad 2: códigos genéricos OBD-II (pregunta global 175)

| Código | Significado |
| --- | --- |
| P0171 | Sistema demasiado pobre, banco 1 |
| P0172 | Sistema demasiado rico, banco 1 |
| P0174 | Sistema demasiado pobre, banco 2 |
| P0175 | Sistema demasiado rico, banco 2 |
| P0300 | Fallas de combustión aleatorias o múltiples |
| P0301 | Falla de combustión detectada en cilindro 1 |
| P0302 | Falla de combustión detectada en cilindro 2 |
| P0303 | Falla de combustión detectada en cilindro 3 |

El banco es un grupo de cilindros, no un número de cilindro individual. El banco 1 contiene el cilindro 1. Un código orienta el diagnóstico, pero no identifica por sí solo un componente que deba reemplazarse.

**Repaso final sugerido:** volver a resolver las preguntas 163 y 175, leer la tabla de códigos y repasar la forma de onda primaria/secundaria. Mantener un repaso breve de lambda, STFT/LTFT y los cálculos eléctricos ya acertados.

## Repaso dirigido del simulacro 6 — 27/30 (90 %)

**Nota proporcional: 9/10.** Tres errores. Se acertaron todas las preguntas de mezcla, lambda y correcciones de combustible de esta tanda, así como las siete preguntas de siglas. Esto muestra progreso respecto de las tandas anteriores; conviene mantener un repaso breve de esos conceptos.

| Bloque | Aciertos |
| --- | ---: |
| Mezcla, lambda y fuel trims | 6/6 |
| Siglas | 7/7 |
| Encendido electrónico | 4/5 |
| Electricidad y relés | 4/6 |
| Sensores, inyección y diagnóstico | 6/6 |

### Prioridad actual: cálculos y referencias eléctricas

1. **Período entre chispas de una misma COP (una chispa por ciclo de cuatro tiempos):** un giro dura 60.000/RPM ms; dos giros duran 120.000/RPM ms. A 4000 RPM, una vuelta dura 15 ms y el ciclo dura 30 ms. Los cuatro tiempos no equivalen a cuatro vueltas. No confundir la frecuencia de una bobina con la frecuencia total de encendidos del motor ni con un sistema de chispa perdida.
2. **Masa de referencia:** V(señal respecto de ECU) = V(señal respecto de masa local) + V(masa local respecto de ECU). Si la masa local está por debajo, el último término es negativo. Ejemplo: 3 − 0,4 = 2,6 V. Si estuviera 0,4 V por encima, serían 3,4 V. Siempre identificar los dos puntos de medición.
3. **Ley de Ohm y conversiones:** I = V/R. Con 12 V y 80 Ω, I = 0,15 A. Para pasar de A a mA, multiplicar por 1000: 150 mA. Verificación inversa: 0,15 × 80 = 12 V. No confundir la corriente de la bobina con la corriente nominal que pueden manejar los contactos.

### Mantenimiento de los conceptos ya acertados

- Sonda angosta de zirconia caliente: señal baja (~100 mV) → tendencia pobre → ECU agrega combustible (STFT positivo); señal alta (~850–900 mV) → tendencia rica → ECU retira combustible (STFT negativo), en lazo cerrado y si la lectura es válida.
- Lambda = AFR real / AFR estequiométrico. Lambda no tiene unidades; la tensión de la sonda se expresa en V o mV.
- LTFT: adaptación aprendida. STFT: corrección inmediata. Los signos indican si se agrega o retira combustible, no necesariamente el estado actual de la mezcla tras la compensación.
- Relé inversor: 85/86 bobina, 30 común, 87 normalmente abierto, 87a normalmente cerrado. Respetar polaridad si tiene diodo interno.

## Repaso dirigido del simulacro 5 — 16/20 (80 %)

Nota proporcional: 8/10. Cuatro errores. Los resultados individuales del quinto simulacro están registrados en las preguntas 101–120.

| Bloque | Aciertos |
| --- | ---: |
| Siglas y terminología | 11/13 |
| Lambda y correcciones de combustible | 4/6 |
| Comando PWM | 1/1 |

**Prioridad máxima:** distinguir el estado de la mezcla de la acción correctiva de la ECU. El error de signo del STFT/LTFT se repite en varios simulacros. En esta tanda acertaste las dos preguntas de tensión de la sonda (100 mV y oscilación 100–900 mV), así como STFT positivo en la pregunta 3; sin embargo, volviste a invertir el signo al aplicar el concepto a una fuga de admisión (pregunta 20).

| Condición detectada (en lazo cerrado) | AFR respecto del estequiométrico | Factor lambda (sin unidad) | Sonda angosta de zirconia caliente, anterior al catalizador | Acción de la ECU |
| --- | --- | --- | --- | --- |
| Rica | Menor | < 1 | Alta: típicamente 800–900 mV | Retira combustible: STFT tiende a negativo |
| Estequiométrica | Igual | 1 | Zona de transición, aproximadamente 450 mV; normalmente oscila en lazo cerrado | No requiere una nueva corrección por esa condición ideal; las adaptaciones previas pueden mantenerse |
| Pobre | Mayor | > 1 | Baja: típicamente 100–200 mV | Agrega combustible: STFT tiende a positivo |

**Regla de memoria:** pobre → poner combustible (+); rica → retirar combustible (−). STFT y LTFT describen la acción de control, no el valor de lambda ni la tensión de la sonda. Un LTFT negativo representa una adaptación aprendida para retirar combustible; no implica necesariamente que la mezcla actual siga rica. Una sonda angosta mide oxígeno residual y su respuesta es muy no lineal: no permite convertir linealmente los mV en AFR. Estos rangos no se aplican directamente a sondas de banda ancha ni de titanio.

**Unidades:** 0,45 V = 450 mV; 0,4 V = 400 mV. No confundir con 0,4 mV = 0,0004 V. La relación AFR estequiométrica de la nafta convencional sin etanol es aproximadamente 14,7:1 en masa; varía con la composición del combustible.

### Glosario de siglas de los ocho simulacros

| Sigla | Inglés | Significado |
| --- | --- | --- |
| STFT | Short Term Fuel Trim | Corrección de combustible a corto plazo |
| LTFT | Long Term Fuel Trim | Corrección de combustible a largo plazo |
| AFR | Air Fuel Ratio | Relación aire/combustible en masa |
| ECU | Electronic Control Unit | Unidad electrónica de control |
| CKP | Crankshaft Position | Posición del cigüeñal |
| CMP | Camshaft Position | Posición del árbol de levas |
| TPS | Throttle Position Sensor | Sensor de posición de mariposa |
| MAP | Manifold Absolute Pressure | Presión absoluta del múltiple de admisión |
| MAF | Mass Air Flow | Caudal másico de aire |
| IAT | Intake Air Temperature | Temperatura del aire de admisión |
| IAC | Idle Air Control | Control de aire de ralentí |
| ECT | Engine Coolant Temperature | Temperatura del refrigerante |
| NTC | Negative Temperature Coefficient | Coeficiente de temperatura negativo |
| PTC | Positive Temperature Coefficient | Coeficiente de temperatura positivo |
| MIL | Malfunction Indicator Lamp | Testigo de avería (Check Engine) |
| APP | Accelerator Pedal Position | Posición del pedal del acelerador |
| CAN | Controller Area Network | Red de comunicación entre unidades de control |
| PWM | Pulse Width Modulation | Modulación por ancho de pulso |
| OBD / OBD-II | On-Board Diagnostics | Diagnóstico a bordo / segunda generación |
| DTC | Diagnostic Trouble Code | Código de falla de diagnóstico |
| COP | Coil On Plug | Bobina sobre bujía |
| DIS | Distributorless Ignition System | Encendido sin distribuidor |
| CDI | Capacitor Discharge Ignition | Encendido por descarga capacitiva |
| GDI | Gasoline Direct Injection | Inyección directa de nafta |
| EVAP | Evaporative Emission Control System | Control de emisiones evaporativas del combustible |
| EGR | Exhaust Gas Recirculation | Recirculación de gases de escape |
| RPM | Revolutions Per Minute | Revoluciones por minuto |
| PMS / PMI | TDC / BDC (Top / Bottom Dead Center) | Punto muerto superior / inferior |
| NO / NC | Normally Open / Normally Closed | Normalmente abierto / cerrado |
| CO / HC / NOx | Carbon monoxide / Hydrocarbons / Nitrogen oxides | Monóxido de carbono / hidrocarburos / óxidos de nitrógeno |

**Práctica recomendada:** volver a responder las preguntas globales 101, 104, 105 y 120, junto con 75 y 87 del simulacro anterior, sin consultar las respuestas. Escribir de memoria la relación entre AFR, lambda, mV y signo del trim.

## Repaso dirigido de los nueve errores del simulacro 4

### Prioridad alta: mezcla y dosificación

- **Lambda y fuel trims (75 y 87).** Lambda = AFR real / AFR estequiométrica. Lambda < 1: rica; lambda > 1: pobre. En lazo cerrado, ante una condición rica detectada la ECU intenta quitar combustible (STFT negativo); ante una condición pobre intenta agregarlo (STFT positivo). El trim expresa la corrección, no una medida directa de lambda. Un EVAP que deja pasar vapores abundantes puede enriquecer sin modificar la presión de rampa.
- **Balance de inyectores (84).** Con el mismo pulso, presión inicial y condiciones de prueba, una caída menor de presión sugiere menor volumen descargado. Verificar comando, movimiento de aguja, caudal y posibles obstrucciones antes de condenar el componente.

### Prioridad alta: cálculos y referencias eléctricas

- **Tiempo de encendido COP (81).** Para una chispa por ciclo de cuatro tiempos en una misma bobina: T [ms] = 120 000 / RPM. A 3000 RPM: 40 ms. No confundir con el intervalo entre encendidos de distintos cilindros: para N cilindros uniformemente espaciados, T [ms] = 120 000 / (RPM × N).
- **Frecuencia CKP (90).** f [Hz] = RPM / 60 × pulsos por vuelta. A 1000 RPM y 36 pulsos por vuelta: 600 Hz. Con dientes faltantes, distinguir frecuencia media de pulsos físicos y frecuencia nominal correspondiente al paso entre dientes consecutivos.
- **Masa de referencia (92).** V señal respecto de ECU = V señal respecto de masa local + V masa local respecto de ECU, con signos. Si la masa local está a +0,5 V y la señal local es +2,0 V, la entrada mide +2,5 V.
- **Relé inversor (97).** 85/86: bobina; 30: contacto común; 87: normalmente abierto (NO); 87a: normalmente cerrado (NC). Sin energizar: 30–87a; energizado: 30–87. Esto supone un relé inversor convencional, no un relé con doble salida 87.

### Prioridad media: encendido y diagnóstico visual

- **Bujía resistiva (79).** La resistencia reduce interferencias electromagnéticas. El grado térmico describe disipación de calor y es una característica distinta.
- **Aislamiento de alta tensión (80).** Humedad, grietas y rastros de carbón favorecen fugas superficiales. Inspeccionar bujía, capuchón y aislamiento; no manipular el circuito de alta tensión con el motor en marcha.

### Tabla de memoria rápida

| Condición | Interpretación |
| --- | --- |
| Mezcla rica detectada en lazo cerrado | STFT tiende a negativo |
| Mezcla pobre detectada en lazo cerrado | STFT tiende a positivo |
| Lambda 0,85 | Rica |
| Lambda 1,18 | Pobre |
| 3000 RPM, COP, una chispa por ciclo | 40 ms entre chispas de esa bobina |
| 1000 RPM, 36 pulsos/vuelta | 600 Hz |
| Masa local +0,5 V, señal local +2 V | ECU mide +2,5 V |
| Relé inversor en reposo | Continuidad 30–87a |

**Sugerencia de estudio:** primero resolvé de nuevo las preguntas 75, 87, 81, 90 y 92 sin mirar las respuestas; después 84, 97, 79 y 80. Finalmente repasá los errores anteriores marcados en los otros simulacros.

## Recordatorio rápido

- **Bobina:** primario = menos espiras, alambre grueso y menor resistencia; secundario = más espiras, alambre fino y mayor resistencia.
- **Dwell:** tiempo de carga del primario. La chispa se origina al interrumpir rápidamente su corriente.
- **Ciclo de cuatro tiempos:** 720° por cilindro. Intervalo uniforme de encendido = 720° / número de cilindros.
- **Avance:** se enciende antes del PMS para aprovechar la presión después del PMS; ante detonación normalmente se atrasa.
- **STFT positivo:** agrega combustible. **STFT negativo:** retira combustible. Interpretar junto con LTFT, carga y realimentación lambda.
- **PWM:** período T = 1/f; duty cycle = (tiempo activo / T) × 100 %.
- **Presión diferencial del inyector:** presión de rampa menos presión del múltiple, usando la misma referencia.
- **Lambda de banda estrecha caliente:** tensión baja suele indicar mezcla pobre; tensión alta, rica.
- **MAP:** presión absoluta; MAF: caudal másico; CKP: posición/régimen; CMP: fase; ECT: temperatura de refrigerante.

---

## Simulacro 1 — Inyección electrónica (20 preguntas)

### 1. Mezcla aire-combustible

En un motor naftero convencional, ¿qué representa una relación estequiométrica de 14,7:1?

- **A.** 14,7 gramos de combustible por cada gramo de aire.
- **B.** 14,7 gramos de aire por cada gramo de combustible.
- **C.** 14,7 litros de aire por cada litro de combustible.
- **D.** Una presión de combustible de 14,7 bar.

**Respuesta correcta: B. 14,7 gramos de aire por cada gramo de combustible.**

**Explicación:** Es una relación de masas: aproximadamente 14,7 kg de aire por cada kg de nafta convencional, correspondiente a lambda = 1.

---

### 2. Sensor MAP

En un motor atmosférico con una presión ambiental de 100 kPa, el MAP indica 30 kPa en ralentí. ¿Qué debería ocurrir al abrir completamente la mariposa bajo carga?

- **A.** La presión absoluta debería disminuir a 10 kPa.
- **B.** La presión debería mantenerse en 30 kPa.
- **C.** La presión debería superar necesariamente los 150 kPa.
- **D.** La presión absoluta debería aproximarse a 100 kPa.

**Respuesta correcta: D. La presión absoluta debería aproximarse a 100 kPa.**

**Explicación:** Al abrir la mariposa disminuye la depresión del múltiple y la presión absoluta se aproxima a la atmosférica.

---

### 3. Sensor de temperatura

Un sensor ECT de tipo NTC se conecta a masa y la ECU tiene una resistencia pull-up a 5 V. ¿Qué sucede al aumentar la temperatura?

- **A.** Disminuyen la resistencia del sensor y la tensión de señal.
- **B.** Aumentan la resistencia y la tensión de señal.
- **C.** Disminuye la resistencia y aumenta la tensión de señal.
- **D.** Aumenta la frecuencia de la señal.

**Respuesta correcta: A. Disminuyen la resistencia del sensor y la tensión de señal.**

**Explicación:** Un NTC reduce su resistencia al calentarse. En este divisor resistivo también disminuye la tensión de señal.

---

### 4. Sensor de régimen y posición

¿Qué característica tiene la señal de un CKP inductivo pasivo?

- **A.** Es cuadrada y siempre tiene una amplitud de 5 V.
- **B.** Es una tensión continua proporcional a la temperatura.
- **C.** Es alterna y su amplitud depende, entre otros factores, del régimen de giro.
- **D.** Es una comunicación digital CAN.

**Respuesta correcta: C. Es alterna y su amplitud depende, entre otros factores, del régimen de giro.**

**Explicación:** El captor genera tensión por variación del flujo magnético. La amplitud suele aumentar con las RPM.

---

### 5. Sensor de fase

¿Qué información aporta el CMP que no puede determinar por sí solo un CKP convencional?

- **A.** La presión del múltiple de admisión.
- **B.** La fase del ciclo de 720°, permitiendo distinguir compresión de escape.
- **C.** La velocidad instantánea del cigüeñal exclusivamente.
- **D.** El avance de encendido real de la bujía.

**Respuesta correcta: B. La fase del ciclo de 720°, permitiendo distinguir compresión de escape.**

**Explicación:** El árbol de levas gira una vez cada dos vueltas del cigüeñal; permite identificar la fase del ciclo.

---

### 6. Control eléctrico del inyector

En un sistema multipunto convencional con comando por negativo, ¿cómo activa la ECU un inyector?

- **A.** Varía permanentemente la alimentación de referencia de 5 V.
- **B.** Invierte la polaridad del inyector en cada ciclo.
- **C.** Lo alimenta mediante la señal del CKP.
- **D.** Conecta temporalmente a masa su terminal de comando.

**Respuesta correcta: D. Conecta temporalmente a masa su terminal de comando.**

**Explicación:** Habitualmente el inyector recibe positivo desde un relé y un transistor de la ECU cierra el circuito hacia masa.

---

### 7. Presión de combustible

¿Por qué un regulador de presión de combustible referenciado al vacío del múltiple reduce la presión manométrica de la rampa en ralentí?

- **A.** Para mantener aproximadamente constante la diferencia de presión entre la rampa y el múltiple.
- **B.** Para aumentar la resistencia eléctrica del inyector.
- **C.** Para evitar que la bomba gire en ralentí.
- **D.** Para enriquecer la mezcla independientemente del tiempo de inyección.

**Respuesta correcta: A. Para mantener aproximadamente constante la diferencia de presión entre la rampa y el múltiple.**

**Explicación:** El caudal del inyector depende de la presión diferencial. El regulador compensa las variaciones de presión del múltiple.

---

### 8. Sonda lambda

Una sonda de oxígeno convencional de zirconia, de banda estrecha y a temperatura de funcionamiento, entrega aproximadamente 0,85 V. ¿Qué indica?

- **A.** Mezcla pobre.
- **B.** Mezcla exactamente estequiométrica en todos los casos.
- **C.** Mezcla rica.
- **D.** Una presión excesiva de escape.

**Respuesta correcta: C. Mezcla rica.**

**Explicación:** Una sonda de banda estrecha suele indicar 0,8–0,9 V con mezcla rica y 0,1–0,2 V con mezcla pobre.

---

### 9. Lazo cerrado

¿Qué caracteriza al funcionamiento de la inyección en closed loop?

- **A.** La ECU deja de controlar los inyectores.
- **B.** La ECU corrige la dosificación utilizando la realimentación de la sonda lambda.
- **C.** La presión de combustible se vuelve siempre constante respecto de la atmósfera.
- **D.** La ECU ignora las mediciones de los gases de escape.

**Respuesta correcta: B. La ECU corrige la dosificación utilizando la realimentación de la sonda lambda.**

**Explicación:** La ECU emplea la realimentación de la sonda para corregir la dosificación y alcanzar la mezcla objetivo.

---

### 10. Sensor MAF

¿Qué magnitud mide principalmente un sensor MAF de hilo o película caliente?

- **A.** La presión absoluta del múltiple.
- **B.** El ángulo de apertura de la mariposa.
- **C.** La cantidad de oxígeno presente en el escape.
- **D.** El caudal másico de aire que ingresa al motor.

**Respuesta correcta: D. El caudal másico de aire que ingresa al motor.**

**Explicación:** Mide la masa de aire por unidad de tiempo mediante el intercambio térmico con un elemento calefaccionado.

---

### 11. Diagnóstico del TPS

Un TPS potenciométrico tiene alimentación y masa correctas, pero su tensión presenta saltos bruscos al abrir lentamente la mariposa. ¿Qué sospecharías primero?

- **A.** Desgaste de la pista resistiva o falso contacto en el sensor o su circuito de señal.
- **B.** Obstrucción del filtro de combustible.
- **C.** Exceso de presión en la rampa.
- **D.** Falla del catalizador.

**Respuesta correcta: A. Desgaste de la pista resistiva o falso contacto en el sensor o su circuito de señal.**

**Explicación:** La señal debe variar progresivamente. Las discontinuidades sugieren desgaste o problemas de conexión.

---

### 12. Control de ralentí

En un motor con mariposa mecánica y actuador de ralentí paso a paso, ¿qué hace normalmente dicho actuador?

- **A.** Modifica directamente el avance del árbol de levas.
- **B.** Regula la presión de combustible.
- **C.** Regula el paso de aire por un conducto de derivación de la mariposa.
- **D.** Modifica la tensión de alimentación del CKP.

**Respuesta correcta: C. Regula el paso de aire por un conducto de derivación de la mariposa.**

**Explicación:** El actuador regula el aire que pasa por un bypass cuando la mariposa está cerrada o casi cerrada.

---

### 13. Bobina de encendido

¿En qué momento se genera normalmente la alta tensión necesaria para producir la chispa en una bobina de encendido inductiva?

- **A.** Cuando comienza a circular corriente por el primario.
- **B.** Cuando se interrumpe rápidamente la corriente del primario.
- **C.** Cuando la corriente del primario permanece constante.
- **D.** Cuando se desconecta la sonda lambda.

**Respuesta correcta: B. Cuando se interrumpe rápidamente la corriente del primario.**

**Explicación:** La interrupción de corriente provoca el rápido colapso del campo magnético e induce alta tensión en el secundario.

---

### 14. Sensor de detonación

Si la ECU detecta detonación durante el funcionamiento del motor, ¿qué corrección aplica habitualmente?

- **A.** Adelanta el encendido.
- **B.** Aumenta la tensión de batería.
- **C.** Desconecta permanentemente el CMP.
- **D.** Atrasa el avance de encendido.

**Respuesta correcta: D. Atrasa el avance de encendido.**

**Explicación:** La ECU suele atrasar el encendido para reducir la tendencia a la detonación.

---

### 15. Presión y caudal

Un auto regula correctamente, pero pierde potencia al acelerar bajo carga. La presión de combustible es correcta en ralentí y cae al exigir el motor. ¿Qué verificarías?

- **A.** El caudal de la bomba, las restricciones del circuito y la alimentación eléctrica de la bomba bajo carga.
- **B.** Únicamente la resistencia del sensor ECT.
- **C.** El funcionamiento del motor de arranque.
- **D.** La continuidad del calefactor de la sonda posterior al catalizador.

**Respuesta correcta: A. El caudal de la bomba, las restricciones del circuito y la alimentación eléctrica de la bomba bajo carga.**

**Explicación:** Una bomba desgastada, un filtro obstruido o una caída de tensión pueden limitar el suministro cuando aumenta la demanda.

---

### 16. Catalizador

¿Qué tres contaminantes trata principalmente un catalizador de tres vías?

- **A.** Oxígeno, nitrógeno y vapor de agua.
- **B.** CO₂, oxígeno e hidrógeno.
- **C.** Monóxido de carbono, hidrocarburos sin quemar y óxidos de nitrógeno.
- **D.** Combustible líquido, aceite y partículas metálicas.

**Respuesta correcta: C. Monóxido de carbono, hidrocarburos sin quemar y óxidos de nitrógeno.**

**Explicación:** Oxida CO y HC y reduce NOx; funciona especialmente bien cerca de la estequiometría.

---

### 17. Sistema EVAP

¿Cuál es la función del cánister de carbón activado?

- **A.** Enfriar el combustible que retorna al tanque.
- **B.** Retener los vapores de combustible para introducirlos posteriormente en la admisión de manera controlada.
- **C.** Recircular los gases de escape.
- **D.** Aumentar la presión de la rampa.

**Respuesta correcta: B. Retener los vapores de combustible para introducirlos posteriormente en la admisión de manera controlada.**

**Explicación:** El EVAP evita la liberación directa de vapores del tanque y los recupera mediante una válvula de purga.

---

### 18. Diagnóstico de mezcla — ⚠️ Repasar

Un motor presenta un STFT de +22 % en ralentí y de +3 % a 2500 RPM sin carga. ¿Cuál es una causa especialmente compatible con este comportamiento?

- **A.** Un inyector que permanece abierto.
- **B.** Un exceso permanente de presión de combustible.
- **C.** Una purga EVAP bloqueada en posición cerrada.
- **D.** Una entrada de aire no medido por una fuga de vacío en la admisión.

**Respuesta correcta: D. Una entrada de aire no medido por una fuga de vacío en la admisión.**

**Explicación:** La fuga representa una fracción mayor del caudal de aire en ralentí; al aumentar el caudal normal, su impacto relativo disminuye.

> Tema señalado como error en el resumen del primer simulacro.

---

### 19. Inyección directa

¿Cuál es una diferencia fundamental entre la inyección indirecta multipunto y la inyección directa naftera?

- **A.** La directa introduce combustible en la cámara de combustión y normalmente utiliza una etapa de alta presión.
- **B.** La indirecta siempre requiere mayor presión que la directa.
- **C.** La directa no necesita inyectores eléctricos.
- **D.** La indirecta no utiliza una unidad de control.

**Respuesta correcta: A. La directa introduce combustible en la cámara de combustión y normalmente utiliza una etapa de alta presión.**

**Explicación:** La inyección directa introduce combustible en el cilindro y requiere normalmente presiones mucho mayores que la indirecta.

---

### 20. Diagnóstico integral

El motor de arranque gira normalmente, pero el motor no enciende. El escáner indica 0 RPM durante el arranque y no hay chispa ni pulsos de inyección. ¿Qué verificarías prioritariamente?

- **A.** El estado del catalizador.
- **B.** La resistencia del motor paso a paso.
- **C.** La señal del CKP, su cableado y su rueda fónica.
- **D.** La válvula de purga del cánister.

**Respuesta correcta: C. La señal del CKP, su cableado y su rueda fónica.**

**Explicación:** Sin información de régimen y posición, la ECU puede inhibir tanto la chispa como la inyección. Verificar antes de reemplazar.

---

## Simulacro 2 — Inyección y encendido electrónico (30 preguntas)

### 1. Bobina

En una bobina de encendido convencional, ¿qué bobinado tiene mayor cantidad de espiras?

- **A.** El primario.
- **B.** Ambos tienen la misma cantidad.
- **C.** El secundario.
- **D.** Depende del régimen del motor.

**Respuesta correcta: C. El secundario.**

**Explicación:** El secundario tiene muchas más espiras de alambre fino. El primario tiene menos espiras y alambre más grueso.

---

### 2. Electromagnetismo

Durante la circulación de corriente por el primario de la bobina, ¿dónde se almacena principalmente la energía?

- **A.** En el campo magnético de la bobina.
- **B.** En el aislamiento del secundario.
- **C.** En la resistencia de la bujía.
- **D.** En el transistor de comando.

**Respuesta correcta: A. En el campo magnético de la bobina.**

**Explicación:** La energía se almacena en el campo magnético: E = ½ × L × I², idealmente.

---

### 3. Dwell

¿Qué se denomina dwell en un sistema de encendido electrónico inductivo?

- **A.** El tiempo de duración de la chispa.
- **B.** El avance de encendido expresado en grados.
- **C.** El intervalo entre dos inyecciones.
- **D.** El tiempo durante el cual se energiza el primario de la bobina.

**Respuesta correcta: D. El tiempo durante el cual se energiza el primario de la bobina.**

**Explicación:** Es el tiempo de carga de la bobina. La ECU puede ajustarlo según la tensión y condiciones de funcionamiento.

---

### 4. Alta tensión

¿Qué fenómeno provoca la aparición de alta tensión en el secundario de la bobina?

- **A.** La circulación constante de corriente por el primario.
- **B.** El rápido colapso del campo magnético al interrumpir la corriente del primario.
- **C.** El aumento de resistencia de la bujía por temperatura.
- **D.** La alimentación continua de 12 V al secundario.

**Respuesta correcta: B. El rápido colapso del campo magnético al interrumpir la corriente del primario.**

**Explicación:** La rápida variación del flujo induce tensión en ambos bobinados, especialmente en el secundario.

---

### 5. Corriente de primario

¿Qué puede ocurrir si se mantiene energizado el primario durante un tiempo excesivo, sin limitación de corriente?

- **A.** Disminuye progresivamente la corriente hasta cero.
- **B.** Aumenta indefinidamente la energía útil de la chispa.
- **C.** Se produce calentamiento excesivo de la bobina y del transistor.
- **D.** Aumenta la resistencia de aislamiento del secundario.

**Respuesta correcta: C. Se produce calentamiento excesivo de la bobina y del transistor.**

**Explicación:** Prolongar innecesariamente el dwell aumenta pérdidas térmicas y puede dañar la bobina o el transistor.

---

### 6. DIS

En un sistema DIS de chispa perdida, ¿en qué tiempos se encuentran los dos cilindros asociados a una misma bobina cuando se produce la chispa?

- **A.** Uno en compresión y otro en escape.
- **B.** Ambos en compresión.
- **C.** Uno en admisión y otro en expansión.
- **D.** Ambos en escape.

**Respuesta correcta: A. Uno en compresión y otro en escape.**

**Explicación:** Ambos pistones llegan al PMS, pero uno termina compresión y el otro escape. La segunda chispa es perdida.

---

### 7. COP

¿Qué caracteriza a un sistema de encendido COP (Coil On Plug)?

- **A.** Una bobina única con distribuidor mecánico.
- **B.** Una bobina cada dos cilindros necesariamente.
- **C.** Un condensador conectado directamente a cada bujía.
- **D.** Una bobina individual montada directamente sobre cada bujía.

**Respuesta correcta: D. Una bobina individual montada directamente sobre cada bujía.**

**Explicación:** COP permite el control individual y elimina los cables largos de alta tensión.

---

### 8. Avance

¿Por qué generalmente se necesita iniciar la combustión antes de que el pistón alcance el PMS de compresión?

- **A.** Porque la bujía no puede producir chispa en el PMS.
- **B.** Porque la combustión requiere tiempo y se busca alcanzar la máxima presión después del PMS.
- **C.** Porque el inyector debe permanecer abierto durante el escape.
- **D.** Porque la presión del cilindro debe ser máxima antes del PMS.

**Respuesta correcta: B. Porque la combustión requiere tiempo y se busca alcanzar la máxima presión después del PMS.**

**Explicación:** La llama necesita tiempo para propagarse. Se busca aprovechar la presión durante la expansión.

---

### 9. Bujías

Si aumenta excesivamente la separación entre los electrodos de una bujía, ¿qué sucede normalmente?

- **A.** Aumenta la tensión necesaria para iniciar la chispa.
- **B.** Disminuye la tensión necesaria para iniciar la chispa.
- **C.** Aumenta automáticamente la corriente del primario.
- **D.** No cambia ninguna característica eléctrica.

**Respuesta correcta: A. Aumenta la tensión necesaria para iniciar la chispa.**

**Explicación:** Una separación mayor suele exigir más tensión de ruptura y puede provocar fallas de encendido.

---

### 10. Detonación

¿Qué tipo de elemento utiliza habitualmente el sensor de detonación o knock sensor?

- **A.** Un termistor NTC.
- **B.** Un potenciómetro lineal.
- **C.** Un elemento piezoeléctrico.
- **D.** Un sensor óptico.

**Respuesta correcta: C. Un elemento piezoeléctrico.**

**Explicación:** El elemento piezoeléctrico transforma las vibraciones del motor en señales eléctricas.

---

### 11. Sensor Hall

¿Qué diferencia generalmente a un sensor Hall digital de un captor inductivo pasivo?

- **A.** El Hall solo funciona a altas revoluciones.
- **B.** El Hall requiere alimentación y normalmente entrega una señal digital.
- **C.** El inductivo requiere siempre alimentación de 5 V.
- **D.** El Hall genera exclusivamente tensión alterna senoidal.

**Respuesta correcta: B. El Hall requiere alimentación y normalmente entrega una señal digital.**

**Explicación:** El Hall digital requiere alimentación y suele entregar pulsos cuadrados; el inductivo pasivo genera tensión alterna.

---

### 12. Presión de cilindro

Manteniendo constantes la mezcla y la separación de electrodos, ¿cómo influye generalmente el aumento de presión dentro del cilindro sobre la tensión necesaria para producir la chispa?

- **A.** La reduce proporcionalmente.
- **B.** No tiene influencia.
- **C.** La limita a 12 V.
- **D.** La aumenta.

**Respuesta correcta: D. La aumenta.**

**Explicación:** Una presión mayor suele exigir más tensión de ruptura. Una bobina debilitada puede fallar bajo carga.

---

### 13. Inyección secuencial

¿Qué distingue a la inyección multipunto secuencial?

- **A.** Todos los inyectores se activan simultáneamente.
- **B.** Cada inyector se comanda individualmente y de manera sincronizada con la fase del motor.
- **C.** Solo existe un inyector ubicado antes de la mariposa.
- **D.** Los inyectores funcionan continuamente.

**Respuesta correcta: B. Cada inyector se comanda individualmente y de manera sincronizada con la fase del motor.**

**Explicación:** La ECU identifica la fase de cada cilindro y controla individualmente el momento de inyección.

---

### 14. Ley de Ohm

Un inyector de alta impedancia tiene una resistencia de 12 Ω y recibe 12 V. Despreciando los transitorios inductivos y otras caídas de tensión, ¿cuál sería su corriente en régimen permanente?

- **A.** 1 A.
- **B.** 0,1 A.
- **C.** 12 A.
- **D.** 144 A.

**Respuesta correcta: A. 1 A.**

**Explicación:** I = V/R = 12/12 = 1 A. La inductancia determina la evolución de la corriente durante la activación.

---

### 15. Regulador de presión

Un regulador mantiene 3 bar de presión diferencial entre rampa y múltiple. Si el múltiple está a −0,6 bar respecto de la atmósfera, ¿qué presión debería medir un manómetro en la rampa?

- **A.** 3,6 bar.
- **B.** 3 bar.
- **C.** 0,6 bar.
- **D.** 2,4 bar.

**Respuesta correcta: D. 2,4 bar.**

**Explicación:** Presión de rampa = presión del múltiple + diferencial = −0,6 + 3 = 2,4 bar manométricos.

---

### 16. Inyección directa

En un motor naftero de inyección directa, ¿cómo se obtiene habitualmente la alta presión necesaria para inyectar dentro del cilindro?

- **A.** Exclusivamente mediante el vacío del múltiple.
- **B.** Mediante el regulador de ralentí.
- **C.** Mediante una bomba de alta presión, habitualmente accionada mecánicamente, alimentada por una etapa de baja presión.
- **D.** Mediante el sensor MAP.

**Respuesta correcta: C. Mediante una bomba de alta presión, habitualmente accionada mecánicamente, alimentada por una etapa de baja presión.**

**Explicación:** GDI suele tener una bomba eléctrica de baja presión y otra mecánica de alta presión que alimenta la rampa.

---

### 17. Sensor ECT

Un ECT NTC utiliza una resistencia pull-up interna a 5 V en la ECU. Si se interrumpe el cable del sensor, ¿qué detectará inicialmente la entrada de la ECU?

- **A.** Aproximadamente 0 V.
- **B.** Aproximadamente 5 V, equivalente a una temperatura extremadamente baja o fuera de rango.
- **C.** Una señal alterna de 12 V.
- **D.** Una temperatura extremadamente alta debido a baja resistencia.

**Respuesta correcta: B. Aproximadamente 5 V, equivalente a una temperatura extremadamente baja o fuera de rango.**

**Explicación:** El circuito abierto deja que la resistencia pull-up lleve la señal hacia 5 V. La ECU puede detectar la falla y usar un valor sustituto.

---

### 18. MAP

Con contacto puesto y motor detenido, ¿qué presión debería indicar normalmente el sensor MAP después de que se igualen las presiones?

- **A.** La presión atmosférica del lugar.
- **B.** 0 kPa absolutos.
- **C.** 30 kPa independientemente de la altitud.
- **D.** El doble de la presión atmosférica.

**Respuesta correcta: A. La presión atmosférica del lugar.**

**Explicación:** Sin bombeo del motor, la presión del múltiple se iguala con la ambiental.

---

### 19. Sonda lambda

Una sonda de zirconia de banda estrecha, caliente y funcionando correctamente, indica aproximadamente 0,1 V. ¿Qué corrección debería intentar la ECU en lazo cerrado si persiste esta condición?

- **A.** Reducir el tiempo de inyección.
- **B.** Aumentar la separación entre electrodos.
- **C.** Reducir la tensión de referencia de los sensores.
- **D.** Aumentar el aporte de combustible.

**Respuesta correcta: D. Aumentar el aporte de combustible.**

**Explicación:** La señal baja indica exceso de oxígeno residual; la ECU intenta enriquecer la mezcla.

---

### 20. Mariposa motorizada

¿Por qué una mariposa electrónica suele disponer de dos señales de posición?

- **A.** Para duplicar el caudal de aire.
- **B.** Para medir directamente la presión de combustible.
- **C.** Para comprobar la coherencia de las señales y detectar fallas de seguridad.
- **D.** Para controlar dos inyectores simultáneamente.

**Respuesta correcta: C. Para comprobar la coherencia de las señales y detectar fallas de seguridad.**

**Explicación:** La redundancia permite detectar discrepancias. Las señales pueden tener pendientes diferentes o inversas según el diseño.

---

### 21. Cálculo de carga

En un sistema speed-density sin MAF, ¿qué parámetros utiliza principalmente la ECU para estimar la masa de aire admitida?

- **A.** Únicamente el TPS y la tensión de batería.
- **B.** Presión del múltiple, temperatura del aire, RPM y un modelo de eficiencia volumétrica.
- **C.** Presión de aceite y temperatura del refrigerante exclusivamente.
- **D.** Tensión de la sonda lambda y resistencia de los inyectores.

**Respuesta correcta: B. Presión del múltiple, temperatura del aire, RPM y un modelo de eficiencia volumétrica.**

**Explicación:** El método estima la masa de aire usando presión absoluta, temperatura, régimen y un modelo de llenado.

---

### 22. Desaceleración

Con el motor caliente, la mariposa cerrada y el vehículo desacelerando en cambio a 3000 RPM, ¿qué estrategia puede aplicar la ECU?

- **A.** Cortar temporalmente la inyección de combustible.
- **B.** Mantener todos los inyectores abiertos.
- **C.** Desconectar el sensor CKP.
- **D.** Aumentar al máximo el enriquecimiento.

**Respuesta correcta: A. Cortar temporalmente la inyección de combustible.**

**Explicación:** El corte de inyección en desaceleración reduce consumo y emisiones hasta que se restablecen las condiciones correspondientes.

---

### 23. Fuel trims

Un motor tiene STFT de +25 % en ralentí y de +2 % a 2500 RPM sin carga. ¿Qué falla resulta especialmente compatible con estas mediciones?

- **A.** Un regulador que produce exceso de presión.
- **B.** Un inyector que pierde combustible permanentemente.
- **C.** Una entrada de aire no medido por una fuga de vacío.
- **D.** Una sonda lambda que indica mezcla rica permanentemente.

**Respuesta correcta: C. Una entrada de aire no medido por una fuga de vacío.**

**Explicación:** El aire no medido tiene mayor impacto relativo en ralentí. STFT positivo significa que la ECU agrega combustible.

---

### 24. Multímetro

Durante el funcionamiento de una bomba de combustible medís 2 V entre su terminal negativo y el borne negativo de la batería. ¿Qué indica principalmente?

- **A.** Que la bomba está recibiendo una alimentación perfecta.
- **B.** Que la batería tiene solamente 2 V.
- **C.** Que la presión de combustible es de 2 bar.
- **D.** Que existe una caída de tensión excesiva en el circuito de masa.

**Respuesta correcta: D. Que existe una caída de tensión excesiva en el circuito de masa.**

**Explicación:** Dos voltios en el retorno son excesivos; revisar conexiones, terminales y masa bajo carga.

---

### 25. CKP

Al observar un CKP inductivo asociado a una rueda fónica 60-2, aparece periódicamente un intervalo mayor entre pulsos. ¿Qué representa normalmente?

- **A.** La referencia angular producida por los dos dientes faltantes.
- **B.** Un cortocircuito del inyector.
- **C.** Una pérdida de alimentación de 5 V.
- **D.** Una falla obligatoria del captor.

**Respuesta correcta: A. La referencia angular producida por los dos dientes faltantes.**

**Explicación:** La rueda tiene 60 posiciones nominales y 58 dientes físicos; los faltantes sirven de referencia angular.

---

### 26. Inyectores

Con una lámpara noid verificás que el conector de un inyector recibe pulsos durante el arranque. ¿Qué podés concluir?

- **A.** Que el inyector pulveriza perfectamente.
- **B.** Que existe comando eléctrico detectable, pero todavía no está comprobado el funcionamiento hidráulico del inyector.
- **C.** Que la presión de combustible es necesariamente correcta.
- **D.** Que el cilindro tiene buena compresión.

**Respuesta correcta: B. Que existe comando eléctrico detectable, pero todavía no está comprobado el funcionamiento hidráulico del inyector.**

**Explicación:** La lámpara detecta pulsos, pero no verifica caudal, pulverización, movimiento de aguja ni funcionamiento bajo carga real.

---

### 27. Misfire y lambda

Un cilindro recibe aire y combustible, pero no produce chispa. ¿Por qué la sonda lambda podría indicar una condición pobre?

- **A.** Porque el inyector necesariamente está tapado.
- **B.** Porque la temperatura del refrigerante disminuye.
- **C.** Porque llega oxígeno sin consumir al escape.
- **D.** Porque la bobina modifica la alimentación de la sonda.

**Respuesta correcta: C. Porque llega oxígeno sin consumir al escape.**

**Explicación:** La sonda detecta oxígeno residual, no combustible sin quemar directamente. Un misfire puede enviar oxígeno e hidrocarburos al escape.

---

### 28. Presión residual

Al apagar el motor, la presión de la rampa cae rápidamente. ¿Qué conclusión es técnicamente correcta?

- **A.** La bomba necesariamente está quemada.
- **B.** El MAP está defectuoso.
- **C.** El catalizador está obstruido.
- **D.** Existe una posible pérdida de presión por un inyector, la válvula antirretorno, el regulador u otra fuga; hay que aislar la causa.

**Respuesta correcta: D. Existe una posible pérdida de presión por un inyector, la válvula antirretorno, el regulador u otra fuga; hay que aislar la causa.**

**Explicación:** La prueba detecta una pérdida, pero no identifica por sí sola el componente responsable.

---

### 29. Escáner OBD-II

El escáner registra el código P0302. ¿Qué significa?

- **A.** Falla del sensor de temperatura número 2.
- **B.** Falla de combustión detectada en el cilindro 2.
- **C.** Circuito abierto de la segunda sonda lambda.
- **D.** Falla confirmada de la bobina número 2.

**Respuesta correcta: B. Falla de combustión detectada en el cilindro 2.**

**Explicación:** P0302 indica misfire del cilindro 2; no identifica si la causa es eléctrica, hidráulica o mecánica.

---

### 30. Osciloscopio

En una bobina inductiva con comando por negativo, medís la corriente del primario mediante una pinza amperométrica. ¿Qué comportamiento esperás durante un ciclo normal?

- **A.** La corriente aumenta durante el dwell y cae rápidamente al interrumpirse el comando.
- **B.** La corriente permanece constante durante todo el ciclo.
- **C.** La corriente aumenta únicamente después de producirse la chispa.
- **D.** La corriente tiene siempre forma senoidal y alterna su polaridad.

**Respuesta correcta: A. La corriente aumenta durante el dwell y cae rápidamente al interrumpirse el comando.**

**Explicación:** Durante la carga se observa una rampa de corriente. Al abrirse el transistor cae rápidamente y se induce alta tensión.

---

## Simulacro 3 — Electricidad, encendido, inyección y diagnóstico (20 preguntas)

### 1. Resistencia de bobinados

¿Cómo se comparan normalmente las resistencias eléctricas de los bobinados de una bobina de encendido convencional?

- **A.** El primario tiene mayor resistencia que el secundario.
- **B.** El secundario tiene mayor resistencia que el primario.
- **C.** Ambos tienen aproximadamente la misma resistencia.
- **D.** El secundario tiene resistencia prácticamente nula.

**Respuesta correcta: B. El secundario tiene mayor resistencia que el primario.**

**Explicación:** El secundario tiene muchas espiras de alambre fino, por lo que normalmente presenta una resistencia mucho mayor.

---

### 2. Transistor de potencia

¿Qué función cumple el transistor de potencia en un encendido electrónico inductivo con comando por negativo?

- **A.** Rectificar la tensión del secundario.
- **B.** Regular la resistencia interna de la bujía.
- **C.** Alimentar directamente el secundario con alta tensión.
- **D.** Establecer e interrumpir la corriente del primario.

**Respuesta correcta: D. Establecer e interrumpir la corriente del primario.**

**Explicación:** Actúa como interruptor electrónico y controla la carga y descarga magnética de la bobina.

---

### 3. Platinos y condensador

En un encendido convencional con platinos, ¿cuál es una función principal del condensador conectado en paralelo con ellos?

- **A.** Reducir el arco eléctrico al abrirse los platinos.
- **B.** Mantener constante la corriente primaria después de abrirlos.
- **C.** Limitar la corriente primaria durante todo el dwell.
- **D.** Distribuir la alta tensión entre los cilindros.

**Respuesta correcta: A. Reducir el arco eléctrico al abrirse los platinos.**

**Explicación:** Limita el arco entre contactos y favorece una interrupción rápida de la corriente primaria.

---

### 4. Grado térmico

¿Qué significa que una bujía sea de grado térmico frío?

- **A.** Produce una chispa de menor tensión.
- **B.** Necesita un dwell más corto.
- **C.** Disipa más rápidamente el calor hacia la tapa de cilindros.
- **D.** Tiene necesariamente menor separación entre electrodos.

**Respuesta correcta: C. Disipa más rápidamente el calor hacia la tapa de cilindros.**

**Explicación:** Una bujía fría transfiere más fácilmente el calor y mantiene su extremo de trabajo a menor temperatura.

---

### 5. Intervalo de encendido — ⚠️ Repasar

En un motor de cuatro cilindros y cuatro tiempos, con encendidos uniformemente espaciados, ¿cada cuántos grados de giro del cigüeñal comienza un tiempo de combustión?

- **A.** 90°.
- **B.** 180°.
- **C.** 360°.
- **D.** 720°.

**Respuesta correcta: B. 180°.**

**Explicación:** El ciclo de cada cilindro dura 720°, pero hay cuatro combustiones espaciadas dentro de ese ciclo: 720°/4 = 180°.

> **Tu respuesta anterior:** 720°.

---

### 6. Comando por negativo

En una bobina convencional cuyo primario recibe 12 V y es comandado por negativo, ¿qué tensión debería observarse en el terminal de comando mientras el transistor está conduciendo correctamente?

- **A.** Aproximadamente 0 V.
- **B.** Aproximadamente 12 V.
- **C.** Aproximadamente 300 V.
- **D.** Aproximadamente 5 V.

**Respuesta correcta: A. Aproximadamente 0 V.**

**Explicación:** El transistor conecta el terminal de comando a masa. Al abrirlo aparece un transitorio de alta tensión.

---

### 7. Avance por vacío — ⚠️ Repasar

En un motor con distribuidor y cápsula de avance por vacío convencional, ¿qué suele suceder con el avance por vacío al circular con carga parcial y suficiente depresión?

- **A.** Se elimina completamente el avance.
- **B.** Se modifica el orden de encendido.
- **C.** Se modifica únicamente el dwell.
- **D.** Se añade avance al encendido.

**Respuesta correcta: D. Se añade avance al encendido.**

**Explicación:** A carga parcial, la cápsula suele añadir avance debido a las características de combustión de la mezcla. No modifica el dwell ni el orden de encendido.

> **Tu respuesta anterior:** Se modifica únicamente el dwell.

---

### 8. Inyección monopunto

¿Qué caracteriza a un sistema de inyección monopunto?

- **A.** Un inyector de alta presión por cilindro.
- **B.** Un inyector individual en cada conducto de admisión.
- **C.** Un inyector central que alimenta a los distintos cilindros.
- **D.** Un inyector por cilindro con pulverización continua.

**Respuesta correcta: C. Un inyector central que alimenta a los distintos cilindros.**

**Explicación:** El inyector central suele estar situado en el cuerpo de mariposa.

---

### 9. Compensación por batería

¿Por qué la ECU de inyección suele compensar el tiempo de apertura del inyector según la tensión de batería?

- **A.** Porque la tensión influye en el retardo de actuación electromagnética del inyector.
- **B.** Porque la tensión modifica directamente la densidad del aire.
- **C.** Porque la resistencia del bobinado es proporcional a la tensión aplicada.
- **D.** Porque el ancho de pulso determina la relación de espiras.

**Respuesta correcta: A. Porque la tensión influye en el retardo de actuación electromagnética del inyector.**

**Explicación:** Con menor tensión la corriente aumenta más lentamente y puede demorarse la apertura. La ECU compensa ese retardo.

---

### 10. Cebado de bomba

¿Por qué muchas ECU activan la bomba eléctrica de combustible durante unos segundos al poner el contacto, antes de arrancar?

- **A.** Para medir la compresión de los cilindros.
- **B.** Para calentar directamente los inyectores.
- **C.** Para sincronizar el sensor CMP.
- **D.** Para presurizar el circuito de combustible antes del arranque.

**Respuesta correcta: D. Para presurizar el circuito de combustible antes del arranque.**

**Explicación:** El cebado permite disponer de presión cuando comienza el arranque.

---

### 11. EGR

¿Cuál es la finalidad principal de la válvula EGR en un motor que dispone de este sistema?

- **A.** Reducir los vapores de combustible del tanque.
- **B.** Reducir la formación de NOx mediante la recirculación de gases de escape.
- **C.** Aumentar la presión de la rampa de combustible.
- **D.** Oxidar el monóxido de carbono después de la combustión.

**Respuesta correcta: B. Reducir la formación de NOx mediante la recirculación de gases de escape.**

**Explicación:** La recirculación reduce las temperaturas máximas de combustión y la formación de NOx.

---

### 12. Sonda posterior

En un sistema OBD-II con sondas lambda antes y después del catalizador, ¿cuál es una finalidad principal de la sonda posterior?

- **A.** Determinar el régimen de giro del motor.
- **B.** Medir la presión absoluta de escape.
- **C.** Supervisar la eficiencia del catalizador.
- **D.** Medir directamente la concentración de hidrocarburos.

**Respuesta correcta: C. Supervisar la eficiencia del catalizador.**

**Explicación:** La ECU compara el comportamiento de las sondas para evaluar la capacidad de almacenamiento de oxígeno del catalizador.

---

### 13. Lambda de banda ancha

¿Qué ventaja tiene una sonda lambda de banda ancha respecto de una sonda convencional de banda estrecha?

- **A.** Mide directamente la presión de combustible.
- **B.** Permite determinar la riqueza de mezcla en un rango más amplio de valores lambda.
- **C.** No necesita alcanzar una temperatura de funcionamiento.
- **D.** Mide directamente la cantidad de combustible inyectado.

**Respuesta correcta: B. Permite determinar la riqueza de mezcla en un rango más amplio de valores lambda.**

**Explicación:** La celda de bombeo y su controlador permiten estimar lambda lejos de la estequiometría.

---

### 14. Densidad del aire

En un motor atmosférico con sistema speed-density, si aumenta la temperatura del aire admitido y permanecen constantes la presión, las RPM y el llenado volumétrico, ¿qué sucede con la masa de aire admitida?

- **A.** Aumenta debido a la mayor temperatura.
- **B.** Permanece constante porque no cambian las RPM.
- **C.** Se duplica al aumentar la temperatura.
- **D.** Disminuye debido a la menor densidad del aire.

**Respuesta correcta: D. Disminuye debido a la menor densidad del aire.**

**Explicación:** A igual presión y volumen, el aire más caliente contiene menos masa: ρ = p/(R × T), con T absoluta.

---

### 15. Referencia de 5 V

Tres sensores comparten una referencia de 5 V. Uno presenta un cortocircuito interno entre referencia y masa, y la alimentación común cae casi a 0 V. ¿Qué puede observarse en el diagnóstico?

- **A.** Varios códigos de falla de sensores simultáneamente.
- **B.** Únicamente una falla del sensor cortocircuitado.
- **C.** Una tensión de referencia de 12 V en los restantes sensores.
- **D.** Las señales de los otros sensores permanecen necesariamente normales.

**Respuesta correcta: A. Varios códigos de falla de sensores simultáneamente.**

**Explicación:** Una falla en una alimentación compartida puede afectar simultáneamente a varios sensores.

---

### 16. Relés

En un relé automotor convencional de cuatro terminales, con numeración DIN 30, 85, 86 y 87, ¿qué terminales corresponden a la bobina de accionamiento?

- **A.** 30 y 87.
- **B.** 30 y 85.
- **C.** 85 y 86.
- **D.** 86 y 87.

**Respuesta correcta: C. 85 y 86.**

**Explicación:** 85 y 86 son la bobina. 30 y 87 corresponden al contacto de potencia normalmente abierto.

---

### 17. PWM — ⚠️ Repasar

Una electroválvula recibe una señal PWM de 100 Hz. Cada período permanece activada durante 3 ms. ¿Cuál es su ciclo de trabajo?

- **A.** 3 %.
- **B.** 30 %.
- **C.** 70 %.
- **D.** 33,3 %.

**Respuesta correcta: B. 30 %.**

**Explicación:** T = 1/100 Hz = 10 ms. Duty cycle = tiempo activo / período × 100 = 3/10 × 100 = 30 %. El tiempo inactivo es 7 ms.

> **Tu respuesta anterior:** 33,3 %.

---

### 18. Compresión relativa

Durante una prueba de compresión relativa con pinza amperométrica en el motor de arranque, uno de los picos periódicos de corriente es claramente menor que los restantes. ¿Qué puede indicar?

- **A.** Mayor compresión en ese cilindro.
- **B.** Exceso de presión de combustible en la rampa.
- **C.** Una falla confirmada de la bujía de ese cilindro.
- **D.** Menor compresión relativa en uno de los cilindros.

**Respuesta correcta: D. Menor compresión relativa en uno de los cilindros.**

**Explicación:** Una compresión inferior suele requerir menos esfuerzo del motor de arranque y producir un pico de corriente menor.

---

### 19. STFT negativo — ⚠️ Repasar

Un motor caliente presenta STFT de −24 % tanto en ralentí como a 2500 RPM, en lazo cerrado. ¿Cuál de estas fallas es compatible con esa corrección?

- **A.** Presión de combustible excesiva que enriquece la mezcla.
- **B.** Un filtro de combustible obstruido que reduce el caudal.
- **C.** Una fuga de admisión que introduce aire no medido.
- **D.** Una bomba desgastada que no alcanza la presión requerida.

**Respuesta correcta: A. Presión de combustible excesiva que enriquece la mezcla.**

**Explicación:** STFT negativo significa que la ECU retira combustible. Una presión excesiva puede enriquecer la mezcla. Una bomba débil normalmente produce el efecto contrario: corrección positiva.

> **Tu respuesta anterior:** Una bomba desgastada que no alcanza la presión requerida.

---

### 20. Estrategia de emergencia

¿Por qué una ECU puede permitir que un motor continúe funcionando cuando detecta una falla de determinados sensores no críticos?

- **A.** Porque elimina permanentemente todos los códigos de falla.
- **B.** Porque todos los sensores son eléctricamente intercambiables.
- **C.** Porque utiliza valores sustitutos o estimaciones mediante una estrategia de emergencia.
- **D.** Porque pasa automáticamente a una inyección completamente mecánica.

**Respuesta correcta: C. Porque utiliza valores sustitutos o estimaciones mediante una estrategia de emergencia.**

**Explicación:** Puede mantener un funcionamiento limitado usando valores de reemplazo o estimaciones cuando dispone de información suficiente.

---

## Simulacro 4 — Encendido, inyección, electricidad y diagnóstico (30 preguntas nuevas)

Las primeras cinco preguntas refuerzan los temas de los errores registrados en los simulacros anteriores, mediante ejercicios diferentes. Resultado registrado el 16/12/2026: **21/30 (70 %, nota proporcional 7/10)**. Se marcan las nueve respuestas incorrectas; las restantes 21 fueron correctas según el resultado informado.

### 1. Intervalo de encendido — refuerzo (pregunta global 71)

En un motor de seis cilindros y cuatro tiempos, con encendidos uniformemente espaciados, ¿cuántos grados gira el cigüeñal entre encendidos consecutivos de distintos cilindros?

- **A.** 60°
- **B.** 120°
- **C.** 180°
- **D.** 360°

**Respuesta correcta: B. 120°**

**Explicación:** El ciclo completo abarca 720°. El intervalo entre encendidos es 720° / 6 = 120°.

---

### 2. Avance por vacío — refuerzo (pregunta global 72)

En un distribuidor con avance por vacío convencional, al pasar de carga parcial a plena carga y disminuir considerablemente la depresión de admisión, ¿qué sucede con la contribución del avance por vacío?

- **A.** Aumenta hasta su máximo.
- **B.** Se transforma en dwell.
- **C.** Disminuye o desaparece.
- **D.** Cambia el orden de encendido.

**Respuesta correcta: C. Disminuye o desaparece.**

**Explicación:** Al disminuir la depresión, la cápsula aporta menos avance. El avance total también depende del avance inicial y centrífugo.

---

### 3. PWM — refuerzo (pregunta global 73)

Una válvula recibe PWM de 200 Hz y permanece activada 2 ms por período. ¿Cuál es el duty cycle?

- **A.** 20 %
- **B.** 25 %
- **C.** 50 %
- **D.** 40 %

**Respuesta correcta: D. 40 %**

**Explicación:** T = 1/200 s = 5 ms. Duty = 2/5 × 100 = 40 %.

---

### 4. STFT y LTFT — refuerzo (pregunta global 74)

Con el motor caliente y en lazo cerrado, observás LTFT de +18 % y STFT cercano a 0 %. ¿Qué interpretación es la más adecuada?

- **A.** La ECU aprendió a agregar combustible de forma sostenida.
- **B.** La ECU nunca corrigió la mezcla.
- **C.** La ECU aprendió a retirar combustible.
- **D.** El STFT en cero demuestra que no existe ninguna falla.

**Respuesta correcta: A. La ECU aprendió a agregar combustible de forma sostenida.**

**Explicación:** LTFT positivo representa una corrección aprendida de enriquecimiento. Un STFT cercano a cero puede significar que la adaptación de largo plazo ya compensa la desviación.

---

### 5. Diagnóstico de mezcla rica — refuerzo (pregunta global 75) — ⚠️ Repasar

En ralentí caliente, la ECU ordena cerrar la purga EVAP, pero la válvula deja pasar vapores abundantes de combustible hacia la admisión. ¿Qué tendencia de STFT sería esperable si la mezcla se enriquece?

- **A.** Positiva, porque la ECU agrega combustible.
- **B.** Negativa, porque la ECU reduce combustible.
- **C.** Siempre cero, porque la purga no afecta la mezcla.
- **D.** Positiva, porque aumenta la presión de la rampa.

**Respuesta correcta: B. Negativa, porque la ECU reduce combustible.**

**Explicación:** Los vapores aportan combustible adicional. Si la realimentación detecta mezcla rica, la ECU reduce el aporte de los inyectores mediante una corrección negativa.

> **Tu respuesta (incorrecta):** Positiva, porque aumenta la presión de la rampa.
>
> **Respuesta esperada:** Negativa, porque la ECU reduce combustible.
>
> **Clave de repaso:** La purga EVAP aporta vapor de combustible a la admisión, no aumenta por sí misma la presión de rampa. Si la mezcla resulta rica, la ECU acorta el aporte de los inyectores: STFT negativo.


---

### 6. Encendido — lámpara estroboscópica (pregunta global 76)

¿Qué permite comprobar una lámpara estroboscópica convencional, utilizando las marcas de referencia del cigüeñal?

- **A.** La resistencia del secundario.
- **B.** El caudal del inyector.
- **C.** El avance de encendido respecto del PMS.
- **D.** La presión máxima de compresión.

**Respuesta correcta: C. El avance de encendido respecto del PMS.**

**Explicación:** Los destellos sincronizados con la chispa hacen que las marcas parezcan inmóviles y permiten observar el ángulo de encendido respecto del PMS.

---

### 7. Encendido — avance centrífugo (pregunta global 77)

¿Qué variable acciona directamente el mecanismo de avance centrífugo de un distribuidor mecánico?

- **A.** La temperatura del refrigerante.
- **B.** La presión de combustible.
- **C.** La tensión de batería.
- **D.** El régimen de giro del distribuidor.

**Respuesta correcta: D. El régimen de giro del distribuidor.**

**Explicación:** Las masas centrífugas se desplazan al aumentar la velocidad de giro y modifican el avance según el diseño de resortes y topes.

---

### 8. Encendido — CDI (pregunta global 78)

En un sistema CDI (encendido por descarga capacitiva), ¿dónde se almacena principalmente la energía antes de disparar la chispa?

- **A.** En un condensador cargado.
- **B.** En el campo magnético del primario durante un dwell prolongado.
- **C.** En la resistencia de la bujía.
- **D.** En el captor de posición.

**Respuesta correcta: A. En un condensador cargado.**

**Explicación:** El CDI carga un condensador y lo descarga a través del primario de una bobina de encendido para generar alta tensión.

---

### 9. Encendido — bujía resistiva (pregunta global 79) — ⚠️ Repasar

¿Cuál es la finalidad principal de la resistencia incorporada en muchas bujías de encendido?

- **A.** Aumentar la compresión del cilindro.
- **B.** Regular el grado térmico de la bujía.
- **C.** Reducir interferencias electromagnéticas generadas por la chispa.
- **D.** Modificar el avance mecánico.

**Respuesta correcta: C. Reducir interferencias electromagnéticas generadas por la chispa.**

**Explicación:** La resistencia amortigua oscilaciones de alta frecuencia y reduce interferencias radioeléctricas que pueden afectar equipos electrónicos.

> **Tu respuesta (incorrecta):** Regular el grado térmico de la bujía.
>
> **Respuesta esperada:** Reducir interferencias electromagnéticas generadas por la chispa.
>
> **Clave de repaso:** La resistencia suprime interferencias eléctricas; el grado térmico depende de la capacidad de transferir calor a la tapa de cilindros.


---

### 10. Encendido — aislamiento (pregunta global 80) — ⚠️ Repasar

Un motor presenta fallas de encendido en días húmedos. Se observan marcas carbonizadas en el exterior del aislador de una bujía. ¿Qué hipótesis es especialmente compatible?

- **A.** Un inyector con caudal reducido.
- **B.** Una fuga de alta tensión por la superficie del aislador.
- **C.** Un avance centrífugo excesivo.
- **D.** Una presión de combustible demasiado baja.

**Respuesta correcta: B. Una fuga de alta tensión por la superficie del aislador.**

**Explicación:** Las marcas carbonizadas pueden indicar caminos conductores superficiales por donde escapa la alta tensión, en lugar de producirse la chispa entre electrodos.

> **Tu respuesta (incorrecta):** Una presión de combustible demasiado baja.
>
> **Respuesta esperada:** Una fuga de alta tensión por la superficie del aislador.
>
> **Clave de repaso:** Humedad y rastros de carbón sobre el aislador apuntan a una fuga eléctrica superficial. No son evidencia de baja presión de combustible.


---

### 11. Encendido — tiempo entre chispas (pregunta global 81) — ⚠️ Repasar

Un motor de cuatro tiempos gira a 3000 RPM y utiliza una bobina COP por cilindro, con una chispa por ciclo. ¿Cada cuánto se produce una chispa en la misma bobina?

- **A.** 10 ms
- **B.** 20 ms
- **C.** 30 ms
- **D.** 40 ms

**Respuesta correcta: D. 40 ms**

**Explicación:** 3000 RPM = 50 vueltas/s. Cada vuelta dura 20 ms y cada ciclo de cuatro tiempos dura dos vueltas: 40 ms.

> **Tu respuesta (incorrecta):** 30 ms
>
> **Respuesta esperada:** 40 ms
>
> **Clave de repaso:** 3000 RPM / 60 = 50 vueltas/s. Una vuelta dura 20 ms; una COP con una chispa cada dos vueltas dispara cada 40 ms.


---

### 12. Encendido — circuito primario (pregunta global 82)

Con alimentación correcta y transistor apagado, después de finalizar el transitorio de la chispa, ¿qué tensión esperás en el terminal de comando por negativo de un primario continuo conectado a +12 V?

- **A.** Aproximadamente 12 V.
- **B.** Aproximadamente 0 V.
- **C.** Aproximadamente −12 V.
- **D.** Aproximadamente 5 V.

**Respuesta correcta: A. Aproximadamente 12 V.**

**Explicación:** Al abrirse el transistor no circula corriente sostenida por el primario, por lo que el terminal de comando queda aproximadamente al potencial de alimentación.

---

### 13. Inyección — peak and hold (pregunta global 83)

¿Por qué algunos inyectores de baja impedancia utilizan una etapa de comando peak and hold?

- **A.** Para mantener la corriente máxima durante toda la apertura.
- **B.** Para invertir la polaridad al cerrar el inyector.
- **C.** Para aplicar una corriente inicial alta y reducirla durante el mantenimiento.
- **D.** Para eliminar la necesidad de un transistor de potencia.

**Respuesta correcta: C. Para aplicar una corriente inicial alta y reducirla durante el mantenimiento.**

**Explicación:** Una corriente inicial elevada acelera la apertura; una corriente menor mantiene la aguja abierta y limita el calentamiento.

---

### 14. Inyección — balance de inyectores (pregunta global 84) — ⚠️ Repasar

En una prueba de balance, se activan individualmente los inyectores con el mismo pulso y la misma presión inicial. Uno produce una caída de presión notablemente menor. ¿Qué sugiere?

- **A.** Que ese inyector entrega más combustible.
- **B.** Que ese inyector podría entregar menos combustible.
- **C.** Que la presión inicial necesariamente era excesiva.
- **D.** Que la bobina de encendido de ese cilindro está defectuosa.

**Respuesta correcta: B. Que ese inyector podría entregar menos combustible.**

**Explicación:** Bajo condiciones equivalentes, una caída menor de presión sugiere un volumen de combustible descargado menor. Hay que confirmar la causa eléctrica o hidráulica.

> **Tu respuesta (incorrecta):** Que la bobina de encendido de ese cilindro está defectuosa.
>
> **Respuesta esperada:** Que ese inyector podría entregar menos combustible.
>
> **Clave de repaso:** En un balance con iguales condiciones iniciales, una caída de presión menor sugiere menor volumen descargado por el inyector. No prueba una falla de encendido.


---

### 15. Inyección — tiempo efectivo (pregunta global 85)

En un modelo simplificado, la ECU ordena 4 ms de pulso de inyección y el tiempo muerto equivalente es 0,8 ms. ¿Cuál es el tiempo efectivo de dosificación?

- **A.** 0,8 ms
- **B.** 4,8 ms
- **C.** 4 ms
- **D.** 3,2 ms

**Respuesta correcta: D. 3,2 ms**

**Explicación:** En el modelo indicado, tiempo efectivo = 4 − 0,8 = 3,2 ms.

---

### 16. Inyección — seguridad de la bomba (pregunta global 86)

En un sistema convencional con relé de bomba controlado por ECU, ¿qué suele ocurrir si el motor se detiene inesperadamente, el contacto sigue puesto y se pierde la señal de régimen?

- **A.** La ECU interrumpe la alimentación de la bomba tras detectar la detención.
- **B.** La ECU deja la bomba funcionando indefinidamente.
- **C.** La ECU eleva la presión de combustible al máximo.
- **D.** La ECU invierte el sentido de giro de la bomba.

**Respuesta correcta: A. La ECU interrumpe la alimentación de la bomba tras detectar la detención.**

**Explicación:** La ECU suele desactivar la bomba cuando no detecta giro, para evitar seguir suministrando combustible con el motor detenido.

---

### 17. Inyección — lambda (pregunta global 87) — ⚠️ Repasar

Para una nafta cuya relación estequiométrica es 14,7:1, un motor funciona con una relación aire/combustible de 12,5:1. ¿Qué valor aproximado tiene lambda?

- **A.** 1,18
- **B.** 1,00
- **C.** 0,85
- **D.** 0,50

**Respuesta correcta: C. 0,85**

**Explicación:** Lambda = AFR real / AFR estequiométrica = 12,5 / 14,7 ≈ 0,85. Es una mezcla rica.

> **Tu respuesta (incorrecta):** 1,18
>
> **Respuesta esperada:** 0,85
>
> **Clave de repaso:** Lambda = AFR real / AFR estequiométrica = 12,5 / 14,7 ≈ 0,85. No invertir el cociente; lambda menor que 1 indica mezcla rica.


---

### 18. Inyección — arranque en frío (pregunta global 88)

¿Por qué un motor naftero de inyección indirecta suele necesitar enriquecimiento adicional durante el arranque en frío?

- **A.** Porque aumenta la tensión de batería durante el arranque.
- **B.** Porque parte del combustible se condensa en superficies frías y se vaporiza con dificultad.
- **C.** Porque la presión atmosférica disminuye automáticamente.
- **D.** Porque el catalizador ya está a su temperatura de trabajo.

**Respuesta correcta: B. Porque parte del combustible se condensa en superficies frías y se vaporiza con dificultad.**

**Explicación:** Con paredes frías, una parte del combustible queda como película líquida y se reduce la fracción disponible para formar una mezcla inflamable.

---

### 19. Sensores — sensor IAT (pregunta global 89)

¿Qué variable mide el sensor IAT?

- **A.** La temperatura del refrigerante.
- **B.** La temperatura del aceite.
- **C.** La temperatura de los gases de escape.
- **D.** La temperatura del aire de admisión.

**Respuesta correcta: D. La temperatura del aire de admisión.**

**Explicación:** IAT significa Intake Air Temperature. Ayuda a estimar la densidad del aire y a ajustar la dosificación y otras estrategias.

---

### 20. Sensores — frecuencia CKP (pregunta global 90) — ⚠️ Repasar

Un CKP detecta una rueda con 36 dientes equiespaciados, sin dientes faltantes, que gira a 1000 RPM. Si genera un pulso por diente, ¿cuál es la frecuencia de pulsos?

- **A.** 600 Hz
- **B.** 360 Hz
- **C.** 60 Hz
- **D.** 1000 Hz

**Respuesta correcta: A. 600 Hz**

**Explicación:** 1000 RPM / 60 = 16,67 vueltas/s. Multiplicado por 36 dientes por vuelta da 600 pulsos/s.

> **Tu respuesta (incorrecta):** 360 Hz
>
> **Respuesta esperada:** 600 Hz
>
> **Clave de repaso:** 1000 RPM / 60 × 36 pulsos/vuelta = 600 Hz. Convertir siempre RPM a vueltas por segundo antes de multiplicar.


---

### 21. Sensores — falla de CMP (pregunta global 91)

En un motor con inyección secuencial, el CKP funciona correctamente pero se pierde la señal CMP. ¿Qué afirmación es válida en términos generales?

- **A.** El motor necesariamente pierde toda señal de RPM.
- **B.** La ECU puede perder la identificación directa de fase y aplicar una estrategia alternativa, según el diseño.
- **C.** La ECU siempre puede identificar la fase exacta únicamente contando dientes del CKP.
- **D.** El motor necesariamente aumenta la presión de combustible.

**Respuesta correcta: B. La ECU puede perder la identificación directa de fase y aplicar una estrategia alternativa, según el diseño.**

**Explicación:** El CKP aporta régimen y posición angular; el CMP identifica fase. Algunas ECU permiten arranque o funcionamiento degradado, pero depende de la estrategia.

---

### 22. Sensores — masa de referencia (pregunta global 92) — ⚠️ Repasar

Un sensor entrega una señal de 2,0 V respecto de su propia masa. Debido a una falla, esa masa está 0,5 V por encima de la masa de referencia de la entrada de la ECU. ¿Qué tensión recibe la ECU respecto de su referencia?

- **A.** 1,5 V
- **B.** 2,0 V
- **C.** 2,5 V
- **D.** 0,5 V

**Respuesta correcta: C. 2,5 V**

**Explicación:** La ECU mide la suma del potencial de la masa desplazada y la salida relativa a esa masa: 0,5 + 2,0 = 2,5 V.

> **Tu respuesta (incorrecta):** 1,5 V
>
> **Respuesta esperada:** 2,5 V
>
> **Clave de repaso:** La señal se encuentra 2,0 V por encima de la masa local, que a su vez está 0,5 V por encima de la masa ECU: 2,0 + 0,5 = 2,5 V.


---

### 23. Emisiones — monóxido de carbono (pregunta global 93)

En un analizador de gases colocado antes del catalizador, ¿qué tendencia del CO se asocia típicamente con una mezcla excesivamente rica, sin otras fallas?

- **A.** Disminuye siempre hasta cero.
- **B.** Permanece constante.
- **C.** Se convierte directamente en NOx.
- **D.** Aumenta por combustión incompleta debido a la falta relativa de oxígeno.

**Respuesta correcta: D. Aumenta por combustión incompleta debido a la falta relativa de oxígeno.**

**Explicación:** Con mezcla rica hay menos oxígeno disponible para oxidar completamente el carbono a CO₂, favoreciendo la formación de CO.

---

### 24. Emisiones — misfire (pregunta global 94)

¿Por qué una falla de encendido severa y persistente puede dañar el catalizador?

- **A.** Porque el combustible sin quemar puede oxidarse dentro del catalizador y sobrecalentarlo.
- **B.** Porque disminuye la tensión nominal de la batería.
- **C.** Porque incrementa el grado térmico de las bujías.
- **D.** Porque bloquea el relé principal de forma directa.

**Respuesta correcta: A. Porque el combustible sin quemar puede oxidarse dentro del catalizador y sobrecalentarlo.**

**Explicación:** El combustible y oxígeno que llegan al catalizador pueden reaccionar allí y elevar excesivamente su temperatura.

---

### 25. OBD-II — freeze frame (pregunta global 95)

¿Qué contiene normalmente un registro freeze frame asociado a un código de falla OBD-II?

- **A.** La totalidad de las señales del osciloscopio de cada sensor.
- **B.** La identificación exacta de la pieza que debe cambiarse.
- **C.** Una captura de parámetros de funcionamiento del motor cuando se registró la falla.
- **D.** El historial completo de reparaciones del vehículo.

**Respuesta correcta: C. Una captura de parámetros de funcionamiento del motor cuando se registró la falla.**

**Explicación:** El freeze frame conserva parámetros como RPM, carga y temperatura disponibles en el momento de registro de la falla, útiles para reproducir las condiciones.

---

### 26. Electricidad — caída de tensión (pregunta global 96)

Con una bomba funcionando, la batería mide 13,8 V y el terminal positivo de la bomba mide 11,0 V respecto del mismo borne negativo. ¿Qué caída existe en el circuito positivo?

- **A.** 1,8 V
- **B.** 2,8 V
- **C.** 11,0 V
- **D.** 13,8 V

**Respuesta correcta: B. 2,8 V**

**Explicación:** La diferencia entre ambos puntos del circuito positivo es 13,8 − 11,0 = 2,8 V, una caída considerable que debe investigarse bajo carga.

---

### 27. Electricidad — relé inversor (pregunta global 97) — ⚠️ Repasar

En un relé inversor automotor de cinco terminales con contacto 87a, ¿qué terminal está conectado al 30 mientras la bobina permanece desenergizada?

- **A.** 85
- **B.** 86
- **C.** 87
- **D.** 87a

**Respuesta correcta: D. 87a**

**Explicación:** El 87a es el contacto normalmente cerrado; el 87 es el normalmente abierto.

> **Tu respuesta (incorrecta):** 86
>
> **Respuesta esperada:** 87a
>
> **Clave de repaso:** 85 y 86 son los terminales de bobina. El 30 es común; 87a es normalmente cerrado y 87 normalmente abierto.


---

### 28. Electricidad — fusible (pregunta global 98)

¿Cuál es la función principal de un fusible en el circuito de alimentación de la ECU?

- **A.** Proteger el circuito y el cableado frente a sobrecorrientes.
- **B.** Mantener exactamente 12 V en todo momento.
- **C.** Eliminar los transitorios inductivos de cada actuador.
- **D.** Limitar la corriente a un valor fijo durante el funcionamiento normal.

**Respuesta correcta: A. Proteger el circuito y el cableado frente a sobrecorrientes.**

**Explicación:** El fusible interrumpe el circuito cuando la sobrecorriente persiste según su característica tiempo-corriente y ayuda a evitar daños térmicos.

---

### 29. Diagnóstico — alimentación bajo carga (pregunta global 99)

Un conector de bomba desconectado mide 12 V con un multímetro. Al conectar la bomba, la tensión cae a 4 V. ¿Qué medición sería especialmente útil para determinar dónde se pierde tensión?

- **A.** Resistencia del sensor lambda con el motor caliente.
- **B.** Frecuencia del CKP con el motor detenido.
- **C.** Caídas de tensión en alimentación positiva y masa con la bomba conectada y activada.
- **D.** Resistencia del secundario de la bobina de encendido.

**Respuesta correcta: C. Caídas de tensión en alimentación positiva y masa con la bomba conectada y activada.**

**Explicación:** Un multímetro de alta impedancia puede mostrar tensión normal sin carga aunque exista resistencia en el circuito. Las mediciones bajo carga permiten localizar la caída.

---

### 30. Diagnóstico — comparación entre cilindros (pregunta global 100)

Un motor COP registra P0303. Intercambiás la bobina del cilindro 3 con la del 1, borrás los códigos y reproducís la falla. Ahora registra P0301. ¿Cuál es la hipótesis mejor respaldada?

- **A.** La compresión del cilindro 3 es baja.
- **B.** La bobina trasladada al cilindro 1 es sospechosa de provocar la falla.
- **C.** La presión general de combustible es insuficiente.
- **D.** El sensor MAP está fuera de calibración.

**Respuesta correcta: B. La bobina trasladada al cilindro 1 es sospechosa de provocar la falla.**

**Explicación:** La falla siguió al componente intercambiado. Esto aporta evidencia fuerte contra esa bobina o su conjunto, aunque conviene confirmar el diagnóstico y las conexiones.

---

## Simulacro 5 — Siglas, sensores y mezcla (20 preguntas)

### 1. STFT (pregunta global 101) — ⚠️ Repasar

¿Qué significa STFT?

- **A.** Spark Timing Fuel Trim
- **B.** Short Term Fuel Trim
- **C.** Secondary Throttle Flow Test
- **D.** Sensor Temperature Fuel Table

**Respuesta correcta: B. Short Term Fuel Trim**

**Explicación:** Short Term Fuel Trim: corrección de combustible a corto plazo. Representa el ajuste inmediato que realiza la ECU.

> **Tu respuesta (incorrecta):** A. Spark Timing Fuel Trim
>
> **Respuesta esperada:** B. Short Term Fuel Trim

---

### 2. LTFT (pregunta global 102)

¿Qué significa LTFT?

- **A.** Long Term Fuel Trim
- **B.** Low Tension Fuel Test
- **C.** Lambda Temperature Feedback Track
- **D.** Linear Throttle Flow Test

**Respuesta correcta: A. Long Term Fuel Trim**

**Explicación:** Long Term Fuel Trim: corrección de combustible a largo plazo. Es una adaptación aprendida por la ECU.

> **Tu respuesta (correcta):** A. Long Term Fuel Trim

---

### 3. Corrección positiva (pregunta global 103)

Si el escáner muestra STFT = +18 %, ¿qué está haciendo la ECU?

- **A.** Quitando combustible porque detecta mezcla rica.
- **B.** Adelantando el encendido.
- **C.** Reduciendo la presión de la rampa.
- **D.** Agregando combustible porque detecta una tendencia pobre.

**Respuesta correcta: D. Agregando combustible porque detecta una tendencia pobre.**

**Explicación:** STFT positivo significa que la ECU agrega combustible respecto de la dosificación base.

> **Tu respuesta (correcta):** D. Agregando combustible porque detecta una tendencia pobre.

---

### 4. Corrección negativa (pregunta global 104) — ⚠️ Repasar

Si el escáner muestra LTFT = −12 % de manera sostenida, ¿qué indica?

- **A.** Que la ECU aprendió a corregir una tendencia pobre.
- **B.** Que el CKP está fuera de fase.
- **C.** Que la ECU aprendió a corregir una tendencia rica.
- **D.** Que el ECT está necesariamente en circuito abierto.

**Respuesta correcta: C. Que la ECU aprendió a corregir una tendencia rica.**

**Explicación:** LTFT negativo significa que la ECU aprendió a retirar combustible para compensar una tendencia rica.

> **Tu respuesta (incorrecta):** A. Que la ECU aprendió a corregir una tendencia pobre.
>
> **Respuesta esperada:** C. Que la ECU aprendió a corregir una tendencia rica.

---

### 5. AFR (pregunta global 105) — ⚠️ Repasar

¿Qué significa AFR?

- **A.** Air Fuel Ratio
- **B.** Automatic Fuel Regulation
- **C.** Air Flow Regulator
- **D.** Advanced Fuel Response

**Respuesta correcta: A. Air Fuel Ratio**

**Explicación:** Air Fuel Ratio: relación entre la masa de aire y la masa de combustible.

> **Tu respuesta (incorrecta):** B. Automatic Fuel Regulation
>
> **Respuesta esperada:** A. Air Fuel Ratio

---

### 6. Estequiometría (pregunta global 106)

¿Cuál es aproximadamente la relación aire-combustible estequiométrica de la nafta convencional sin etanol?

- **A.** 10,5:1
- **B.** 12:1
- **C.** 14,7:1
- **D.** 18:1

**Respuesta correcta: C. 14,7:1**

**Explicación:** La relación es aproximadamente 14,7 gramos de aire por cada gramo de combustible. En esta condición lambda = 1.

> **Tu respuesta (correcta):** C. 14,7:1

---

### 7. CKP (pregunta global 107)

¿Qué significa CKP?

- **A.** Camshaft Knock Parameter
- **B.** Crankshaft Position
- **C.** Control Key Pulse
- **D.** Current Key Position

**Respuesta correcta: B. Crankshaft Position**

**Explicación:** Crankshaft Position: sensor de posición del cigüeñal. Permite conocer la posición angular y el régimen del motor.

> **Tu respuesta (correcta):** B. Crankshaft Position

---

### 8. CMP (pregunta global 108)

¿Qué significa CMP?

- **A.** Combustion Mixture Pressure
- **B.** Coil Magnetic Pulse
- **C.** Cylinder Management Processor
- **D.** Camshaft Position

**Respuesta correcta: D. Camshaft Position**

**Explicación:** Camshaft Position: sensor de posición del árbol de levas. Permite identificar la fase del ciclo de cuatro tiempos.

> **Tu respuesta (correcta):** D. Camshaft Position

---

### 9. TPS (pregunta global 109)

¿Qué significa TPS?

- **A.** Throttle Position Sensor
- **B.** Temperature Pressure Sensor
- **C.** Transmission Pulse Switch
- **D.** Timing Power System

**Respuesta correcta: A. Throttle Position Sensor**

**Explicación:** Throttle Position Sensor: sensor de posición de la mariposa de admisión.

> **Tu respuesta (correcta):** A. Throttle Position Sensor

---

### 10. MAP (pregunta global 110)

¿Qué significa MAP?

- **A.** Manual Air Pulse
- **B.** Main Actuator Position
- **C.** Manifold Absolute Pressure
- **D.** Measured Air Power

**Respuesta correcta: C. Manifold Absolute Pressure**

**Explicación:** Manifold Absolute Pressure: presión absoluta del múltiple de admisión. No debe confundirse con la presión relativa o depresión.

> **Tu respuesta (correcta):** C. Manifold Absolute Pressure

---

### 11. MAF (pregunta global 111)

¿Qué significa MAF?

- **A.** Mechanical Air Feedback
- **B.** Mass Air Flow
- **C.** Motor Air Function
- **D.** Main Actuator Frequency

**Respuesta correcta: B. Mass Air Flow**

**Explicación:** Mass Air Flow: caudal másico de aire admitido por el motor. Habitualmente se expresa en g/s.

> **Tu respuesta (correcta):** B. Mass Air Flow

---

### 12. IAT (pregunta global 112)

¿Qué significa IAT?

- **A.** Injector Activation Time
- **B.** Idle Air Transfer
- **C.** Internal Air Test
- **D.** Intake Air Temperature

**Respuesta correcta: D. Intake Air Temperature**

**Explicación:** Intake Air Temperature: temperatura del aire de admisión. Permite estimar su densidad.

> **Tu respuesta (correcta):** D. Intake Air Temperature

---

### 13. ECT (pregunta global 113)

¿Qué significa ECT?

- **A.** Engine Coolant Temperature
- **B.** Electronic Control Timing
- **C.** Exhaust Catalyst Temperature
- **D.** Engine Coil Trigger

**Respuesta correcta: A. Engine Coolant Temperature**

**Explicación:** Engine Coolant Temperature: temperatura del líquido refrigerante del motor.

> **Tu respuesta (correcta):** A. Engine Coolant Temperature

---

### 14. Tensión de sonda lambda (pregunta global 114)

Una sonda lambda de zirconia de banda estrecha, caliente y funcionando correctamente, entrega 100 mV. ¿Qué condición indica normalmente?

- **A.** Mezcla rica.
- **B.** Mezcla estequiométrica.
- **C.** Mezcla pobre.
- **D.** Mezcla con lambda = 0,1.

**Respuesta correcta: C. Mezcla pobre.**

**Explicación:** 100 mV = 0,1 V: indica una condición pobre. La tensión eléctrica de la sonda y el factor lambda son magnitudes diferentes.

> **Tu respuesta (correcta):** C. Mezcla pobre.

---

### 15. Sonda en lazo cerrado (pregunta global 115)

Si la sonda lambda anterior al catalizador, de banda estrecha, oscila entre 100 mV y 900 mV con el motor caliente en lazo cerrado, ¿qué suele indicar?

- **A.** Sonda en cortocircuito a masa.
- **B.** Funcionamiento normal del control de mezcla.
- **C.** Falla total del catalizador.
- **D.** Inyector completamente obstruido.

**Respuesta correcta: B. Funcionamiento normal del control de mezcla.**

**Explicación:** La ECU corrige continuamente la dosificación alrededor de lambda = 1. La sonda oscila entre indicaciones de mezcla rica y pobre, cruzando aproximadamente los 450 mV.

> **Tu respuesta (correcta):** B. Funcionamiento normal del control de mezcla.

---

### 16. OBD (pregunta global 116)

¿Qué significa OBD?

- **A.** Output Battery Distribution
- **B.** Open Bus Drive
- **C.** Operational Brake Detection
- **D.** On-Board Diagnostics

**Respuesta correcta: D. On-Board Diagnostics**

**Explicación:** On-Board Diagnostics: sistema de diagnóstico a bordo. Permite consultar códigos de falla, parámetros y monitores mediante un escáner.

> **Tu respuesta (correcta):** D. On-Board Diagnostics

---

### 17. PWM (pregunta global 117)

¿Qué significa PWM?

- **A.** Pulse Width Modulation
- **B.** Power Wave Measurement
- **C.** Primary Winding Monitor
- **D.** Pulse Wire Mapping

**Respuesta correcta: A. Pulse Width Modulation**

**Explicación:** Pulse Width Modulation: modulación por ancho de pulso. Permite controlar el tiempo relativo de activación de un actuador.

> **Tu respuesta (correcta):** A. Pulse Width Modulation

---

### 18. Duty cycle (pregunta global 118)

En una electroválvula comandada por PWM activo en alto, manteniendo constante la frecuencia, ¿qué aumenta al incrementar el duty cycle?

- **A.** La resistencia del bobinado.
- **B.** La cantidad de espiras.
- **C.** El tiempo de activación por período.
- **D.** La tensión de batería.

**Respuesta correcta: C. El tiempo de activación por período.**

**Explicación:** El ciclo de trabajo es la relación entre el tiempo activo y el período total, expresada en porcentaje.

> **Tu respuesta (correcta):** C. El tiempo de activación por período.

---

### 19. COP (pregunta global 119)

¿Qué significa COP en encendido electrónico?

- **A.** Controlled Output Pulse
- **B.** Coil On Plug
- **C.** Current Output Processor
- **D.** Crank Output Phase

**Respuesta correcta: B. Coil On Plug**

**Explicación:** Coil On Plug: bobina montada directamente sobre la bujía.

> **Tu respuesta (correcta):** B. Coil On Plug

---

### 20. Diagnóstico de mezcla pobre (pregunta global 120) — ⚠️ Repasar

En un motor caliente en lazo cerrado, una entrada de aire no medido provoca una tendencia pobre. ¿Qué respuesta se espera inicialmente de la ECU?

- **A.** STFT negativo.
- **B.** LTFT muy negativo de inmediato.
- **C.** Tensión alta permanente en una sonda angosta.
- **D.** STFT positivo.

**Respuesta correcta: D. STFT positivo.**

**Explicación:** La ECU agrega combustible para compensar la entrada de aire no medido. Mezcla pobre: lambda mayor que 1, tensión baja en la sonda angosta y corrección positiva.

> **Tu respuesta (incorrecta):** A. STFT negativo.
>
> **Respuesta esperada:** D. STFT positivo.

---

## Simulacro 6 — Electricidad, inyección y encendido electrónico (30 preguntas)

Resultado: **27/30 (90 %, nota proporcional 9/10)**. Se registran todas las respuestas seleccionadas.

### 1. Corrección de combustible (pregunta global 121)

Una sonda lambda angosta, caliente y funcionando correctamente, indica 850 mV de forma sostenida. ¿Qué corrección inmediata debería intentar la ECU en lazo cerrado?

- **A.** STFT positivo.
- **B.** STFT negativo.
- **C.** Aumento del avance de encendido.
- **D.** Aumento de presión de combustible.

**Respuesta correcta: B. STFT negativo.**

**Explicación:** 850 mV indica una tendencia rica. La ECU intenta retirar combustible: STFT negativo.

> **Tu respuesta (correcta):** B. STFT negativo.

---

### 2. Siglas — DTC (pregunta global 122)

¿Qué significa DTC?

- **A.** Digital Timing Control
- **B.** Direct Throttle Command
- **C.** Diagnostic Trouble Code
- **D.** Dynamic Temperature Compensation

**Respuesta correcta: C. Diagnostic Trouble Code**

**Explicación:** Diagnostic Trouble Code: código de falla registrado por una unidad de control.

> **Tu respuesta (correcta):** C. Diagnostic Trouble Code

---

### 3. Relé automotor (pregunta global 123)

En un relé inversor convencional de cinco patas, ¿entre qué terminales debe existir continuidad con la bobina desenergizada, considerando únicamente los contactos de potencia?

- **A.** 30 y 87a
- **B.** 30 y 87
- **C.** 85 y 87
- **D.** 86 y 30

**Respuesta correcta: A. 30 y 87a**

**Explicación:** El 87a es el contacto normalmente cerrado. El 30 es el común y el 87 es el normalmente abierto.

> **Tu respuesta (correcta):** A. 30 y 87a

---

### 4. Encendido (pregunta global 124)

¿Qué característica constructiva permite que el secundario de una bobina de encendido genere una tensión mucho mayor que la inducida en el primario?

- **A.** Su alambre es más grueso.
- **B.** Tiene menor resistencia eléctrica.
- **C.** Recibe directamente 12 V.
- **D.** Tiene una cantidad de espiras considerablemente mayor.

**Respuesta correcta: D. Tiene una cantidad de espiras considerablemente mayor.**

**Explicación:** La tensión inducida depende del número de espiras y de la variación del flujo magnético.

> **Tu respuesta (correcta):** D. Tiene una cantidad de espiras considerablemente mayor.

---

### 5. AFR y lambda (pregunta global 125)

Para una nafta con AFR estequiométrico de 14,7:1, el motor funciona con una relación aire-combustible de 16,2:1. ¿Qué condición existe?

- **A.** Lambda aproximadamente 0,91: mezcla rica.
- **B.** Lambda aproximadamente 1,10: mezcla pobre.
- **C.** Lambda aproximadamente 1,10: mezcla rica.
- **D.** Lambda igual a 1: mezcla estequiométrica.

**Respuesta correcta: B. Lambda aproximadamente 1,10: mezcla pobre.**

**Explicación:** Lambda = AFR real / AFR estequiométrico = 16,2 / 14,7 ≈ 1,10. Hay exceso relativo de aire.

> **Tu respuesta (correcta):** B. Lambda aproximadamente 1,10: mezcla pobre.

---

### 6. Siglas — ECU (pregunta global 126)

¿Qué significa ECU?

- **A.** Electronic Control Unit
- **B.** Electric Current Utility
- **C.** Engine Combustion Update
- **D.** Exhaust Control Universal

**Respuesta correcta: A. Electronic Control Unit**

**Explicación:** Electronic Control Unit: unidad de control electrónica. En este contexto administra el funcionamiento del motor.

> **Tu respuesta (correcta):** A. Electronic Control Unit

---

### 7. Frecuencia CKP (pregunta global 127)

Una rueda fónica de 48 dientes, sin dientes faltantes, gira a 1500 RPM. El sensor genera un pulso por diente. ¿Cuál es la frecuencia?

- **A.** 480 Hz
- **B.** 720 Hz
- **C.** 1200 Hz
- **D.** 2400 Hz

**Respuesta correcta: C. 1200 Hz**

**Explicación:** 1500 / 60 = 25 vueltas por segundo. 25 × 48 = 1200 Hz.

> **Tu respuesta (correcta):** C. 1200 Hz

---

### 8. Relé automotor (pregunta global 128)

En un relé con diodo de protección interno conectado en paralelo con la bobina, ¿qué precaución debe tomarse al alimentarlo?

- **A.** Conectar siempre los terminales 30 y 87 entre sí.
- **B.** Alimentar únicamente el terminal 87a.
- **C.** Utilizar exclusivamente tensión alterna.
- **D.** Respetar la polaridad indicada para los terminales 85 y 86.

**Respuesta correcta: D. Respetar la polaridad indicada para los terminales 85 y 86.**

**Explicación:** El diodo tiene polaridad. Si se invierte la alimentación respecto de la indicada, puede conducir directamente y provocar una sobrecorriente.

> **Tu respuesta (correcta):** D. Respetar la polaridad indicada para los terminales 85 y 86.

---

### 9. Diagnóstico de inyectores (pregunta global 129)

Un inyector tiene alimentación positiva y comando eléctrico correctos, pero está parcialmente obstruido. ¿Qué consecuencia puede producir?

- **A.** Menor aporte de combustible al cilindro correspondiente.
- **B.** Mayor caudal de combustible necesariamente.
- **C.** Desaparición de la señal CKP.
- **D.** Aumento del dwell de todas las bobinas necesariamente.

**Respuesta correcta: A. Menor aporte de combustible al cilindro correspondiente.**

**Explicación:** Una obstrucción hidráulica reduce el combustible entregado, aunque el comando eléctrico sea correcto.

> **Tu respuesta (correcta):** A. Menor aporte de combustible al cilindro correspondiente.

---

### 10. Siglas — DIS (pregunta global 130)

¿Qué significa DIS en el contexto del encendido automotor?

- **A.** Direct Injection Sensor
- **B.** Distributorless Ignition System
- **C.** Digital Injector Signal
- **D.** Dual Intake System

**Respuesta correcta: B. Distributorless Ignition System**

**Explicación:** Distributorless Ignition System: sistema de encendido sin distribuidor. Una implementación frecuente utiliza bobinas de chispa perdida.

> **Tu respuesta (correcta):** B. Distributorless Ignition System

---

### 11. Tiempo entre chispas (pregunta global 131) — ⚠️ Repasar

Un motor de cuatro tiempos gira a 4000 RPM y tiene bobinas COP que producen una chispa por ciclo. ¿Cuánto tiempo transcurre entre dos chispas consecutivas de la misma bobina?

- **A.** 15 ms
- **B.** 20 ms
- **C.** 30 ms
- **D.** 60 ms

**Respuesta correcta: C. 30 ms**

**Explicación:** 4000 RPM equivalen a 66,67 vueltas/s. Una vuelta dura 15 ms; un ciclo completo requiere dos vueltas, por lo que dura 30 ms.

> **Tu respuesta (incorrecta):** D. 60 ms
>
> **Respuesta esperada:** C. 30 ms

---

### 12. Sonda lambda (pregunta global 132)

¿A cuántos voltios equivalen 450 mV?

- **A.** 4,5 V
- **B.** 0,045 V
- **C.** 0,0045 V
- **D.** 0,45 V

**Respuesta correcta: D. 0,45 V**

**Explicación:** Para convertir milivoltios a voltios se divide por 1000. 450 mV = 0,45 V.

> **Tu respuesta (correcta):** D. 0,45 V

---

### 13. Sensor NTC (pregunta global 133)

¿Qué significa NTC?

- **A.** Negative Temperature Coefficient
- **B.** Nominal Timing Control
- **C.** Neutral Temperature Circuit
- **D.** Nonlinear Throttle Command

**Respuesta correcta: A. Negative Temperature Coefficient**

**Explicación:** Negative Temperature Coefficient: coeficiente de temperatura negativo. Su resistencia disminuye cuando aumenta la temperatura.

> **Tu respuesta (correcta):** A. Negative Temperature Coefficient

---

### 14. Aislamiento de encendido (pregunta global 134)

Una bobina produce chispas correctamente en ralentí, pero presenta fugas de alta tensión bajo aceleración. ¿Por qué puede manifestarse especialmente bajo carga?

- **A.** Porque la presión de combustible elimina la chispa.
- **B.** Porque la tensión necesaria para producir la chispa aumenta con la presión del cilindro.
- **C.** Porque el secundario pierde físicamente espiras al acelerar.
- **D.** Porque la batería deja de alimentar la ECU.

**Respuesta correcta: B. Porque la tensión necesaria para producir la chispa aumenta con la presión del cilindro.**

**Explicación:** Bajo carga aumenta habitualmente la presión del cilindro y la exigencia de tensión de ruptura. Un aislamiento deteriorado puede fallar en esas condiciones.

> **Tu respuesta (correcta):** B. Porque la tensión necesaria para producir la chispa aumenta con la presión del cilindro.

---

### 15. Corrección aprendida (pregunta global 135)

Un motor caliente presenta STFT de +2 % y LTFT de −20 %. ¿Qué indica principalmente el LTFT?

- **A.** Que la ECU agrega aproximadamente un 20 % de combustible como adaptación.
- **B.** Que el motor no tiene ninguna desviación porque el STFT está cerca de cero.
- **C.** Que la ECU aprendió a reducir el aporte de combustible respecto de su cálculo base.
- **D.** Que la sonda lambda entrega exactamente −20 mV.

**Respuesta correcta: C. Que la ECU aprendió a reducir el aporte de combustible respecto de su cálculo base.**

**Explicación:** LTFT negativo representa una adaptación aprendida que reduce combustible. El STFT cercano a cero puede indicar que esa adaptación ya compensa gran parte de la desviación.

> **Tu respuesta (correcta):** C. Que la ECU aprendió a reducir el aporte de combustible respecto de su cálculo base.

---

### 16. Siglas — EVAP (pregunta global 136)

¿Qué significa EVAP?

- **A.** Electronic Valve Advance Position
- **B.** Exhaust Variable Air Pressure
- **C.** Engine Voltage Adjustment Program
- **D.** Evaporative Emission Control System

**Respuesta correcta: D. Evaporative Emission Control System**

**Explicación:** EVAP identifica el sistema de control de emisiones evaporativas, encargado de recuperar los vapores del combustible.

> **Tu respuesta (correcta):** D. Evaporative Emission Control System

---

### 17. Presión absoluta (pregunta global 137)

La presión atmosférica es de 100 kPa y el sensor MAP indica 40 kPa absolutos. ¿Cuál es la magnitud de la depresión respecto de la atmósfera?

- **A.** 60 kPa
- **B.** 40 kPa
- **C.** 140 kPa
- **D.** 100 kPa

**Respuesta correcta: A. 60 kPa**

**Explicación:** Depresión = presión atmosférica − presión absoluta del múltiple = 100 − 40 = 60 kPa.

> **Tu respuesta (correcta):** A. 60 kPa

---

### 18. Bujías (pregunta global 138)

¿Qué puede suceder si se instala una bujía de grado térmico demasiado caliente para las condiciones de funcionamiento del motor?

- **A.** Disminuye siempre la temperatura del extremo del aislador.
- **B.** Puede sobrecalentarse y favorecer el preencendido.
- **C.** Se reduce automáticamente el avance de encendido.
- **D.** Se elimina la necesidad de resistencia antiparasitaria.

**Respuesta correcta: B. Puede sobrecalentarse y favorecer el preencendido.**

**Explicación:** Una bujía demasiado caliente puede no disipar suficiente calor y convertirse en un punto caliente que favorezca el preencendido.

> **Tu respuesta (correcta):** B. Puede sobrecalentarse y favorecer el preencendido.

---

### 19. Masa de referencia (pregunta global 139) — ⚠️ Repasar

Un sensor entrega 3 V respecto de su masa local. Esa masa está 0,4 V por debajo de la referencia de masa de la ECU. ¿Qué tensión mide la ECU?

- **A.** 3,4 V
- **B.** 3 V
- **C.** 2,6 V
- **D.** 0,4 V

**Respuesta correcta: C. 2,6 V**

**Explicación:** La señal respecto de la ECU es 3 + (−0,4) = 2,6 V. Las diferencias de potencial deben sumarse algebraicamente.

> **Tu respuesta (incorrecta):** A. 3,4 V
>
> **Respuesta esperada:** C. 2,6 V

---

### 20. Siglas — GDI (pregunta global 140)

¿Qué significa GDI?

- **A.** General Digital Ignition
- **B.** Gas Distribution Interface
- **C.** Ground Driver Input
- **D.** Gasoline Direct Injection

**Respuesta correcta: D. Gasoline Direct Injection**

**Explicación:** Gasoline Direct Injection: inyección directa de nafta dentro de la cámara de combustión.

> **Tu respuesta (correcta):** D. Gasoline Direct Injection

---

### 21. Gases de escape (pregunta global 141)

Un analizador de gases detecta una concentración elevada de hidrocarburos sin quemar y un exceso de oxígeno respecto del funcionamiento normal. ¿Qué falla es compatible con ambas condiciones?

- **A.** Una falla de combustión en uno de los cilindros.
- **B.** Una combustión completa y eficiente.
- **C.** Un aumento exclusivo de la presión atmosférica.
- **D.** Una reducción del caudal de gases sin cambios en la combustión.

**Respuesta correcta: A. Una falla de combustión en uno de los cilindros.**

**Explicación:** Un misfire permite que lleguen al escape combustible sin quemar y oxígeno que no fue consumido durante la combustión.

> **Tu respuesta (correcta):** A. Una falla de combustión en uno de los cilindros.

---

### 22. Relé automotor (pregunta global 142) — ⚠️ Repasar

Un relé de 12 V tiene una resistencia de bobina de 80 Ω. ¿Qué corriente consume aproximadamente su bobina en régimen permanente?

- **A.** 1,5 A
- **B.** 150 mA
- **C.** 15 mA
- **D.** 960 mA

**Respuesta correcta: B. 150 mA**

**Explicación:** I = V/R = 12/80 = 0,15 A = 150 mA.

> **Tu respuesta (incorrecta):** C. 15 mA
>
> **Respuesta esperada:** B. 150 mA

---

### 23. Diagnóstico OBD (pregunta global 143)

¿Qué significa el código genérico OBD-II P0171?

- **A.** Falla de encendido en el cilindro 1.
- **B.** Sensor de cigüeñal sin señal.
- **C.** Sistema demasiado pobre, banco 1.
- **D.** Sistema demasiado rico, banco 1.

**Respuesta correcta: C. Sistema demasiado pobre, banco 1.**

**Explicación:** P0171 indica que el sistema detectó una condición demasiado pobre en el banco 1. No identifica por sí solo la causa.

> **Tu respuesta (correcta):** C. Sistema demasiado pobre, banco 1.

---

### 24. Inyección (pregunta global 144)

Si se mantiene constante la presión diferencial y el comportamiento hidráulico de un inyector, ¿qué variable controla principalmente la ECU para modificar la cantidad de combustible entregada por activación?

- **A.** La cantidad de espiras del inyector.
- **B.** La resistencia física de su bobinado.
- **C.** La presión atmosférica exterior.
- **D.** La duración del pulso de comando.

**Respuesta correcta: D. La duración del pulso de comando.**

**Explicación:** Al modificar el ancho del pulso, la ECU modifica el tiempo de apertura efectivo y, por lo tanto, la cantidad de combustible entregada.

> **Tu respuesta (correcta):** D. La duración del pulso de comando.

---

### 25. Siglas — EGR (pregunta global 145)

¿Qué significa EGR?

- **A.** Exhaust Gas Recirculation
- **B.** Electronic Ground Regulation
- **C.** Engine Gas Response
- **D.** External Gear Ratio

**Respuesta correcta: A. Exhaust Gas Recirculation**

**Explicación:** Exhaust Gas Recirculation: recirculación de gases de escape. Permite reducir la formación de NOx en determinadas condiciones de funcionamiento.

> **Tu respuesta (correcta):** A. Exhaust Gas Recirculation

---

### 26. Diagnóstico eléctrico (pregunta global 146)

Con el motor en funcionamiento, la referencia de un sensor que debería ser de 5 V mide 4,98 V. ¿Qué conclusión es razonable?

- **A.** La referencia presenta necesariamente una falla grave.
- **B.** La referencia tiene un valor próximo al nominal, aunque esto no demuestra que el sensor funcione correctamente.
- **C.** El sensor está necesariamente en cortocircuito.
- **D.** La ECU debe reemplazarse inmediatamente.

**Respuesta correcta: B. La referencia tiene un valor próximo al nominal, aunque esto no demuestra que el sensor funcione correctamente.**

**Explicación:** Una referencia de 4,98 V está próxima a 5 V. Todavía deben verificarse masa, señal y comportamiento dinámico del sensor.

> **Tu respuesta (correcta):** B. La referencia tiene un valor próximo al nominal, aunque esto no demuestra que el sensor funcione correctamente.

---

### 27. PWM (pregunta global 147)

Una electroválvula recibe una señal PWM de 50 Hz con un duty cycle del 25 %. ¿Cuánto tiempo permanece activada en cada período?

- **A.** 2,5 ms
- **B.** 10 ms
- **C.** 5 ms
- **D.** 25 ms

**Respuesta correcta: C. 5 ms**

**Explicación:** El período es 1/50 s = 20 ms. El tiempo activo es 20 × 0,25 = 5 ms.

> **Tu respuesta (correcta):** C. 5 ms

---

### 28. Avance de encendido (pregunta global 148)

¿Cuál es la diferencia entre preencendido y detonación?

- **A.** Son exactamente el mismo fenómeno.
- **B.** La detonación siempre ocurre antes de la chispa y el preencendido después.
- **C.** Ambos son provocados exclusivamente por una falla del sensor CKP.
- **D.** El preencendido inicia la combustión antes de la chispa; la detonación implica autoignición anormal de gases aún no quemados durante la combustión.

**Respuesta correcta: D. El preencendido inicia la combustión antes de la chispa; la detonación implica autoignición anormal de gases aún no quemados durante la combustión.**

**Explicación:** El preencendido suele originarse en un punto caliente. La detonación genera ondas de presión por autoignición anormal de la mezcla todavía no quemada.

> **Tu respuesta (correcta):** D. El preencendido inicia la combustión antes de la chispa; la detonación implica autoignición anormal de gases aún no quemados durante la combustión.

---

### 29. Diagnóstico de presión (pregunta global 149)

Durante una prueba de balance, cuatro inyectores reciben pulsos idénticos partiendo de la misma presión inicial. Las caídas son 0,5; 0,5; 0,2 y 0,5 bar. ¿Cuál investigarías primero por posible restricción?

- **A.** Inyector 3.
- **B.** Inyector 1.
- **C.** Inyector 2.
- **D.** Inyector 4.

**Respuesta correcta: A. Inyector 3.**

**Explicación:** El inyector 3 genera una caída significativamente menor, compatible con un menor volumen de combustible descargado durante la prueba.

> **Tu respuesta (correcta):** A. Inyector 3.

---

### 30. Diagnóstico integral (pregunta global 150)

Un motor caliente funciona en lazo cerrado. Su sonda lambda angosta indica repetidamente valores bajos y el STFT es +28 %. ¿Qué falla es compatible con ambas observaciones?

- **A.** Un inyector que entrega demasiado combustible.
- **B.** Una fuga de vacío que introduce aire no medido.
- **C.** Un regulador que aumenta excesivamente la presión de combustible.
- **D.** Una válvula EVAP que introduce abundantes vapores y enriquece la mezcla.

**Respuesta correcta: B. Una fuga de vacío que introduce aire no medido.**

**Explicación:** La tensión baja indica oxígeno residual elevado y el STFT positivo muestra que la ECU intenta enriquecer. Una entrada de aire no medido es una causa compatible, aunque debe confirmarse.

> **Tu respuesta (correcta):** B. Una fuga de vacío que introduce aire no medido.

---

## Simulacro 7 — Electricidad, encendido y diagnóstico (30 preguntas)

Resultado: **28/30 (93,3 %, nota proporcional 9,3/10)**. Respuestas reconstruidas según la lista de dos errores informada; las restantes fueron correctas.

### 1. Encendido y RPM (pregunta global 151)

Un motor de cuatro tiempos gira a 6000 RPM. Cada bobina COP produce una chispa por ciclo. ¿Cuánto tiempo transcurre entre dos chispas de la misma bobina?

- **A.** 10 ms
- **B.** 40 ms
- **C.** 20 ms
- **D.** 60 ms

**Respuesta correcta: C. 20 ms**

**Explicación:** 6000 RPM son 100 vueltas por segundo. Cada vuelta dura 10 ms. Dos vueltas completan un ciclo: 20 ms.

> **Tu respuesta (correcta):** C. 20 ms

---

### 2. Masa de referencia (pregunta global 152)

Un sensor entrega 1,8 V respecto de su masa local. Esta masa se encuentra a +0,3 V respecto de la masa de referencia de la ECU. ¿Qué tensión interpreta la ECU?

- **A.** 2,1 V
- **B.** 1,5 V
- **C.** 1,8 V
- **D.** 0,3 V

**Respuesta correcta: A. 2,1 V**

**Explicación:** La tensión medida por la ECU es 1,8 + 0,3 = 2,1 V. Hay que sumar algebraicamente los potenciales.

> **Tu respuesta (correcta):** A. 2,1 V

---

### 3. Corriente de relé (pregunta global 153)

Una bobina de relé tiene una resistencia de 120 Ω y recibe 12 V. ¿Cuál es su corriente en régimen permanente?

- **A.** 10 mA
- **B.** 1000 mA
- **C.** 120 mA
- **D.** 100 mA

**Respuesta correcta: D. 100 mA**

**Explicación:** I = V/R = 12/120 = 0,1 A = 100 mA.

> **Tu respuesta (correcta):** D. 100 mA

---

### 4. Fuel trims (pregunta global 154)

Un inyector pierde combustible incluso cuando está cerrado. Si esto genera una tendencia rica detectada por la ECU en lazo cerrado, ¿qué corrección inmediata esperarías?

- **A.** STFT positivo.
- **B.** STFT negativo.
- **C.** STFT necesariamente igual a cero.
- **D.** LTFT positivo instantáneo.

**Respuesta correcta: B. STFT negativo.**

**Explicación:** La ECU intenta retirar combustible frente a una tendencia rica. Por eso el STFT será negativo.

> **Tu respuesta (correcta):** B. STFT negativo.

---

### 5. Encendido · Dwell (pregunta global 155)

Si una ECU detecta que disminuyó la tensión de batería durante el arranque, ¿qué ajuste puede realizar para alcanzar la corriente objetivo del primario de la bobina?

- **A.** Acortar siempre el dwell.
- **B.** Reducir la cantidad de espiras.
- **C.** Aumentar el tiempo de dwell.
- **D.** Desactivar el secundario.

**Respuesta correcta: C. Aumentar el tiempo de dwell.**

**Explicación:** Con menor tensión, la corriente primaria crece más lentamente. La ECU puede prolongar el dwell dentro de los límites permitidos.

> **Tu respuesta (correcta):** C. Aumentar el tiempo de dwell.

---

### 6. Siglas · PTC (pregunta global 156)

¿Qué significa PTC y cómo se comporta su resistencia al aumentar la temperatura?

- **A.** Positive Temperature Coefficient: aumenta.
- **B.** Primary Timing Control: disminuye.
- **C.** Positive Temperature Coefficient: disminuye.
- **D.** Power Transistor Circuit: permanece constante.

**Respuesta correcta: A. Positive Temperature Coefficient: aumenta.**

**Explicación:** PTC significa coeficiente de temperatura positivo. Su resistencia aumenta con la temperatura, al contrario de un NTC.

> **Tu respuesta (correcta):** A. Positive Temperature Coefficient: aumenta.

---

### 7. Osciloscopio · Inyector (pregunta global 157)

En un inyector electromagnético convencional con comando por negativo, ¿por qué puede aparecer un pico de tensión al finalizar el pulso de comando?

- **A.** Por un aumento instantáneo de la presión atmosférica.
- **B.** Por la apertura mecánica del relé principal.
- **C.** Por la tensión generada por el sensor MAP.
- **D.** Por la autoinducción al interrumpirse la corriente de su bobinado.

**Respuesta correcta: D. Por la autoinducción al interrumpirse la corriente de su bobinado.**

**Explicación:** El campo magnético colapsa cuando se interrumpe la corriente. La inductancia genera un transitorio de tensión cuya amplitud depende del circuito de protección.

> **Tu respuesta (correcta):** D. Por la autoinducción al interrumpirse la corriente de su bobinado.

---

### 8. Inyección por bancos (pregunta global 158)

¿Qué caracteriza a un sistema de inyección multipunto por bancos o grupos?

- **A.** Todos los inyectores pulverizan continuamente.
- **B.** Los inyectores se activan en grupos, sin control secuencial completamente individual.
- **C.** Existe un único inyector central.
- **D.** Cada cilindro requiere su propia bomba de combustible.

**Respuesta correcta: B. Los inyectores se activan en grupos, sin control secuencial completamente individual.**

**Explicación:** En la inyección agrupada, varios inyectores comparten el instante de activación. Se diferencia de la inyección secuencial individual.

> **Tu respuesta (correcta):** B. Los inyectores se activan en grupos, sin control secuencial completamente individual.

---

### 9. Relé · Contactos (pregunta global 159)

En un relé inversor convencional, ¿qué terminal pierde continuidad con el 30 cuando se energiza la bobina?

- **A.** 85
- **B.** 87
- **C.** 87a
- **D.** 86

**Respuesta correcta: C. 87a**

**Explicación:** El contacto 87a es normalmente cerrado. Al energizar la bobina, el común 30 deja de estar conectado a 87a y pasa a 87.

> **Tu respuesta (correcta):** C. 87a

---

### 10. Sensor MAP (pregunta global 160)

En condiciones de ralentí estable, un motor atmosférico tiene una presión de admisión de 35 kPa absolutos. Si la presión ambiental es de 100 kPa, ¿cuál es la presión manométrica en el múltiple?

- **A.** −65 kPa
- **B.** −35 kPa
- **C.** 65 kPa
- **D.** 135 kPa

**Respuesta correcta: A. −65 kPa**

**Explicación:** La presión manométrica es la presión absoluta menos la atmosférica: 35 − 100 = −65 kPa.

> **Tu respuesta (correcta):** A. −65 kPa

---

### 11. Siglas · MIL (pregunta global 161)

¿Qué significa MIL en el contexto del diagnóstico OBD-II?

- **A.** Motor Injection Limiter
- **B.** Main Ignition Line
- **C.** Mechanical Inlet Load
- **D.** Malfunction Indicator Lamp

**Respuesta correcta: D. Malfunction Indicator Lamp**

**Explicación:** MIL significa Malfunction Indicator Lamp. Es el testigo de falla conocido habitualmente como Check Engine.

> **Tu respuesta (correcta):** D. Malfunction Indicator Lamp

---

### 12. Sensor CKP (pregunta global 162)

En una rueda fónica 60-2, ¿cuántos grados de cigüeñal corresponden a la separación angular nominal entre posiciones consecutivas de dientes?

- **A.** 12°
- **B.** 6°
- **C.** 10°
- **D.** 2°

**Respuesta correcta: B. 6°**

**Explicación:** La rueda tiene 60 posiciones nominales distribuidas en 360°. Cada posición representa 360/60 = 6°. Dos posiciones carecen de dientes físicos.

> **Tu respuesta (correcta):** B. 6°

---

### 13. Encendido · Secundario (pregunta global 163) — ⚠️ Repasar

¿Qué sucede normalmente con la tensión secundaria de una bobina cuando se inicia el arco eléctrico entre los electrodos de la bujía?

- **A.** Aumenta continuamente hasta finalizar la chispa.
- **B.** Permanece exactamente en el pico inicial.
- **C.** Desciende desde el pico de ruptura hasta una tensión de mantenimiento del arco.
- **D.** Cae siempre instantáneamente a cero.

**Respuesta correcta: C. Desciende desde el pico de ruptura hasta una tensión de mantenimiento del arco.**

**Explicación:** La tensión necesaria para iniciar la chispa es superior a la necesaria para sostener el arco una vez ionizado el espacio entre electrodos.

> **Tu respuesta (incorrecta):** A. Aumenta continuamente hasta finalizar la chispa.
>
> **Respuesta esperada:** C. Desciende desde el pico de ruptura hasta una tensión de mantenimiento del arco.

---

### 14. Lambda y AFR (pregunta global 164)

Un combustible tiene una relación estequiométrica de 14,7:1. Si el motor funciona con lambda = 0,90, ¿cuál es aproximadamente su AFR real?

- **A.** 13,23:1
- **B.** 16,33:1
- **C.** 14,70:1
- **D.** 15,60:1

**Respuesta correcta: A. 13,23:1**

**Explicación:** AFR real = lambda × AFR estequiométrico = 0,90 × 14,7 = 13,23. Es una mezcla rica.

> **Tu respuesta (correcta):** A. 13,23:1

---

### 15. Diagnóstico · Resistencia (pregunta global 165)

Un inyector debería presentar una resistencia de aproximadamente 14 Ω. Desconectado del circuito y medido correctamente, el multímetro indica OL. ¿Qué indica esto?

- **A.** Que su resistencia es exactamente 0 Ω.
- **B.** Que está funcionando correctamente.
- **C.** Que su presión de apertura es demasiado alta.
- **D.** Que presenta un circuito abierto o una resistencia fuera del rango de medición.

**Respuesta correcta: D. Que presenta un circuito abierto o una resistencia fuera del rango de medición.**

**Explicación:** OL indica fuera de rango. En estas condiciones puede corresponder a una interrupción del bobinado o de una conexión interna.

> **Tu respuesta (correcta):** D. Que presenta un circuito abierto o una resistencia fuera del rango de medición.

---

### 16. Sonda lambda (pregunta global 166)

¿Por qué una sonda lambda de zirconia convencional incorpora frecuentemente un calefactor eléctrico?

- **A.** Para calentar el combustible antes de la inyección.
- **B.** Para alcanzar y mantener más rápidamente su temperatura de funcionamiento.
- **C.** Para aumentar la presión de escape.
- **D.** Para generar directamente la chispa de encendido.

**Respuesta correcta: B. Para alcanzar y mantener más rápidamente su temperatura de funcionamiento.**

**Explicación:** El elemento de zirconia necesita alcanzar una temperatura elevada para funcionar adecuadamente. El calefactor acelera su entrada en servicio y ayuda a mantenerla.

> **Tu respuesta (correcta):** B. Para alcanzar y mantener más rápidamente su temperatura de funcionamiento.

---

### 17. Siglas · APP (pregunta global 167)

¿Qué significa APP en un sistema de acelerador electrónico?

- **A.** Absolute Pump Pressure
- **B.** Automatic Pulse Protection
- **C.** Accelerator Pedal Position
- **D.** Air Pressure Processor

**Respuesta correcta: C. Accelerator Pedal Position**

**Explicación:** APP significa posición del pedal del acelerador. Informa a la ECU la demanda del conductor.

> **Tu respuesta (correcta):** C. Accelerator Pedal Position

---

### 18. Electricidad · Potencia (pregunta global 168)

Una electroválvula de resistencia constante de 6 Ω recibe 12 V continuos. Despreciando los transitorios, ¿qué potencia eléctrica consume?

- **A.** 24 W
- **B.** 12 W
- **C.** 2 W
- **D.** 72 W

**Respuesta correcta: A. 24 W**

**Explicación:** La corriente es I = 12/6 = 2 A. La potencia es P = V × I = 12 × 2 = 24 W.

> **Tu respuesta (correcta):** A. 24 W

---

### 19. Diagnóstico de mezcla (pregunta global 169)

Un motor utiliza MAF. Su sensor mide sistemáticamente menos masa de aire que la que realmente ingresa. Sin considerar otras compensaciones, ¿qué tendencia inicial puede producir?

- **A.** Mezcla rica por exceso de combustible calculado.
- **B.** Mezcla estequiométrica garantizada.
- **C.** Aumento automático de la presión de la rampa.
- **D.** Mezcla pobre por insuficiente combustible calculado.

**Respuesta correcta: D. Mezcla pobre por insuficiente combustible calculado.**

**Explicación:** Si la ECU subestima la masa de aire, puede calcular una cantidad insuficiente de combustible. En lazo cerrado, la corrección tendería a ser positiva.

> **Tu respuesta (correcta):** D. Mezcla pobre por insuficiente combustible calculado.

---

### 20. Encendido · Chispa perdida (pregunta global 170)

En un sistema DIS de chispa perdida, la misma bobina dispara una vez por vuelta del cigüeñal. A 3000 RPM, ¿cuál es la frecuencia de disparo de esa bobina?

- **A.** 25 Hz
- **B.** 50 Hz
- **C.** 100 Hz
- **D.** 150 Hz

**Respuesta correcta: B. 50 Hz**

**Explicación:** 3000 RPM / 60 = 50 vueltas por segundo. Al producirse un disparo por vuelta, la frecuencia es de 50 Hz. A diferencia de COP con una chispa por ciclo, no se divide nuevamente por dos.

> **Tu respuesta (correcta):** B. 50 Hz

---

### 21. Relé · Diagnóstico (pregunta global 171)

Con la bobina energizada, un relé alimenta una bomba que consume 8 A. Entre los terminales 30 y 87 se mide una caída de tensión de 1,6 V. ¿Qué resistencia efectiva presentan los contactos?

- **A.** 12,8 Ω
- **B.** 5 Ω
- **C.** 0,2 Ω
- **D.** 0,02 Ω

**Respuesta correcta: C. 0,2 Ω**

**Explicación:** R = V/I = 1,6/8 = 0,2 Ω. Es una resistencia considerable para un contacto de potencia cerrado y produciría una disipación de 12,8 W.

> **Tu respuesta (correcta):** C. 0,2 Ω

---

### 22. Siglas · CAN (pregunta global 172)

¿Qué significa CAN en las redes de comunicación automotriz?

- **A.** Controller Area Network
- **B.** Current Analog Node
- **C.** Central Actuator Neutral
- **D.** Computer Air Navigation

**Respuesta correcta: A. Controller Area Network**

**Explicación:** Controller Area Network es una red de comunicación utilizada por las distintas unidades electrónicas del vehículo.

> **Tu respuesta (correcta):** A. Controller Area Network

---

### 23. Inyección · Regulador (pregunta global 173)

En un sistema de inyección indirecta con regulador de presión referenciado al vacío y retorno al tanque, aparece combustible líquido dentro de la manguera de vacío del regulador. ¿Qué sospecharías?

- **A.** Un CKP defectuoso.
- **B.** Un filtro de aire obstruido.
- **C.** Una bobina con exceso de dwell.
- **D.** Una membrana perforada en el regulador.

**Respuesta correcta: D. Una membrana perforada en el regulador.**

**Explicación:** Una membrana dañada puede permitir que el combustible pase al conducto de vacío e ingrese al múltiple, generando una tendencia rica.

> **Tu respuesta (correcta):** D. Una membrana perforada en el regulador.

---

### 24. Osciloscopio · Hall (pregunta global 174)

Un sensor Hall digital conmuta entre 0 V y 5 V. Al duplicarse las RPM de la rueda que detecta, manteniendo su alimentación y geometría, ¿qué debería ocurrir normalmente?

- **A.** Se duplica la amplitud hasta 10 V.
- **B.** Se duplica la frecuencia de los pulsos y la amplitud permanece aproximadamente igual.
- **C.** La frecuencia permanece constante.
- **D.** La señal se transforma en una onda senoidal.

**Respuesta correcta: B. Se duplica la frecuencia de los pulsos y la amplitud permanece aproximadamente igual.**

**Explicación:** El aumento de RPM incrementa la cantidad de pulsos por segundo. Los niveles eléctricos de la señal digital dependen de su circuito de salida y alimentación.

> **Tu respuesta (correcta):** B. Se duplica la frecuencia de los pulsos y la amplitud permanece aproximadamente igual.

---

### 25. Diagnóstico OBD-II (pregunta global 175) — ⚠️ Repasar

¿Qué indica el código genérico P0172?

- **A.** Falla de combustión en el cilindro 2.
- **B.** Sistema demasiado pobre en el banco 2.
- **C.** Sistema demasiado rico en el banco 1.
- **D.** Eficiencia insuficiente del catalizador.

**Respuesta correcta: C. Sistema demasiado rico en el banco 1.**

**Explicación:** P0172 indica una condición demasiado rica en el banco 1. La ECU suele haber alcanzado límites de corrección asociados a esa condición.

> **Tu respuesta (incorrecta):** A. Falla de combustión en el cilindro 2.
>
> **Respuesta esperada:** C. Sistema demasiado rico en el banco 1.

---

### 26. Electricidad · Instrumental (pregunta global 176)

¿Cómo debe conectarse normalmente un amperímetro convencional para medir directamente la corriente de un actuador?

- **A.** En serie con el circuito, utilizando la entrada y el rango adecuados.
- **B.** En paralelo con los bornes de la batería.
- **C.** En paralelo con el actuador, como un voltímetro.
- **D.** Entre el positivo de batería y masa sin ninguna carga.

**Respuesta correcta: A. En serie con el circuito, utilizando la entrada y el rango adecuados.**

**Explicación:** El amperímetro debe formar parte del camino de circulación de corriente. Conectarlo directamente entre positivo y masa puede provocar un cortocircuito.

> **Tu respuesta (correcta):** A. En serie con el circuito, utilizando la entrada y el rango adecuados.

---

### 27. Emisiones · Catalizador (pregunta global 177)

En un motor con catalizador de tres vías a temperatura de funcionamiento, ¿en qué condición de mezcla se consigue normalmente una conversión simultánea más eficaz de CO, HC y NOx?

- **A.** Lambda = 0,75.
- **B.** Lambda = 1,30.
- **C.** Lambda = 1,60.
- **D.** Lambda aproximadamente igual a 1.

**Respuesta correcta: D. Lambda aproximadamente igual a 1.**

**Explicación:** El catalizador de tres vías funciona eficazmente cerca de la estequiometría, donde puede combinar la oxidación de CO y HC con la reducción de NOx.

> **Tu respuesta (correcta):** D. Lambda aproximadamente igual a 1.

---

### 28. Encendido · Osciloscopio (pregunta global 178)

Durante el dwell de una bobina, la corriente primaria comienza a aumentar y después la etapa de potencia la mantiene limitada en un valor determinado. ¿Cuál es la finalidad principal de esa limitación?

- **A.** Impedir que se forme un campo magnético.
- **B.** Evitar una corriente excesiva y proteger la bobina y el transistor.
- **C.** Aumentar indefinidamente la energía almacenada.
- **D.** Mantener permanentemente la bujía encendida.

**Respuesta correcta: B. Evitar una corriente excesiva y proteger la bobina y el transistor.**

**Explicación:** La limitación de corriente protege los componentes y controla la energía de carga de la bobina.

> **Tu respuesta (correcta):** B. Evitar una corriente excesiva y proteger la bobina y el transistor.

---

### 29. Diagnóstico · Bujías (pregunta global 179)

Una bujía presenta depósitos secos de carbonilla negra. ¿Cuál de estas condiciones es compatible con ese aspecto?

- **A.** Mezcla necesariamente pobre en todas las condiciones.
- **B.** Exceso de avance como única causa posible.
- **C.** Mezcla excesivamente rica o funcionamiento a una temperatura insuficiente para autolimpiarse.
- **D.** Presión atmosférica elevada como causa exclusiva.

**Respuesta correcta: C. Mezcla excesivamente rica o funcionamiento a una temperatura insuficiente para autolimpiarse.**

**Explicación:** Los depósitos secos de carbonilla pueden asociarse con mezcla rica, temperatura insuficiente de la bujía o combustión deficiente. El aspecto por sí solo no confirma una causa única.

> **Tu respuesta (correcta):** C. Mezcla excesivamente rica o funcionamiento a una temperatura insuficiente para autolimpiarse.

---

### 30. Diagnóstico integral (pregunta global 180)

Un motor caliente presenta lambda de banda estrecha alrededor de 850 mV, STFT de −25 %, olor a combustible y presión de rampa superior a la especificada. ¿Cuál es la hipótesis más respaldada?

- **A.** Exceso de combustible asociado a un problema de regulación de presión.
- **B.** Entrada de aire falso por una fuga de vacío.
- **C.** Falta de caudal por una bomba desgastada.
- **D.** Filtro de combustible obstruido que reduce la presión.

**Respuesta correcta: A. Exceso de combustible asociado a un problema de regulación de presión.**

**Explicación:** La presión excesiva puede aumentar el caudal del inyector. La sonda indica riqueza y el STFT negativo confirma que la ECU intenta reducir combustible. Corresponde verificar la regulación de presión.

> **Tu respuesta (correcta):** A. Exceso de combustible asociado a un problema de regulación de presión.

---

## Simulacro 8 — Repaso conceptual (30 preguntas)

Resultado: **27/30 (90 %, nota proporcional 9/10)**. Respuestas reconstruidas a partir de la lista de tres errores informada; las restantes fueron correctas.

### 1. Bobina de encendido (pregunta global 181)

¿Qué borne recibe el positivo bajo contacto en una bobina convencional?

- **A.** 1
- **B.** 4
- **C.** 15
- **D.** 31

**Respuesta correcta: C. 15**

**Explicación:** El 15 corresponde a la alimentación positiva bajo contacto.

> **Tu respuesta (correcta):** C. 15

---

### 2. Relé automotor (pregunta global 182)

¿Qué contacto de un relé inversor está cerrado en reposo?

- **A.** 87a
- **B.** 87
- **C.** 85
- **D.** 86

**Respuesta correcta: A. 87a**

**Explicación:** El 87a está conectado al común 30 cuando la bobina está desenergizada.

> **Tu respuesta (correcta):** A. 87a

---

### 3. Bobina de encendido (pregunta global 183)

¿Qué función cumple el borne 4 de una bobina convencional?

- **A.** Alimentación positiva.
- **B.** Masa del primario.
- **C.** Comando del transistor.
- **D.** Salida de alta tensión.

**Respuesta correcta: D. Salida de alta tensión.**

**Explicación:** El borne 4 corresponde a la conexión de alta tensión del secundario.

> **Tu respuesta (correcta):** D. Salida de alta tensión.

---

### 4. Encendido · Secundario (pregunta global 184)

Una vez iniciado el arco eléctrico en la bujía, ¿cómo cambia la tensión secundaria respecto del pico de ruptura?

- **A.** Aumenta.
- **B.** Disminuye.
- **C.** Permanece exactamente igual.
- **D.** Se hace necesariamente cero.

**Respuesta correcta: B. Disminuye.**

**Explicación:** La tensión necesaria para mantener el arco es menor que la necesaria para iniciarlo.

> **Tu respuesta (correcta):** B. Disminuye.

---

### 5. Bornes DIN (pregunta global 185)

¿Qué representa el borne 31?

- **A.** Masa del vehículo.
- **B.** Positivo directo de batería.
- **C.** Positivo bajo contacto.
- **D.** Comando de arranque.

**Respuesta correcta: A. Masa del vehículo.**

**Explicación:** El borne 31 corresponde a masa o negativo de batería.

> **Tu respuesta (correcta):** A. Masa del vehículo.

---

### 6. Inyección (pregunta global 186)

¿Cuál es la función principal de la rampa de combustible?

- **A.** Regular el avance.
- **B.** Medir la mezcla.
- **C.** Distribuir combustible a los inyectores.
- **D.** Controlar el ingreso de aire.

**Respuesta correcta: C. Distribuir combustible a los inyectores.**

**Explicación:** La rampa suministra combustible a los inyectores a la presión correspondiente al sistema.

> **Tu respuesta (correcta):** C. Distribuir combustible a los inyectores.

---

### 7. Diagnóstico OBD-II (pregunta global 187) — ⚠️ Repasar

¿Qué código corresponde a un sistema demasiado rico en el banco 1?

- **A.** P0301
- **B.** P0171
- **C.** P0302
- **D.** P0172

**Respuesta correcta: D. P0172**

**Explicación:** P0172 indica sistema demasiado rico en el banco 1. P0302, en cambio, indica falla de combustión en el cilindro 2.

> **Tu respuesta (incorrecta):** B. P0171
>
> **Respuesta esperada:** D. P0172

---

### 8. Encendido · Bobina (pregunta global 188)

¿Cuál de los dos bobinados utiliza normalmente alambre de mayor sección?

- **A.** El secundario.
- **B.** El primario.
- **C.** Ambos tienen igual sección.
- **D.** Depende de las RPM.

**Respuesta correcta: B. El primario.**

**Explicación:** El primario utiliza alambre más grueso porque normalmente conduce mayor corriente.

> **Tu respuesta (correcta):** B. El primario.

---

### 9. Sensor de carga (pregunta global 189)

¿Qué sensor informa directamente la posición de la mariposa?

- **A.** TPS
- **B.** MAP
- **C.** MAF
- **D.** CMP

**Respuesta correcta: A. TPS**

**Explicación:** TPS significa Throttle Position Sensor.

> **Tu respuesta (correcta):** A. TPS

---

### 10. Inyección · Sonda lambda (pregunta global 190)

Una sonda lambda convencional de zirconia, caliente y en buen estado, indica 200 mV. ¿Qué condición sugiere?

- **A.** Mezcla rica.
- **B.** Mezcla estequiométrica exacta.
- **C.** Mezcla pobre.
- **D.** Lambda igual a 0,2.

**Respuesta correcta: C. Mezcla pobre.**

**Explicación:** Una tensión de 200 mV indica normalmente una tendencia pobre. La tensión no equivale al valor numérico de lambda.

> **Tu respuesta (correcta):** C. Mezcla pobre.

---

### 11. Encendido · Comando (pregunta global 191) — ⚠️ Repasar

¿Qué borne de la bobina convencional se conecta al transistor que conmuta el primario por negativo?

- **A.** 4
- **B.** 15
- **C.** 30
- **D.** 1

**Respuesta correcta: D. 1**

**Explicación:** El borne 1 recibe el comando de conexión y desconexión de masa.

> **Tu respuesta (incorrecta):** B. 15
>
> **Respuesta esperada:** D. 1

---

### 12. Motor de arranque (pregunta global 192)

¿Qué borne DIN corresponde al comando del solenoide de arranque?

- **A.** 31
- **B.** 50
- **C.** 87a
- **D.** 15

**Respuesta correcta: B. 50**

**Explicación:** El borne 50 corresponde al comando de arranque.

> **Tu respuesta (correcta):** B. 50

---

### 13. Fuel trims (pregunta global 193)

¿Qué representa principalmente un LTFT negativo?

- **A.** Una adaptación aprendida para retirar combustible.
- **B.** Una adaptación para agregar combustible.
- **C.** Una reducción del dwell.
- **D.** Una menor tensión de batería.

**Respuesta correcta: A. Una adaptación aprendida para retirar combustible.**

**Explicación:** La ECU aprendió a reducir combustible para compensar una tendencia rica.

> **Tu respuesta (correcta):** A. Una adaptación aprendida para retirar combustible.

---

### 14. Inyección · Actuadores (pregunta global 194)

¿Qué tipo de componente es un inyector electromagnético convencional?

- **A.** Un sensor inductivo.
- **B.** Un potenciómetro.
- **C.** Una electroválvula.
- **D.** Un termistor.

**Respuesta correcta: C. Una electroválvula.**

**Explicación:** El inyector utiliza una bobina electromagnética para accionar la válvula que controla el paso de combustible.

> **Tu respuesta (correcta):** C. Una electroválvula.

---

### 15. Sensor CKP (pregunta global 195)

En un CKP inductivo pasivo, ¿qué sucede normalmente con la amplitud al aumentar la velocidad de giro?

- **A.** Disminuye.
- **B.** Permanece siempre en 5 V.
- **C.** Desaparece.
- **D.** Aumenta.

**Respuesta correcta: D. Aumenta.**

**Explicación:** Una variación más rápida del flujo magnético genera mayor tensión inducida.

> **Tu respuesta (correcta):** D. Aumenta.

---

### 16. Encendido · Núcleo (pregunta global 196)

¿Cuál es la función del núcleo de hierro de una bobina de encendido?

- **A.** Aumentar la resistencia del primario.
- **B.** Favorecer el flujo magnético entre los devanados.
- **C.** Limitar mecánicamente el dwell.
- **D.** Aislar eléctricamente los bornes.

**Respuesta correcta: B. Favorecer el flujo magnético entre los devanados.**

**Explicación:** El núcleo ferromagnético facilita el flujo magnético y el acoplamiento entre los bobinados.

> **Tu respuesta (correcta):** B. Favorecer el flujo magnético entre los devanados.

---

### 17. Diagnóstico OBD-II (pregunta global 197) — ⚠️ Repasar

En un motor en V, ¿cómo se identifica normalmente el banco 1?

- **A.** Es el banco que contiene el cilindro 1.
- **B.** Es siempre el banco izquierdo.
- **C.** Es siempre el banco derecho.
- **D.** Es el cilindro que presenta una falla.

**Respuesta correcta: A. Es el banco que contiene el cilindro 1.**

**Explicación:** El banco 1 es el grupo que contiene el cilindro número 1. Su ubicación depende del fabricante.

> **Tu respuesta (incorrecta):** C. Es siempre el banco derecho.
>
> **Respuesta esperada:** A. Es el banco que contiene el cilindro 1.

---

### 18. Relé automotor (pregunta global 198)

¿Cuál es la función de un diodo conectado en paralelo con la bobina de un relé de corriente continua?

- **A.** Aumentar la corriente de potencia.
- **B.** Cambiar el contacto normalmente abierto.
- **C.** Limitar el transitorio inductivo al desconectar la bobina.
- **D.** Invertir la polaridad de la carga.

**Respuesta correcta: C. Limitar el transitorio inductivo al desconectar la bobina.**

**Explicación:** El diodo proporciona un camino para la corriente inductiva y limita el pico de tensión al apagar la bobina.

> **Tu respuesta (correcta):** C. Limitar el transitorio inductivo al desconectar la bobina.

---

### 19. Sensores · Temperatura (pregunta global 199)

¿Cuál es la característica principal de un termistor NTC?

- **A.** Genera pulsos digitales.
- **B.** Aumenta su resistencia al calentarse.
- **C.** Mantiene su resistencia constante.
- **D.** Disminuye su resistencia al calentarse.

**Respuesta correcta: D. Disminuye su resistencia al calentarse.**

**Explicación:** NTC significa Negative Temperature Coefficient: coeficiente de temperatura negativo.

> **Tu respuesta (correcta):** D. Disminuye su resistencia al calentarse.

---

### 20. Inyección directa (pregunta global 200)

¿Dónde está situado el extremo de pulverización de un inyector de inyección directa naftera?

- **A.** Antes de la mariposa.
- **B.** En la cámara de combustión.
- **C.** En el conducto de escape.
- **D.** En el cuerpo del regulador de presión.

**Respuesta correcta: B. En la cámara de combustión.**

**Explicación:** La inyección directa introduce el combustible directamente dentro del cilindro.

> **Tu respuesta (correcta):** B. En la cámara de combustión.

---

### 21. Encendido · Avance (pregunta global 201)

Si una ECU atrasa el encendido para controlar la detonación, ¿qué modifica?

- **A.** El instante de producción de la chispa.
- **B.** La relación de espiras.
- **C.** La resistencia del secundario.
- **D.** El orden de encendido.

**Respuesta correcta: A. El instante de producción de la chispa.**

**Explicación:** Atrasar el encendido significa producir la chispa más tarde respecto de la posición angular del cigüeñal.

> **Tu respuesta (correcta):** A. El instante de producción de la chispa.

---

### 22. Emisiones (pregunta global 202)

¿Qué componente almacena los vapores de combustible procedentes del tanque?

- **A.** Catalizador.
- **B.** Válvula EGR.
- **C.** Cánister.
- **D.** Sensor MAF.

**Respuesta correcta: C. Cánister.**

**Explicación:** El cánister utiliza carbón activado para almacenar temporalmente los vapores del combustible.

> **Tu respuesta (correcta):** C. Cánister.

---

### 23. Inyección · Mezcla (pregunta global 203)

¿Qué significa que una mezcla sea pobre?

- **A.** Que tiene exceso relativo de combustible.
- **B.** Que carece completamente de oxígeno.
- **C.** Que lambda es necesariamente cero.
- **D.** Que tiene exceso relativo de aire.

**Respuesta correcta: D. Que tiene exceso relativo de aire.**

**Explicación:** Una mezcla pobre contiene más aire respecto del combustible que la relación estequiométrica. Lambda es mayor que 1.

> **Tu respuesta (correcta):** D. Que tiene exceso relativo de aire.

---

### 24. Encendido · Instrumental (pregunta global 204)

¿Cómo se mide normalmente la resistencia del primario de una bobina convencional, desconectada y desenergizada?

- **A.** Entre 4 y 31.
- **B.** Entre 15 y 1.
- **C.** Entre 30 y 87.
- **D.** Entre 85 y 86.

**Respuesta correcta: B. Entre 15 y 1.**

**Explicación:** Los bornes 15 y 1 corresponden a los extremos del devanado primario convencional.

> **Tu respuesta (correcta):** B. Entre 15 y 1.

---

### 25. Siglas · IAC (pregunta global 205)

¿Qué significa IAC en un sistema de control de ralentí?

- **A.** Idle Air Control.
- **B.** Ignition Advance Circuit.
- **C.** Injector Activation Control.
- **D.** Intake Absolute Compression.

**Respuesta correcta: A. Idle Air Control.**

**Explicación:** Idle Air Control: control del aire de ralentí, frecuentemente mediante una válvula de derivación.

> **Tu respuesta (correcta):** A. Idle Air Control.

---

### 26. Diagnóstico · Inyectores (pregunta global 206)

¿Qué puede provocar un inyector que gotea después de detener el motor?

- **A.** Un aumento del avance.
- **B.** Una pérdida de señal CKP.
- **C.** Una caída de la presión residual de combustible.
- **D.** Un aumento de resistencia del TPS.

**Respuesta correcta: C. Una caída de la presión residual de combustible.**

**Explicación:** La fuga del inyector puede permitir que disminuya la presión residual de la rampa.

> **Tu respuesta (correcta):** C. Una caída de la presión residual de combustible.

---

### 27. Sensores · Mariposa (pregunta global 207)

¿Para qué utiliza la ECU dos pistas o señales de posición en una mariposa motorizada?

- **A.** Para duplicar la tensión de batería.
- **B.** Para medir la presión de escape.
- **C.** Para aumentar directamente su velocidad.
- **D.** Para comprobar la coherencia de ambas mediciones.

**Respuesta correcta: D. Para comprobar la coherencia de ambas mediciones.**

**Explicación:** La redundancia permite detectar discrepancias y aplicar estrategias de seguridad.

> **Tu respuesta (correcta):** D. Para comprobar la coherencia de ambas mediciones.

---

### 28. Encendido · Bujías (pregunta global 208)

¿Qué determina principalmente el grado térmico de una bujía?

- **A.** La cantidad de espiras de la bobina.
- **B.** Su capacidad de disipar calor hacia la tapa de cilindros.
- **C.** La frecuencia del CKP.
- **D.** La duración del pulso de inyección.

**Respuesta correcta: B. Su capacidad de disipar calor hacia la tapa de cilindros.**

**Explicación:** El grado térmico está relacionado con la capacidad de transferir calor, no con la tensión de la chispa.

> **Tu respuesta (correcta):** B. Su capacidad de disipar calor hacia la tapa de cilindros.

---

### 29. Emisiones · Catalizador (pregunta global 209)

¿Qué contaminantes trata principalmente un catalizador de tres vías?

- **A.** CO, HC y NOx.
- **B.** CO₂, O₂ y N₂.
- **C.** Agua, oxígeno y nitrógeno.
- **D.** Vapores del tanque exclusivamente.

**Respuesta correcta: A. CO, HC y NOx.**

**Explicación:** El catalizador de tres vías oxida monóxido de carbono e hidrocarburos y reduce los óxidos de nitrógeno.

> **Tu respuesta (correcta):** A. CO, HC y NOx.

---

### 30. Diagnóstico integral (pregunta global 210)

Una fuga de admisión introduce aire no medido en un motor con MAF. En lazo cerrado, ¿qué corrección inmediata debería realizar la ECU si detecta mezcla pobre?

- **A.** STFT negativo.
- **B.** Reducir el combustible.
- **C.** STFT positivo.
- **D.** Atrasar permanentemente el encendido.

**Respuesta correcta: C. STFT positivo.**

**Explicación:** Pobre significa que falta combustible respecto del aire presente. La ECU intenta agregarlo mediante STFT positivo.

> **Tu respuesta (correcta):** C. STFT positivo.

---

