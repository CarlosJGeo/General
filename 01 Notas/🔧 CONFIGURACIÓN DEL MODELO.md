🔧 CONFIGURACIÓN DEL MODELO
Variables de entrada:
Diámetros del pilote: Lista de valores (diametros)

Valores de alfa: Coeficientes usados para obtener el tope estructural: tope = alfa * diámetro²

Factor de seguridad (FS):

Largo plazo: 3

Corto plazo: 2

Profundidades de cálculo: Desde una longitud inicial hasta una longitud máxima, con cierto intervalo

Nivel freático (NF)

Datos de entrada por estrato: Cada fila del dataframe incluye:

Espesor

Tipo de suelo (granular o cohesivo)

Densidad (γ)

Ángulo de fricción φ y/o cohesión no drenada Cu

Alfa (cuando sea necesario)

🔄 ITERACIONES A REALIZAR
Por cada combinación de:

Diámetro d

Alfa α

Condición de carga:

Largo plazo

Corto plazo

⚙️ RAZONAMIENTO DE CÁLCULO
1. Construcción del perfil estratigráfico
A partir del espesor acumulado, generamos el perfil completo con profundidad inicial y final de cada estrato.

2. Tope estructural
Se calcula como:

ini
Copiar
Editar
tope = α × d²
3. Recorrido a lo largo del pilote
Para cada longitud de pilote L, desde 0 hasta L_max, en pasos de intervalo:

🔸 A. Resistencia por fuste
Se recorre desde z = 0 hasta z = L en tramos pequeños.

En cada z, se determina el estrato correspondiente y se calcula la resistencia unitaria por fuste τf, en función del tipo de suelo y el caso (largo o corto plazo).

Se acumula:

makefile
Copiar
Editar
Q_fuste += τf × perímetro × intervalo
🔸 B. Resistencia por punta
Se define la zona de influencia:

ini
Copiar
Editar
z_inicial = max(0, L - 6D)
z_final = L + 3D
Se recorre esa zona y se calcula qp para cada subtramo según el tipo de suelo:

En largo plazo:

qp granular si el suelo es granular.

qp cohesivo si el suelo es cohesivo.

En corto plazo:

Se usa siempre qp granular, incluso en suelos cohesivos.

Se promedia el qp y se calcula:

ini
Copiar
Editar
Q_punta = qp_prom × área_punta
🔸 C. Resistencia total y carga admisible
Resistencia total:

ini
Copiar
Editar
Q_total = Q_fuste + Q_punta
Carga admisible:

ini
Copiar
Editar
Q_admisible = Q_total / FS
4. Estructura de salida
Cada combinación (diámetro, α, L, caso) generará una fila con columnas como:

Diámetro	Longitud	α	Caso	τf media	qp promedio	Q_fuste	Q_punta	Q_total	Q_admisible

📦 Resumen del flujo del modelo
yaml
Copiar
Editar
FOR d IN diametros:
    FOR α IN alfas:
        tope_estructural = α × d²
        FOR caso IN [largo_plazo, corto_plazo]:
            FOR L IN longitudes:
                Calcular Q_fuste
                Calcular Q_punta (según caso)
                Calcular Q_total
                Calcular Q_admisible
                Guardar resultados
¿Te gustaría que ahora traduzca este razonamiento en una estructura de código base lista para completar con tus funciones de cálculo?







Tú dijiste:
Si, pero el Tope estructural se calcula así
# Cálculo del área transversal (m2)
area = [(math.pi * (d ** 2)) / 4 for d in diametro]

# Cálculo del tope estructural en Tn
Qte = [a * alfa for a in area]

# Conversión de Tn a kN (1 Tn = 9.80665 kN)
Qte_kN = [q * 9.80665 for q in Qte]


ChatGPT Plus
Perfecto, gracias por la aclaración. Entonces actualizamos el razonamiento y lo estructuramos en una base de código clara, incorporando la fórmula correcta del tope estructural en kN y el resto de condiciones.

🔁 ESQUEMA DEL FLUJO LÓGICO + ESTRUCTURA DE CÓDIGO BASE
python
Copiar
Editar
import math
import pandas as pd

# === CONFIGURACIÓN INICIAL ===
diametros = [0.65, 0.8]
alfas = [150, 200]  # Tn/m², por ejemplo
intervalo = 0.1
NF = 10  # Nivel freático (m)
L_max = 15
FS_corto = 2
FS_largo = 3

# Leer datos de estratos desde archivo
datos = pd.read_excel(input_file)  # columnas: 'espesor', 'tipo', 'γ', 'φ', 'cu', etc.

# === PREPARACIÓN DEL PERFIL DE ESTRATOS ===
datos["z_inicial"] = datos["espesor"].cumsum().shift(fill_value=0)
datos["z_final"] = datos["z_inicial"] + datos["espesor"]

# === RECORRIDO PRINCIPAL ===
resultados = []

for d in diametros:
    area_punta = (math.pi * d**2) / 4
    perimetro = math.pi * d

    for alfa in alfas:
        # Tope estructural en kN
        Qte_Tn = area_punta * alfa          # Tn
        Qte_kN = Qte_Tn * 9.80665           # kN

        for caso in ["largo", "corto"]:
            FS = FS_largo if caso == "largo" else FS_corto

            L = intervalo
            while L <= L_max:
                Qfuste = 0
                Qpunta = 0

                # === CÁLCULO DEL FUSTE ===
                z = 0
                while z < L:
                    # Buscar estrato en profundidad z
                    estrato = datos[(datos["z_inicial"] <= z) & (datos["z_final"] > z)].iloc[0]
                    
                    # Determinar tau_f
                    if estrato["tipo"] == "granular":
                        tau_f = calcular_tauf_granular(estrato["γ"], estrato["φ"], z)
                    else:
                        tau_f = calcular_tauf_cohesivo(estrato["cu"])
                    
                    Qfuste += tau_f * perimetro * intervalo
                    z += intervalo

                # === CÁLCULO DE LA PUNTA ===
                zp_inicial = max(0, L - 6 * d)
                zp_final = L + 3 * d
                z_p = zp_inicial
                qp_valores = []

                while z_p < zp_final:
                    estrato = datos[(datos["z_inicial"] <= z_p) & (datos["z_final"] > z_p)].iloc[0]

                    if caso == "corto":
                        # siempre usar qp_granular
                        Nq = calcular_Nq(estrato["φ"])
                        qp = calcular_qp_granular(estrato["γ"], z_p, Nq, NF)
                    else:
                        # largo plazo: depende del tipo
                        if estrato["tipo"] == "granular":
                            Nq = calcular_Nq(estrato["φ"])
                            qp = calcular_qp_granular(estrato["γ"], z_p, Nq, NF)
                        else:
                            qp = calcular_qp_cohesivo(estrato["cu"])

                    qp_valores.append(qp)
                    z_p += intervalo

                # Promedio qp
                qp_medio = sum(qp_valores) / len(qp_valores) if qp_valores else 0
                Qpunta = qp_medio * area_punta

                # === RESISTENCIA TOTAL Y ADMISIBLE ===
                Qtotal = Qfuste + Qpunta
                Qadm = Qtotal / FS

                # === GUARDAR RESULTADOS ===
                resultados.append({
                    "Diámetro (m)": d,
                    "Longitud (m)": L,
                    "Alfa (Tn/m²)": alfa,
                    "Caso": caso,
                    "tau_f media (kPa)": Qfuste / (perimetro * L),
                    "qp medio (kPa)": qp_medio,
                    "Q_fuste (kN)": Qfuste,
                    "Q_punta (kN)": Qpunta,
                    "Q_total (kN)": Qtotal,
                    "Q_admisible (kN)": Qadm,
                    "Tope estructural (kN)": Qte_kN,
                })

                L += intervalo

# === EXPORTAR RESULTADOS ===
df_resultados = pd.DataFrame(resultados)
df_resultados.to_excel(output_file, index=False)
✅ Aspectos que ya incorpora esta estructura:
🧮 Cálculo del tope estructural usando alfa, área y conversión a kN.

🔁 Iteración por:

Diámetro

Alfa

Largo/Corto plazo

Longitud del pilote

📐 Cálculo separado de:

Resistencia por fuste

Resistencia por punta en su zona de influencia

✅ Evaluación del tipo de suelo y condición de diseño para elegir la fórmula correcta (qp granular/cohesivo)

📄 Tabla de salida con la estructura que necesitas

¿Quieres que armemos esta estructura en un script ejecutable paso a paso con tus datos reales, o prefieres que avancemos añadiendo visualizaciones o filtrado por cargas admisibles > tope estructural?

🎯 Objetivo del gráfico:
Eje X: Carga Q_admisible (kN)

Eje Y: Profundidad del pilote (m)

Una curva por combinación de diámetro, alfa, y condición (corto/largo plazo).

Una línea vertical en cada gráfico que representa el tope estructural (Qte_kN) con:

Una etiqueta indicando la profundidad a la que la curva de Q_admisible lo alcanza.

Esa profundidad debe ser interpolada entre puntos, y luego redondeada a múltiplos de 0.5.

⚙️ Lógica para hallar la intersección con el tope estructural:
Filtras los datos por combinación (d, alfa, caso).

Ordenas por profundidad.

Encuentras los dos puntos entre los cuales Q_admisible cruza Qte_kN.

Interpolas la profundidad:

![alt text](image.png)


z_redondeado = round(z_interp * 2) / 2
📊 Código de visualización (usando matplotlib)
python
Copiar
Editar
import matplotlib.pyplot as plt
import numpy as np

# Asegúrate de tener estos en tu DataFrame
# 'Diámetro (m)', 'Alfa (Tn/m²)', 'Caso', 'Longitud (m)', 'Q_admisible (kN)', 'Tope estructural (kN)'

for (d, alfa, caso), grupo in df_resultados.groupby(['Diámetro (m)', 'Alfa (Tn/m²)', 'Caso']):
    grupo = grupo.sort_values('Longitud (m)')
    profundidad = grupo['Longitud (m)'].values
    Qadm = grupo['Q_admisible (kN)'].values
    Qte = grupo['Tope estructural (kN)'].iloc[0]

    # === Buscar intersección con el tope estructural ===
    interseccion_z = None
    for i in range(len(Qadm) - 1):
        if Qadm[i] < Qte and Qadm[i+1] > Qte:
            # Interpolación lineal
            z1, z2 = profundidad[i], profundidad[i+1]
            q1, q2 = Qadm[i], Qadm[i+1]
            z_interp = z1 + (Qte - q1) * (z2 - z1) / (q2 - q1)
            interseccion_z = round(z_interp * 2) / 2
            break

    # === Graficar ===
    plt.figure(figsize=(8, 6))
    plt.plot(Qadm, profundidad, label=f"Q admisible", color='blue')
    plt.gca().invert_yaxis()  # Profundidad hacia abajo

    plt.axvline(Qte, color='red', linestyle='--', label=f'Tope estructural ({Qte:.0f} kN)')

    if interseccion_z is not None:
        plt.scatter(Qte, interseccion_z, color='black')
        plt.text(Qte + 20, interseccion_z, f"z = {interseccion_z:.1f} m", va='center')

    plt.title(f"Q admisible vs Profundidad\nDiámetro={d} m, Alfa={alfa}, Caso={caso}")
    plt.xlabel("Q admisible (kN)")
    plt.ylabel("Profundidad (m)")
    plt.legend()
    plt.grid(True)
    plt.tight_layout()
    plt.show()
✅ Resultado esperado:
Para cada combinación de:

diámetro

alfa

condición (corto/largo)

Obtendrás un gráfico:

Curva azul de Q_admisible vs profundidad.

Línea roja vertical del tope estructural.

Punto negro y etiqueta donde se cruza la curva con el tope estructural.

¿Te gustaría que el gráfico se guarde automáticamente como imagen (.png) en lugar de mostrarse en pantalla?


🧪 1. Comprobaciones simples: print dentro del main()
Para probar funciones fuera de bucles o en valores concretos:

python
Copiar
Editar
def main():
    cfg = Config()
    
    r1 = funcion_1(cfg)
    print("DEBUG: Resultado de funcion_1 =", r1)  # ⬅️ Comprobación parcial
    
    r2 = funcion_2(cfg)
    print("DEBUG: Resultado de funcion_2 =", r2)  # ⬅️ Comprobación parcial

    r3 = funcion_3(r1, cfg)
    print("Resultado final:", r3)
🔁 2. Si usas un bucle (for, while), coloca el print() dentro del bucle
Para ver cómo cambian los resultados por iteración:

python
Copiar
Editar
def main():
    cfg = Config()
    
    for i in range(5):
        cfg.a = i
        cfg.ab_suma = cfg.a + cfg.b
        cfg.c = cfg.ab_suma * 0.5
        
        r1 = funcion_1(cfg)
        print(f"Iteración {i}: r1 =", r1)  # ⬅️ Comprobación parcial dentro del bucle

        r2 = funcion_2(cfg)
        print(f"Iteración {i}: r2 =", r2)  # ⬅️ Otra comprobación
🧩 3. Si quieres depurar dentro de la función, pon el print() dentro de la función
Esto es útil para ver cómo se comporta internamente con cada llamada.

python
Copiar
Editar
def funcion_1(cfg: Config):
    print(f"[funcion_1] a={cfg.a}, b={cfg.b}")  # ⬅️ Debug interno
    return cfg.a + cfg.b
✅ Consejo práctico:
Usa un prefijo como "DEBUG:" o la función print(f"[func_name] variable = {value}") para encontrar fácilmente los resultados en la salida.

🧼 ¿Y si no quieres borrar todos los print() luego?
Puedes usar un parámetro opcional de debug:

python
Copiar
Editar
def funcion_1(cfg: Config, debug=False):
    if debug:
        print(f"[funcion_1] a={cfg.a}, b={cfg.b}")
    return cfg.a + cfg.b
Y lo llamas así:

python
Copiar
Editar
r1 = funcion_1(cfg, debug=True)
¿Quieres que te haga una celda de ejemplo con comprobaciones dentro de un bucle y en las funciones?






Tú dijiste:
Si, hazme una celda ejemplo


ChatGPT Plus
Perfecto, aquí tienes una celda de ejemplo lista para Jupyter Notebook que incluye:

Una clase Config con variables interrelacionadas.

Funciones con impresión de depuración interna.

Un bucle for en main() con comprobaciones parciales.

Uso de un parámetro debug=True para controlar la salida de los print().

🧪 Celda de ejemplo completa con comprobaciones parciales:
python
Copiar
Editar
# Clase de configuración con variables interrelacionadas
class Config:
    def __init__(self):
        self.a = 0  # Se modificará en el bucle
        self.b = 10
        self.update_dependencias()

    def update_dependencias(self):
        self.ab_suma = self.a + self.b
        self.c = self.ab_suma * 0.5

# Funciones con debug opcional
def funcion_1(cfg: Config, debug=False):
    resultado = cfg.a + cfg.b
    if debug:
        print(f"[funcion_1] a={cfg.a}, b={cfg.b} => resultado={resultado}")
    return resultado

def funcion_2(cfg: Config, debug=False):
    resultado = cfg.ab_suma * cfg.c
    if debug:
        print(f"[funcion_2] ab_suma={cfg.ab_suma}, c={cfg.c} => resultado={resultado}")
    return resultado

def funcion_3(valor, cfg: Config, debug=False):
    resultado = (valor + cfg.c) ** 2
    if debug:
        print(f"[funcion_3] valor={valor}, c={cfg.c} => resultado={resultado}")
    return resultado

# Main con bucle y comprobaciones parciales
def main():
    cfg = Config()
    
    for i in range(5):
        print(f"\n🔄 Iteración {i}")
        
        # Cambiar variable y actualizar dependencias
        cfg.a = i
        cfg.update_dependencias()
        
        r1 = funcion_1(cfg, debug=True)
        r2 = funcion_2(cfg, debug=True)
        r3 = funcion_3(r1, cfg, debug=True)
        
        print(f"✅ Resultado final en iteración {i}: {r3}")

# Ejecutar main
main()
🔍 ¿Qué puedes modificar?
Cambia el rango de range(5) a otro valor.

Ajusta las fórmulas dentro de las funciones para que reflejen tu caso real.

Agrega más variables al Config y llama update_dependencias() para mantener la coherencia.

¿Te gustaría que esto lo empaquetemos en un archivo .py completo también para ejecutar fuera de Jupyter?






Tú dijiste:
Que es debug?


ChatGPT Plus
Buena pregunta. En programación, debug viene de "debugging", que significa detectar y corregir errores en el código. En el contexto que te mostré:

✅ ¿Qué es debug en funciones?
Es un parámetro opcional que puedes usar para decidir si quieres que la función muestre información adicional (como print) para ayudarte a entender lo que está ocurriendo.

👇 Ejemplo simple:
python
Copiar
Editar
def suma(a, b, debug=False):
    resultado = a + b
    if debug:
        print(f"Sumando {a} + {b} = {resultado}")
    return resultado
🔁 Al usar la función:
python
Copiar
Editar
suma(3, 4)  # Solo devuelve el resultado
# ➜ 7

suma(3, 4, debug=True)
# ➜ Imprime: "Sumando 3 + 4 = 7"
# ➜ Y devuelve: 7
🧠 ¿Para qué sirve debug=True?
Para ver cómo están los valores intermedios.

Para detectar errores o inconsistencias sin alterar la lógica principal del código.

Para evitar llenar tu programa de print() innecesarios cuando ya está funcionando bien.

Cuando termines de revisar y todo funcione, simplemente pon debug=False o elimina el parámetro.












