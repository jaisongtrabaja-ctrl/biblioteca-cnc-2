# biblioteca-cnc-2
Biblioteca de anotaciones CNC Fanuc, desbaste, rampas, radios y trigonometría aplicada. 2
📘 GUÍA ORGANIZADA – CICLO G76, ROSCADO Y ACABADO
(Control Fanuc vs HNC)

1️⃣ CICLO DE ACABADO (G70) DESPUÉS DEL DESBASTE
El ciclo de acabado siempre se hace después de un ciclo de desbaste.
No se puede meter un ciclo de acabado sin haber hecho desbaste primero.

Secuencia correcta:
Primero: Desbaste con G71
Luego: Cambio de herramienta de acabado
Después: Ciclo G70 para eliminar sobrematerial

Ejemplo:
```
M06 T0202              (Cambio a herramienta de acabado)
M03 S2000              (Aumentar RPM para mejor acabado)
G00 X76 Z2             (Posicionar en coordenada inicial)
G70 P10 Q50            (Ciclo de acabado con mismas líneas P y Q)
```

Ventaja importante:
El ciclo G70 usa automáticamente las líneas que programaste para desbaste.
No necesitas reprogramar la geometría.
Solo 2 líneas: Una para desbaste (G71), una para acabado (G70).

2️⃣ DIFERENCIA FANUC vs HNC EN ACABADO

Control Fanuc:
✅ Tiene ciclo de acabado independiente (G70)
✅ Permite cambiar de herramienta para acabado
✅ Mejor terminación en trabajos exigentes
✅ El G70 hace solo pasadas de acabado

Control HNC:
⚠️ NO tiene ciclo de acabado independiente
⚠️ El ciclo G71 hace desbaste Y acabado con la MISMA herramienta
✅ Ventaja: Menos pasos de programación
❌ Desventaja: Acabado limitado por herramienta de desbaste

En HNC, si necesitas acabado muy fino:
Programa desbaste con G71
Luego programa manualmente el perfil línea por línea con herramienta de acabado

3️⃣ INTRODUCCIÓN AL CICLO G76 – ROSCADO

Datos importantísimos que DEBES conocer ANTES de roscar:
Diámetro nominal de la rosca (M14, M16, etc.)
Paso de la rosca (distancia entre hilos)
Altura del filete (lo que mide de alto cada hilo)
Diámetro del fondo (donde llega la herramienta)
Longitud de la rosca (cuántos mm va a tener)

Si no tienes estos datos, no puedes programar.
La mayoría de estos datos requieren cálculo.

4️⃣ NOMENCLATURA DE ROSCAS

Roscas Métricas (Sistema Internacional)

Designación: M14 x 1.5
M = Métrica
14 = Diámetro nominal en milímetros
1.5 = Paso en milímetros (distancia entre un hilo y el siguiente)

Pasos comunes en métrico:
0.5, 0.75, 1.0, 1.25, 1.5, 1.75, 2.0 milímetros

Ejemplos:
M14 x 1.5 = Rosca de 14 mm de diámetro, paso de 1.5 mm
M16 x 2.0 = Rosca de 16 mm de diámetro, paso de 2.0 mm

Si vas a una ferretería y pides un tornillo de M10:
Lo mides con pie de rey
Mide 10 mm de diámetro en la rosca
Eso es un M10

Roscas en Pulgadas (Sistema Imperial)

Designación: 1/2" - 13 TPI
1/2" = Diámetro nominal en pulgadas
13 = Número de hilos por pulgada (TPI = Threads Per Inch)
Significa que en una pulgada caben 13 hilos

Ejemplos:
1/2" - 13 TPI (diámetro media pulgada, 13 hilos por pulgada)
3/8" - 16 TPI (diámetro tres octavos, 16 hilos por pulgada)

Conversión de Pulgadas a Milímetros:
Si programa en milímetros, tienes que convertir.

Diámetro:
1/2" = 12.7 mm
3/8" = 9.525 mm

Paso (desde TPI):
Paso en mm = 25.4 ÷ (número de TPI)

Ejemplo: 1/2" - 13 TPI
Diámetro: 1/2" = 12.7 mm
Paso: 25.4 ÷ 13 = 1.95 mm (aproximadamente)

Si programas empulgadas en un sistema que usa pulgadas, no hay problema.
Pero si programas en milímetros, debes convertir TODO a milímetros.

5️⃣ CÁLCULO DE PARÁMETROS – EJEMPLO M14 x 1.5

Lo que te dan:
Diámetro nominal = M14 (14 milímetros)
Paso = 1.5 milímetros

Lo que tienes que calcular:

Altura del filete (H):
Fórmula: H = 0.6495 × Paso
H = 0.6495 × 1.5 = 0.97 milímetros

En términos prácticos, es casi 1 milímetro.
El valor exacto es 0.97 mm, pero puedes aproximar a 1 mm en casos reales.

Diámetro del fondo (Df):
Este es el diámetro mínimo, como si quitaras los hilos y dejaras solo el núcleo.

Fórmula: Df = Diámetro nominal − (2 × H)
Por qué 2 × H? Porque hay altura arriba Y altura abajo de la rosca.

Df = 14 − (2 × 0.97)
Df = 14 − 1.94
Df = 12.06 milímetros

Longitud de la rosca (L):
NO se calcula. Se determina del plano técnico.

Pero hay algo importante:
Si hay una pared o escalón cercano, debes dejar desahogo.
Normalmente se deja 2 mm antes de que la herramienta choque.

Ejemplo:
El plano dice: rosca hasta 30 mm
Hay un escalón a los 30 mm
Entonces programas la rosca solo hasta 28 mm (30 - 2 desahogo)
Para que la herramienta pueda devolver sin problemas

6️⃣ ESTRUCTURA DEL CICLO G76 – DOS LÍNEAS

Primera línea:
G76 P(M)(R)(A) Q(valor) R(valor)

Segunda línea:
G76 X(diámetro) Z(longitud) R(ángulo) Q(profundidad) F(paso)

Primera línea explícita:

P = seis números pegados
Los dos primeros = M (número de pasadas de acabado)
Los dos siguientes = R (ángulo de salida/chaflán)
Los dos últimos = A (ángulo de la rosca)

Q = en micras (mínimo volumen de corte)
R = en micras (sobrematerial de acabado)

Ejemplo:
G76 P020060 Q50 R50

P020060 significa:
02 = dos pasadas de acabado
00 = sin chaflán (la rosca termina recto)
60 = ángulo de 60 grados (estándar para roscas métricas triangulares)

Q50 = 50 micras = 0.05 milímetros (mínimo volumen de corte)
R50 = 50 micras = 0.05 milímetros (sobrematerial para acabado)

Segunda línea explícita:

X = diámetro del fondo (en milímetros, NO en micras)
Z = longitud donde termina la rosca (en milímetros, negativo)
R = ángulo cónico de la rosca (0 = recta, para roscas especiales)
Q = profundidad máxima de la primera pasada (en micras)
F = paso de la rosca (en milímetros)

Ejemplo:
G76 X12.06 Z-28 R0 Q200 F1.5

X12.06 = llegar hasta diámetro del fondo (12.06 mm)
Z-28 = rosca que termina a 28 mm hacia atrás
R0 = rosca recta, sin inclinación
Q200 = primera pasada es de 0.2 mm (200 micras)
F1.5 = paso de la rosca es 1.5 mm

7️⃣ CONVERSIÓN MILÍMETROS A MICRAS – LO MÁS IMPORTANTE

En Fanuc, algunos parámetros se meten en MICRAS, no en milímetros.
Una micra = 0.001 milímetros

Conversión simple:
Micras = Milímetros × 1000

Ejemplos:
0.05 mm = 50 micras
0.1 mm = 100 micras
0.2 mm = 200 micras
0.97 mm = 970 micras (altura de nuestra rosca)
1.0 mm = 1000 micras

Dónde se meten en micras en G76:
Q en primera línea = mínimo volumen de corte
R en primera línea = sobrematerial de acabado
Q en segunda línea = profundidad máxima de primera pasada
P en segunda línea = altura del filete

DÓNDE NO se meten en micras:
X en segunda línea = milímetros
Z en segunda línea = milímetros
F en segunda línea = milímetros

Si te confundes, usa calculadora:
Quiero dejar 0.05 mm de sobrematerial
0.05 × 1000 = 50 micras
¿En micras? Sí, entonces R50

Quiero primera pasada de 0.2 mm
0.2 × 1000 = 200 micras
¿En micras? Sí, entonces Q200

8️⃣ POSICIONAMIENTO PREVIO – PUNTO CRÍTICO

Antes de ejecutar G76, la herramienta debe estar en posición específica.

Regla:
G00 X(diámetro nominal + pequeño margen) Z(3 a 5 mm antes)

Ejemplo:
G00 X15 Z3

X15 significa:
Diámetro nominal es 14 mm
Pero posicionas en 15 mm
Un milímetro más, para que la herramienta tenga espacio de entrada

Z3 significa:
Posicionas 3 milímetros antes de donde empieza la rosca
La herramienta entra suavemente

⚠️ PUNTO CRÍTICO:
Si te posicionas mal:
La herramienta no llegará al diámetro correcto
O vas a chocar con la pieza
El ciclo G76 depende de este posicionamiento inicial

9️⃣ PARÁMETRO Q EN SEGUNDA LÍNEA – PROFUNDIDAD DE CORTE

Aquí es donde muchos se confunden.

La profundidad NO es constante.

Primera pasada: Profundidad máxima (ej: 200 micras)
Segunda pasada: Menos (ej: 180 micras)
Tercera pasada: Menos (ej: 100 micras)
Cuarta pasada: Mínima (ej: 50 micras)

¿Por qué disminuye?

La herramienta entra poco a poco en el filete de la rosca.
Cada vez que entra más, el área de corte aumenta.
Si la profundidad fuera siempre igual, la herramienta sufriría más carga.
Por eso disminuye la profundidad progresivamente.

Gráfica mental:
1ª pasada entra poco: ████ (200 micras)
2ª pasada entra más:  ███  (180 micras)
3ª pasada entra más:  ██   (100 micras)
4ª pasada entra todo:  █    (50 micras)

El control calcula automáticamente todo esto.
Tú solo dices: profundidad máxima = 200 micras, mínima = 50 micras.
El control se encarga de distribuir las pasadas.

Para M14 x 1.5:
Profundidad máxima (Q en segunda línea) = 200 micras
Profundidad mínima (parte de Q en primera línea) = 50 micras

🔟 PARÁMETRO F – PASO = AVANCE

Aquí hay un cambio importante vs desbaste.

En G71 (desbaste):
F = avance por revolución (cuánto avanza en Z por cada vuelta)

En G76 (roscado):
F = PASO EXACTO de la rosca (no es avance, es el paso de rosca)

Ejemplo M14 x 1.5:
F1.5

Significa:
Por cada revolución completa del husillo, la herramienta avanza 1.5 mm.
Esto genera un hilo cada 1.5 mm.

La herramienta está sincronizada con el husillo.
Si la rosca tiene paso 1.5, programas F1.5.
Si la rosca tiene paso 2.0, programas F2.0.

Simplifícate:
F = Paso de la rosca (punto).

1️⃣1️⃣ ROSCAS CÓNICAS – PARÁMETRO R EN SEGUNDA LÍNEA

Normalmente las roscas son rectas.
Pero hay roscas cónicas.

Cuándo se usan roscas cónicas:
Tuberías (NPT – National Pipe Thread)
Industria petrolera (conexiones de pozo)
Lugares donde debe sellar sin teflón

Cómo programar:

Si rosca recta:
R0 (cero grados)

Si rosca cónica:
R2 (ejemplo: 2 grados de conicidad)
R3, R4, depende del tipo de rosca

En la mayoría de casos de torno CNC, programas R0.

1️⃣2️⃣ PROGRAMA COMPLETO ROSCADO M14 x 1.5

Resumen de cálculos:
Diámetro nominal: 14 mm
Paso: 1.5 mm
Altura filete: 0.97 mm → 970 micras
Diámetro del fondo: 12.06 mm
Longitud rosca: 28 mm (con desahogo de 2 mm)

Código completo:

```
(ROSCADO M14 x 1.5)
(Después de desbaste y acabado)

T0303                    ; Herramienta de roscado
M03 S500                 ; 500 RPM (una tercera parte de desbaste)
G00 X15 Z3               ; Posición inicial

(Primera línea G76 – Parámetros de rosca)
G76 P020060 Q50 R50

(Segunda línea G76 – Geometría)
G76 X12.06 Z-28 R0 Q200 F1.5

G00 X100 Z100            ; Alejar herramienta
M05                      ; Apagar husillo
M30                      ; Fin de programa
```

Explicación línea por línea:

T0303 = Herramienta de roscado (T03, inserto 03)

M03 S500 = Encender husillo, 500 revoluciones (para roscado es baja velocidad)

G00 X15 Z3 = Ir rápido a diámetro 15 mm, altura Z 3 mm

G76 P020060 Q50 R50:
P020060 = 2 pasadas acabado, sin chaflán, ángulo 60°
Q50 = mínimo volumen 50 micras
R50 = sobrematerial 50 micras

G76 X12.06 Z-28 R0 Q200 F1.5:
X12.06 = diámetro del fondo
Z-28 = termina a 28 mm hacia atrás
R0 = rosca recta
Q200 = profundidad máxima 0.2 mm
F1.5 = paso 1.5 mm

1️⃣3️⃣ EJEMPLO CON OTRA ROSCA – M16 x 2.0

Datos:
Diámetro nominal: 16 mm
Paso: 2.0 mm

Cálculos:
Altura: H = 0.6495 × 2.0 = 1.30 mm (1300 micras)
Diámetro fondo: Df = 16 − (2 × 1.30) = 13.40 mm

Código:
```
G76 P020060 Q50 R50
G76 X13.40 Z-28 R0 Q200 F2.0
```

Lo único que cambia:
X ahora es 13.40 (antes era 12.06)
F ahora es 2.0 (antes era 1.5)

El resto es igual.

1️⃣4️⃣ CHECKLIST ANTES DE ROSCAR

Antes de ejecutar cualquier ciclo G76:

✅ Material preparado al diámetro nominal correcto
✅ Herramienta de roscado montada
✅ RPM bajas (una tercera parte de desbaste)
✅ Altura de filete calculada
✅ Altura convertida a micras
✅ Diámetro del fondo calculado
✅ Longitud de rosca del plano (con desahogo si hay escalón)
✅ Posicionamiento: X a diámetro+margen, Z a 3 mm antes
✅ Parámetro F = paso exacto
✅ Verificar si es control Fanuc, HNC, etc.

🧠 RESUMEN CONCEPTUAL

El ciclo G76 automatiza completamente el roscado.
Solo necesitas 2 líneas de código.

Pero los cálculos previos son críticos:
Altura del filete
Diámetro del fondo
Conversión a micras
Posicionamiento correcto

El 90% del trabajo es el cálculo previo.
El ciclo G76 hace el resto automáticamente.

Roscas rectas = R0
Roscas cónicas = R seguido del ángulo

Primera línea = parámetros de rosca
Segunda línea = geometría de corte

Con estos datos dominas el G76.

Nota: Estos procedimientos aplican a controles Fanuc estándar.
Siempre verifica el manual de tu máquina.
