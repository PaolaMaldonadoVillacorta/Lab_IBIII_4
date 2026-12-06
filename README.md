# Filtro Activo Pasa-Bajos Sallen-Key — Respuesta en Frecuencia para el Filtrado de Bioseñales

**Informe de Laboratorio N.º 4 — Instrumentación Biomédica III**  
*Escuela Profesional de Ingeniería Biomédica — Universidad Nacional Mayor de San Marcos (UNMSM)*  
*Modalidad: simulación en LTspice*

---

## 1. Resumen

En esta experiencia se simuló en **LTspice 26.1.1** un filtro activo pasa-bajos **Sallen-Key** de segundo orden y ganancia unitaria, con $R_1 = R_2 = 13\text{ k}\Omega$, $C_1 = 220\text{ nF}$ y $C_2 = 100\text{ nF}$ (grupo G05). Los parámetros teóricos son $f_0 = 82.54\text{ Hz}$, $Q = 0.7416$ y una frecuencia de corte a −3 dB de **$f_c = 86.37\text{ Hz}$**.

La respuesta en frecuencia se midió con un barrido punto a punto de 11 frecuencias entre 10 Hz y 1 kHz mediante análisis transitorio (`.tran` + `.meas`), y se contrastó con el análisis AC (`.ac dec 200 1 10k`). La diferencia máxima entre ambos métodos fue de **0.01 dB**, la frecuencia de corte obtenida con el análisis AC fue de **86.37 Hz** (fase −93.8°) y la pendiente en la banda de rechazo fue de **−40.03 dB/década**, como corresponde a un filtro de segundo orden.

---

## 2. Objetivos

**Objetivo general:** obtener, mediante simulación en LTspice, la curva de respuesta en frecuencia de un filtro activo pasa-bajos Sallen-Key de segundo orden y determinar su frecuencia de corte.

**Objetivos específicos:**

* Calcular $f_0$, $Q$ y $f_c$ teóricas con la resistencia asignada al grupo.
* Medir la ganancia en once frecuencias entre 10 Hz y 1 kHz, a partir de las amplitudes de entrada y salida.
* Construir la curva de ganancia en dB, determinar la frecuencia de corte medida y verificarla con el análisis AC.

---

## 3. Diagrama de Bloques y Arquitectura del Sistema

Una fuente senoidal V1 (0.5 V de amplitud, 10 Hz – 1 kHz en `.tran`; 1 V en `.ac`) alimenta la red RC selectiva ($R_1 = R_2 = 13\text{ k}\Omega$, $C_1 = 220\text{ nF}$, $C_2 = 100\text{ nF}$). El seguidor de tensión (U1, UniversalOpAmp2) cierra la realimentación positiva a través de C1 y alimenta los análisis transitorio (`.meas`) y en frecuencia (`.ac`). La alimentación es dual, $\pm 12\text{ V}$.

![Diagrama de bloques](imagenes/fig01_diagrama_bloques.png)
*Figura 1. Diagrama de bloques funcional del filtro y de su evaluación mediante análisis transitorio y en frecuencia en LTspice.*

---

## 4. Esquemático en LTspice

![Esquemático LTspice](imagenes/fig02_esquematico_ltspice.png)
*Figura 2. Esquemático del filtro Sallen-Key de segundo orden en LTspice, con directivas de análisis transitorio y medición.*

La función de transferencia del filtro de ganancia unitaria es:

$$H(s) = \frac{1}{s^2 R_1 R_2 C_1 C_2 + s\,C_2 (R_1 + R_2) + 1}$$

Con $R_1 = R_2 = R$:

$$f_0 = \frac{1}{2\pi R\sqrt{C_1 C_2}}, \qquad Q = \frac{1}{2}\sqrt{\frac{C_1}{C_2}}$$

---

## 5. Cálculos Teóricos (Etapa A)

| $R$ (kΩ) | $f_0$ (Hz) | $Q$ | $f_c$ teórica (Hz) | $k = f_0/f_c$ |
| :---: | :---: | :---: | :---: | :---: |
| 13 | 82.54 | 0.7416 | **86.37** | 0.9556 |

Como $Q \neq 0.7071$, la frecuencia de corte no coincide con $f_0$ y se obtiene con $a = 1 - \frac{1}{2Q^2} = 0.0909$:

$$f_c = f_0\sqrt{a + \sqrt{a^2 + 1}} = 86.37\text{ Hz}$$

**Frecuencias de evaluación alrededor de $f_c$:** $0.5 f_c = 43.19$ Hz, $0.9 f_c = 77.74$ Hz, $1.1 f_c = 95.01$ Hz y $2 f_c = 172.75$ Hz.

### Verificación con la calculadora de Wilaeba Electrónica

| Aproximación | $Q$ | $k$ | $R$ (kΩ) | $C_2$ (nF) |
| :--- | :---: | :---: | :---: | :---: |
| Usuario | 0.7416 | 0.9556 | 13.00 | 100.00 |
| Butterworth | 0.7071 | 1.0000 | 11.84 | 110.00 |

Para obtener $Q = 0.7071$ con $C_1 = 220\text{ nF}$ fijo, la herramienta sube $C_2$ a 110 nF y baja $R$ a 11.84 kΩ, de modo que se conserva $f_c = 86.37\text{ Hz}$.

![Calculadora Butterworth](imagenes/fig03_calculadora_butterworth.png)
*Figura 3. Verificación teórica de parámetros para la aproximación Butterworth.*

![Calculadora usuario](imagenes/fig04_calculadora_usuario.png)
*Figura 4. Verificación teórica de parámetros para la configuración asignada de usuario.*

---

## 6. Barrido Punto a Punto con Análisis Transitorio (Etapa B)

**Configuración:** fuente `SINE(0 0.5 f)` (1 V$_{pp}$ nominal), $T_{stop} = \max(20/f,\ 0.2\text{ s})$, paso máximo $1/(100f)$ y `.options plotwinsize=0`. Las amplitudes $V_{in,pp}$ y $V_{out,pp}$ se midieron con `.meas TRAN ... PP` sobre los últimos 5 ciclos de cada simulación.

### Ensayo inicial a 10 Hz

![Esquemático 10 Hz](imagenes/fig05_esquematico_10Hz.png)
*Figura 5. Esquemático de la Etapa A configurado para el ensayo inicial a f = 10 Hz.*

![Log 10 Hz](imagenes/fig06_log_10Hz.png)
*Figura 6. Registro de resultados (SPICE Error Log) del análisis transitorio a f = 10 Hz.*

![Formas de onda 10 Hz](imagenes/fig07_formas_onda_10Hz.png)
*Figura 7. Formas de onda V(in) y V(out) en régimen estacionario a 10 Hz.*

### Resultados del barrido

| f (Hz) | $V_{in,pp}$ (V) | $V_{out,pp}$ (V) | $G$ | $G_{dB}$ (dB) | $G_{dB}$ curva AC (dB) | Diferencia (dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 10 | 1.0000 | 1.0008 | 1.0008 | 0.01 | 0.01 | 0.00 |
| 20 | 0.9998 | 1.0036 | 1.0038 | 0.03 | 0.03 | 0.00 |
| 50 | 0.9997 | 0.9675 | 0.9679 | −0.28 | −0.29 | 0.01 |
| 100 | 0.9998 | 0.5882 | 0.5883 | −4.61 | −4.61 | 0.00 |
| 200 | 1.0000 | 0.1703 | 0.1703 | −15.37 | −15.37 | 0.00 |
| 500 | 0.9996 | 0.0273 | 0.0273 | −31.28 | −31.27 | 0.00 |
| 1000 | 0.9998 | 0.0068 | 0.0068 | −43.33 | −43.33 | 0.00 |
| 0.5·$f_c$ = 43.19 | 1.0000 | 0.9876 | 0.9876 | −0.11 | −0.11 | 0.00 |
| 0.9·$f_c$ = 77.74 | 1.0000 | 0.7841 | 0.7841 | −2.11 | −2.11 | 0.00 |
| 1.1·$f_c$ = 95.01 | 1.0000 | 0.6303 | 0.6303 | −4.01 | −4.00 | −0.01 |
| 2·$f_c$ = 172.75 | 1.0000 | 0.2269 | 0.2269 | −12.88 | −12.88 | 0.00 |

**Punto de control:** en 10 Hz la ganancia es 1.0008 (dentro de 0.99–1.01). La ganancia llega a un ligero máximo de 1.0038 a 20 Hz (sobreimpulso propio de $Q = 0.7416$), después decrece de forma monótona y sin recorte de la salida. El cruce por −3 dB ocurre entre 77.74 Hz (−2.11 dB) y 95.01 Hz (−4.01 dB), cerca de 86.4 Hz.

### Evidencia de cada frecuencia (esquemático + SPICE Error Log)

| 20 Hz | 0.5·$f_c$ = 43.19 Hz |
| :---: | :---: |
| ![20 Hz](imagenes/fig08_20Hz.png) | ![43.19 Hz](imagenes/fig09_43-19Hz_0-5fc.png) |
| *Figura 8* | *Figura 9* |

| 50 Hz | 0.9·$f_c$ = 77.74 Hz |
| :---: | :---: |
| ![50 Hz](imagenes/fig10_50Hz.png) | ![77.74 Hz](imagenes/fig11_77-74Hz_0-9fc.png) |
| *Figura 10* | *Figura 11* |

| 1.1·$f_c$ = 95.01 Hz | 100 Hz |
| :---: | :---: |
| ![95.01 Hz](imagenes/fig12_95-01Hz_1-1fc.png) | ![100 Hz](imagenes/fig13_100Hz.png) |
| *Figura 12* | *Figura 13* |

| 2·$f_c$ = 172.75 Hz | 200 Hz |
| :---: | :---: |
| ![172.75 Hz](imagenes/fig14_172-75Hz_2fc.png) | ![200 Hz](imagenes/fig16_200Hz.png) |
| *Figura 14* | *Figura 16* |

| 500 Hz | 1000 Hz |
| :---: | :---: |
| ![500 Hz](imagenes/fig17_500Hz.png) | ![1000 Hz](imagenes/fig18_1000Hz.png) |
| *Figura 17* | *Figura 18* |

![Formas de onda 172.75 Hz](imagenes/fig15_formas_onda_172-75Hz.png)
*Figura 15. Formas de onda V(in) y V(out) en régimen estacionario a 2·$f_c$ = 172.75 Hz (salida atenuada y desfasada).*

---

## 7. Curva de Respuesta y Verificación con Análisis AC (Etapa C)

**Configuración:** V1 con `AC 1 0` y directiva `.ac dec 200 1 10k` (200 puntos por década, de 1 Hz a 10 kHz). La frecuencia de corte y las ganancias de referencia se obtuvieron con directivas `.meas AC` y con los cursores del visor de formas de onda.

![Curva AC](imagenes/fig19_curva_bode_AC.png)
*Figura 19. Diagrama de Bode (magnitud y fase) de V(out) obtenido con el análisis AC.*

![Cursor fc](imagenes/fig20_cursor_fc_AC.png)
*Figura 20. Cursor sobre la frecuencia de corte: 86.52 Hz, −3.03 dB, fase −93.99°.*

![Cursores pendiente](imagenes/fig21_cursores_pendiente.png)
*Figura 21. Cursores a 300.84 Hz (−22.43 dB) y 3.0045 kHz (−62.44 dB): pendiente de −40.01 dB/década.*

![Esquemático AC](imagenes/fig22_esquematico_AC_y_meas.png)
*Figura 22. Esquemático con análisis AC y resultados de las directivas `.meas AC`.*

**Resultados de `.meas AC`:**

| Medición | Valor |
| :--- | :--- |
| $G_0$ (a 1 Hz) | −0.0003 dB |
| $f_c$ ($G_0/\sqrt{2}$) | 86.3720 Hz |
| Fase en $f_c$ | −93.8° |
| $G$ a 300 Hz | −22.38 dB |
| $G$ a 3 kHz | −62.42 dB |
| Pendiente (300 Hz – 3 kHz) | −40.03 dB/década |

**Punto de control:** la diferencia máxima entre el análisis transitorio y el AC fue de 0.01 dB, muy inferior al margen de 0.5 dB. La pendiente de −40.03 dB/década confirma el comportamiento de segundo orden ($-20n$ dB/década con $n = 2$).

---

## 8. Resultados y Discusión

> Las Tablas 4 y 5 estaban vacías en la versión del informe usada para este README. Los valores siguientes se calcularon a partir de los datos de la Tabla 3 y de la función de transferencia del circuito.

### Frecuencia de corte y pendiente

| Magnitud | Valor | Referencia |
| :--- | :---: | :---: |
| $f_c$ medida por interpolación log-lineal (77.74 – 95.01 Hz) | ≈ 85.5 Hz | $f_c$ teórica: 86.37 Hz |
| $f_c$ medida con análisis AC (`.meas`) | 86.37 Hz | — |
| Error porcentual de $f_c$ (interpolación) | ≈ −1.0 % | — |
| Pendiente entre 500 Hz y 1000 Hz | −40.03 dB/década | −40 dB/década |

### Ganancia a frecuencias de interés

| f (Hz) | $G$ (dB), curva AC | $G$ (lineal) |
| :---: | :---: | :---: |
| 40 | −0.05 | 0.994 |
| 150 | −10.53 | 0.297 |
| 500 | −31.27 | 0.0273 |

### Idoneidad según la bioseñal

* **ECG de monitoreo (~40 Hz):** adecuado. Pasa los 40 Hz con una atenuación de solo 0.05 dB y atenúa con fuerza el ruido de mayor frecuencia.
* **ECG diagnóstico (≥ 150 Hz):** no adecuado. A 150 Hz la señal ya se atenúa 10.5 dB (ganancia 0.30), con lo que se distorsionan las componentes rápidas del QRS.
* **EMG de superficie (~500 Hz):** no adecuado. A 500 Hz la atenuación es de 31.3 dB, por lo que se pierde casi toda la banda útil del EMG.

---

## 9. Cuestionario (resumen)

1. **Butterworth exacto con $R = 13\text{ k}\Omega$ y $C_2 = 100\text{ nF}$:** se requiere $C_1 = 2C_2 = 200\text{ nF}$, con lo que $f_c = f_0 \approx 86.6\text{ Hz}$.
2. **Sallen-Key vs. MFB:** el Sallen-Key usa 1 op-amp, 2 R y 2 C (ganancia unitaria), es no inversor y tiene baja sensibilidad con $Q$ bajo. El MFB usa 3 R y 2 C, es inversor y es preferible para $Q$ alto.
3. **Butterworth con $f_c = 150\text{ Hz}$ y ≥ 40 dB a 500 Hz:** orden mínimo $n = 4$ (≈ 41.8 dB), implementado con dos etapas Sallen-Key en cascada ($Q_1 = 0.541$, $Q_2 = 1.307$), con la etapa de menor $Q$ primero.
4. **Filtro analógico con convertidores sigma-delta:** sigue siendo necesario para evitar el aliasing alrededor de múltiplos de $f_s$, limitar el ruido fuera de banda, proteger la banda de transición y conservar el rango dinámico del modulador.

---

## 10. Conclusiones

> Esta sección estaba sin redactar en el informe; el siguiente texto es una propuesta basada en los resultados.

* El filtro Sallen-Key con $R = 13\text{ k}\Omega$, $C_1 = 220\text{ nF}$ y $C_2 = 100\text{ nF}$ tiene $f_0 = 82.54\text{ Hz}$, $Q = 0.7416$ y $f_c = 86.37\text{ Hz}$. Al ser $Q$ ligeramente mayor que 0.7071, la respuesta presenta un pequeño sobreimpulso de 1.0038 a 20 Hz.
* El barrido de 11 puntos coincide con la curva del análisis AC con una diferencia máxima de 0.01 dB, y el cruce por −3 dB se ubica cerca de 86.4 Hz, de acuerdo con el valor teórico.
* La pendiente en la banda de rechazo es de −40.03 dB/década, lo que confirma un filtro de segundo orden.
* El filtro es adecuado como pasa-bajos de un monitor de ECG (~40 Hz), pero su corte es demasiado bajo para un ECG diagnóstico (150 Hz) o para EMG de superficie (500 Hz).

---

## 11. Software y Archivos de Simulación

| Software / modelo | Versión | Uso |
| :--- | :---: | :--- |
| LTspice | 26.1.1 | Simulaciones de las Etapas A, B y C |
| UniversalOpAmp2 | — | Modelo del amplificador operacional |

---

## 12. Referencias

* Franco, S. (2015). *Design with operational amplifiers and analog integrated circuits* (4.ª ed.). McGraw-Hill Education.
* Hermens, H. J., Freriks, B., Disselhorst-Klug, C., & Rau, G. (2000). Development of recommendations for SEMG sensors and sensor placement procedures. *Journal of Electromyography and Kinesiology, 10*(5), 361–374.
* Karki, J. (2002). *Analysis of the Sallen-Key architecture* (Application Report SLOA024B). Texas Instruments.
* Kligfield, P., et al. (2007). Recommendations for the standardization and interpretation of the electrocardiogram: Part I. *Circulation, 115*(10), 1306–1324.
* Laiton, W. (2017). *Filtro pasa bajos activo de 2do orden Sallen Key.* Wilaeba Electrónica.
* Pallás-Areny, R., & Webster, J. G. (1999). *Analog signal processing.* John Wiley & Sons.
* Webster, J. G. (Ed.). (2010). *Medical instrumentation: Application and design* (4.ª ed.). John Wiley & Sons.

---

## 13. Integrantes

* **Dávila Pucuhuayla, Jazmín Sarai** — *Código: 23190369*
* **Leon Vasquez, Jimmy Fabricio** — *Código: 23190378*
* **More Quispe, Gregory Martin** — *Código: 23190125*
* **Maldonado Villacorta, Paola Margot** — *Código: 23190124*

**Grupo:** G05 (representante: More) — **R1 = R2 asignada:** 13 kΩ  
**Docente:** Dra. María Elisia Armas Alvarado  
**Curso:** Instrumentación Biomédica III — Universidad Nacional Mayor de San Marcos (UNMSM)  
**Fecha de entrega:** 05/12/2026
