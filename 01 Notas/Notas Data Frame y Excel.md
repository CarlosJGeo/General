🎯 Tus rangos en Excel:
"E25:E68" → Son 44 filas (de la fila 25 a la 68 inclusive).

"R25:R68" → Lo mismo.

📌 En pandas, los índices comienzan en 0, por lo que:
Fila 25 de Excel = índice 24

Fila 68 de Excel = índice 67

👉 Entonces, para incluir la fila 68, debes ir hasta iloc[24:68] (el límite superior es exclusivo).

# Rango correcto de filas para E25:E68 y R25:R68
'''PY
longitudes = df.iloc[24:68, 4].astype(float)  # Columna E → índice 4
qadm = df.iloc[24:68, 17].astype(float)       # Columna R → índice 17


🛠 Alternativa si usas nombres de columnas:
Si las columnas tienen encabezados como "Profundidad" y "Q_adm", es mejor hacerlo así:



longitudes = df['Profundidad'].iloc[24:68].astype(float)
qadm = df['Q_adm'].iloc[24:68].astype(float)


df_entrada = pd.read_excel(archivo_entrada).dropna(how='all')


para no tener en cuenta las filas sin datos

# **Convertir el diccionario estratigrafia a un DataFrame**

```PY
import pandas as pd

# Convertir el diccionario estratigrafia a un DataFrame
# Suponiendo que solo hay una columna, como en tu caso
col_name = list(estratigrafia.keys())[0]
df_estratos = pd.DataFrame(estratigrafia[col_name])

# Si los estratos tienen diferente número de campos, rellena los nombres de columnas
max_len = max(len(e) for e in estratigrafia[col_name])
col_names = ['inicio', 'fin', 'tipo', 'desc', 'muestra'][:max_len]
df_estratos.columns = col_names

df_estratos.to_excel("estratigrafia.xlsx", index=False)'''
```
# PARRAFOS
```PY
texto = "Este es el primer párrafo.\nEste es el segundo párrafo."
print(texto)

print("Este es el primer párrafo.", end="\n\n") # \n\n crea una línea en blanco
print("Este es el segundo párrafo.")

texto = """Este es el primer párrafo.

Este es el segundo párrafo."""
print(texto)

```

# **FILTRADO

```PY
df_ug2 = df_col[df_col['tipo'] == 'UG-2. Silty clay']
df_ug2 = df_ug2[df_ug2['profundidade'] <= 1.0]

Conceptos clave:
df_col:

Es un DataFrame de pandas, que es una estructura de datos en Python muy utilizada para manejar datos en forma de tabla (como una hoja de cálculo de Excel).
Contiene varias columnas, una de las cuales se llama 'tipo'.
df_col['tipo']:

Esta expresión accede a la columna 'tipo' del DataFrame df_col.
Devuelve una serie (una columna de datos) con los valores correspondientes a esa columna.
df_col['tipo'] == 'UG-2. Silty clay':

Es una comparación lógica que genera una serie de valores booleanos (True o False).
Cada fila será True si el valor en la columna 'tipo' es exactamente 'UG-2. Silty clay', y False en caso contrario.
df_col[ ... ]:

Esta es una selección condicional o filtrado.
Se seleccionan solo las filas de df_col donde la condición dentro de los corchetes es True.
df_ug2 = ...:

Se guarda el resultado del filtrado en una nueva variable llamada df_ug2.
Este nuevo DataFrame contiene únicamente las filas donde 'tipo' es 'UG-2. Silty clay'.
En resumen:
Este código filtra el DataFrame df_col para quedarse solo con las filas donde la columna 'tipo' tiene el valor 'UG-2. Silty clay', y guarda ese subconjunto en df_ug2.

# **CONCATENAR

import pandas as pd

# Resultado final
result = pd.merge(df_a, df_b, on='sondeo')
result = result[result['profundidad'].between(result['inicio'], result['sondeo'])]

# Si el archivo Excel ya existe, agregar una hoja nueva con los datos

excel_path = "Coordenadas TP-64.xlsx"
sheet_name = "TP-64"

if os.path.exists(excel_path):
    with pd.ExcelWriter(excel_path, engine='openpyxl', mode='a', if_sheet_exists='replace') as writer:
        df.to_excel(writer, sheet_name=sheet_name, index=False)
else:
    df.to_excel(excel_path, sheet_name=sheet_name, index=False)

# Guardar en una nueva hoja sin borrar nada del archivo
with pd.ExcelWriter(file_path, mode="a", engine="openpyxl") as writer:
    df.to_excel(writer, sheet_name="All SPT Calculado", index=False)

# Guardar en la misma hoja (reemplazándola)
with pd.ExcelWriter(
    r"c:\Users\EXC519\Documents\04_Python\00 Proyecto Geotecnico\datos_geotecnicos.xlsx", 
    mode="a", 
    if_sheet_exists="replace",
    engine="openpyxl"
) as writer:
    df.to_excel(writer, sheet_name="All SPT", index=False)


# PARA MANTENER FORMATOS
import pandas as pd
from openpyxl import load_workbook

# 1. Leer datos
file_path = r"c:\Users\EXC519\Documents\04_Python\00 Proyecto Geotecnico\datos_geotecnicos.xlsx"
sheet_name = "All SPT"

df = pd.read_excel(file_path, sheet_name=sheet_name, header=0)

# 2. Aplicar cálculos
df = calculate_parameters(df)

# 3. Abrir el archivo con openpyxl
wb = load_workbook(file_path)
ws = wb[sheet_name]

# 4. Escribir SOLO las columnas nuevas al final
for col_idx, col_name in enumerate(df.columns, 1):  # 1-based index en Excel
    # Escribir encabezado
    ws.cell(row=1, column=col_idx, value=col_name)
    # Escribir valores
    for row_idx, value in enumerate(df[col_name], 2):  # datos desde fila 2
        ws.cell(row=row_idx, column=col_idx, value=value)

# 5. Guardar cambios
wb.save(file_path)


## **LEER VARIAS HOJAS
dfs = pd.read_excel(file_path, sheet_name=["All SPT", "All"], header=0)

df_spt = dfs["All SPT"]
df_all = dfs["All"]
![](image.png)
![alt text](image-1.png)

### COLUMNAS FLEXIBLES EN NOMBRE

# Buscar nombre real de la columna de índice de plasticidad
col_PI = None
for posible in ['PI', 'IP', 'PI (%)', 'Índice de Plasticidad']:
    if posible in df.columns:
        col_PI = posible
        break

# Añadir Cu_StroudButler solo si existe y tiene valores
if col_PI and 'NSPT' in df.columns and df[col_PI].notna().any():
    correlaciones['Cu_StroudButler (kPa)'] = (
        lambda x: Cu_StroudButler(df['NSPT'], df[col_PI]).round(2), 'NSPT'

    )

   

######
with pd.ExcelWriter('archivo.xlsx', engine='openpyxl', mode='a', if_sheet_exists='overlay') as writer:
with pd.ExcelWriter('archivo.xlsx', engine='openpyxl', mode='r+') as writer:


| Modo   | Lectura | Escritura  | Requiere archivo existente | Borra contenido |
| ------ | ------- | ---------- | -------------------------- | --------------- |
| `'r'`  | ✅       | ❌          | ✅                          | ❌               |
| `'w'`  | ❌       | ✅          | ❌                          | ✅               |
| `'a'`  | ❌       | ✅ (agrega) | ❌                          | ❌               |
| `'r+'` | ✅       | ✅          | ✅                          | ❌               |
| `'w+'` | ✅       | ✅          | ❌                          | ✅               |

############  CREACIÓN DE UN ARCHIVO CON DATA TIME EN DIRECTORIOS ESTABLECIDOS
Qué hace este cambio:
os.path.dirname(file_path) obtiene el directorio del archivo .kml.
os.path.join() crea la ruta completa para el Excel dentro del mismo directorio.
Así, el .xlsx se guardará junto al .kml automáticamente.
import os
import datetime
import pandas as pd

# Archivo de salida
file_pah = klm_file #archivo de lectura
file_path = r"c:\Users\EXC519\Documents\01_PROYECTOS\09_ZAZ 63 San Mateo\GI\20251112-PB\20251112-PB-ZAZ063-GI.kml"

# Crear nombre y ruta completa del archivo de salida en el mismo directorio
output_filename = f'Coordenadas_ZAZ064_{datetime.datetime.now().strftime("%Y%m%d_%H%M%S")}.xlsx'
output_path = os.path.join(os.path.dirname(file_path), output_filename)

# Guardar DataFrame en Excel
with pd.ExcelWriter(output_path, engine='xlsxwriter') as writer:
    df.to_excel(writer, index=False, sheet_name='Coordenadas')

print(f"Archivo guardado en: {output_path}")


# Crear el archivo de salida
file_path = kml_file
#file_path = r"c:\Users\EXC519\Documents\01_PROYECTOS\09_ZAZ 63 San Mateo\GI\20251112-PB\20251112-PB-ZAZ063-GI.kml"
output_filename = f'Coordenadas_PoligonoZAZ45_{datetime.datetime.now().strftime("%Y%m%d_%H%M%S")}.xlsx'
output_path = os.path.join(os.path.dirname(file_path), output_filename)
with pd.ExcelWriter(output_path, engine='xlsxwriter') as writer:
    df.to_excel(writer, index=False, sheet_name='Coordenadas')