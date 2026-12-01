¡Hola de nuevo! Continuamos avanzando en tu formación como especialista en **Inteligencia Artificial**.

En visión artificial, antes de que un algoritmo detecte rostros, placas vehiculares o defectos en una línea de producción, necesitamos **limpiar el ruido** de la imagen. Para lograrlo, aplicamos **filtros espaciales (suavizado o desenfoque)**. En esta práctica verás cómo las matemáticas de matrices (convolución) transforman una fotografía en tiempo real, todo de forma **lineal y secuencial (sin crear funciones propias)**.

---

## 📁 1. Estructura de Carpeta y Archivos del Proyecto

Mantener un entorno limpio es regla de oro en ingeniería de IA. Así debe lucir tu espacio de trabajo al finalizar la práctica:

```text
u3-p10-pDesenfoque -img-0777/       <-- Carpeta raíz del proyecto
├── .venv/                         <-- Entorno virtual aislado de Python
├── requirements.txt               <-- Archivo con las versiones exactas de librerías
├── p10_desenfoque_0777.py         <-- Tu script principal de Python
├── original.jpg                   <-- Imagen de entrada (colócala aquí antes de ejecutar)
├── 1_desenfoque_gaussiano.jpg     <-- Resultado 1 (se genera automáticamente)
├── 2_convolucion.jpg              <-- Resultado 2 (se genera automáticamente)
├── 3_desenfoque_caja.jpg          <-- Resultado 3 (se genera automáticamente)
└── 4_desenfoque_mediana.jpg       <-- Resultado 4 (se genera automáticamente)

```

---

## ⚙️ 2. Preparación del Entorno Paso a Paso en VS Code

Sigue esta guía numerada exactamente en el orden indicado:

1. **Crear la carpeta de trabajo:** Crea una carpeta en tu equipo con el nombre exacto:
`u3-p10-pDesenfoque -img-0777`
2. **Abrir el proyecto en VS Code:** Abre Visual Studio Code, ve a *Archivo > Abrir carpeta* (`File > Open Folder`) y selecciona `u3-p10-pDesenfoque -img-0777`.
3. **Abrir la terminal integrada:** Presiona `Ctrl + Ñ` (o ve al menú *Terminal > Nueva terminal*).
4. **Crear el entorno virtual:** Ejecuta el siguiente comando en la terminal:
```bash
python -m venv .venv

```


5. **Activar el entorno virtual:**
* **En Windows (PowerShell / CMD):**
```bash
.venv\Scripts\activate

```


* **En Mac / Linux:**
```bash
source .venv/bin/activate

```




*(Verifica que aparezca `(.venv)` al inicio de la línea de comandos).*
6. **Seleccionar el intérprete de Python en VS Code:**
* Presiona `Ctrl + Shift + P` para abrir la paleta de comandos.
* Escribe y selecciona: **`Python: Select Interpreter`** (Python: Seleccionar intérprete).
* Elige la opción que dice **`Python 3.x.x ('.venv': venv)`** (la que apunta a tu carpeta `.venv`).


7. **Instalar las librerías necesarias:** Con el entorno activo, instala `opencv-python` (incluye automáticamente `numpy` para el manejo de matrices):
```bash
pip install opencv-python

```


8. **Crear el archivo de requerimientos (`requirements.txt`):** Ejecuta el siguiente comando para guardar el registro oficial de librerías instaladas en tu proyecto:
```bash
pip freeze > requirements.txt

```


9. **Agregar la imagen de prueba:** Descarga o copia cualquier imagen (preferiblemente con detalles finos o algo de ruido visual) dentro de la carpeta del proyecto y renómbrala a **`original.jpg`**.
10. **Crear el archivo de código:** En el explorador de VS Code, crea un archivo nuevo llamado **`p10_desenfoque_0777.py`**.

---

## 💻 3. Código Completo y Explicado Línea por Línea

Copia este código dentro de `p10_desenfoque_0777.py`. Recuerda que cada vez que se abra una ventana mostrando una imagen, debes **presionar cualquier tecla** (como `Espacio` o `Enter`) para continuar al siguiente filtro.

```python
# ==============================================================================
# 0. IMPORTACIÓN DE LIBRERÍAS
# ==============================================================================
import cv2  # Importa OpenCV para aplicar filtros de procesamiento de imágenes.
import numpy as np  # Importa NumPy para construir el kernel (matriz) de convolución.
import sys  # Importa Sys para cerrar el programa de forma segura si falta la imagen.

# ==============================================================================
# LECTURA DE LA IMAGEN ORIGINAL
# ==============================================================================
print("Cargando imagen original...")  # Muestra estado en consola.
img = cv2.imread('original.jpg')  # Lee el archivo 'original.jpg' como matriz BGR.

if img is None:  # Verifica si la imagen no se encontró o tiene el nombre incorrecto.
    print("Error: No se encontró 'original.jpg' en la carpeta de trabajo.")  # Mensaje de alerta.
    sys.exit()  # Detiene la ejecución para evitar errores.

cv2.imshow('0. Imagen Original', img)  # Abre una ventana con la imagen sin modificar.
print("Presiona cualquier tecla sobre la imagen para aplicar el Filtro 1...")  # Instrucción al alumno.
cv2.waitKey(0)  # Pausa la ejecución hasta que presiones una tecla.

# ==============================================================================
# 1. DESENFOQUE GAUSSIANO (GAUSSIAN BLUR)
# ==============================================================================
# Utiliza una campana de Gauss: los píxeles del centro tienen mayor peso que los bordes.
# Ideal para suavizar ruido natural manteniendo mejor la estructura de los bordes.
print("\n1. Aplicando Desenfoque Gaussiano...")  # Indica el inicio del primer filtro.

# cv2.GaussianBlur(imagen, (ancho_kernel, alto_kernel), desviacion_estandar)
# Nota: El tamaño del kernel (15, 15) siempre debe ser de números impares y positivos.
gauss_img = cv2.GaussianBlur(img, (15, 15), 0)  # Aplica el suavizado gaussiano con matriz 15x15.

cv2.imshow('1. Desenfoque Gaussiano', gauss_img)  # Muestra el resultado en pantalla.
cv2.imwrite('1_desenfoque_gaussiano.jpg', gauss_img)  # Guarda la imagen resultante en el disco.
print("Guardada como '1_desenfoque_gaussiano.jpg'. Presiona una tecla...")  # Confirma el guardado.
cv2.waitKey(0)  # Espera interacción del usuario.

# ==============================================================================
# 2. CONVOLUCIÓN PERSONALIZADA (FILTER2D)
# ==============================================================================
# Desliza una matriz matemática (kernel) sobre cada píxel de la imagen para promediar vecinos.
print("\n2. Aplicando Convolución 2D...")  # Indica el inicio del segundo filtro.

# Creamos una matriz de 9x9 llena de unos (1) y la dividimos entre 81 (9*9=81) para normalizar.
# Dividir entre el total evita que la imagen se vuelva totalmente blanca (sobreexpuesta).
kernel = np.ones((9, 9), np.float32) / 81  # Define el kernel de promedio de 9x9.

# cv2.filter2D(imagen, profundidad_color, kernel) -> -1 mantiene la misma profundidad original.
conv_img = cv2.filter2D(img, -1, kernel)  # Aplica la operación matemática de convolución.

cv2.imshow('2. Convolucion (Kernel 9x9)', conv_img)  # Muestra la imagen convolucionada.
cv2.imwrite('2_convolucion.jpg', conv_img)  # Guarda el archivo en la carpeta del proyecto.
print("Guardada como '2_convolucion.jpg'. Presiona una tecla...")  # Confirma el guardado.
cv2.waitKey(0)  # Espera interacción del usuario.

# ==============================================================================
# 3. DESENFOQUE DE CAJA (BOX FILTER / BLUR PROMEDIO)
# ==============================================================================
# Calcula el promedio aritmético simple de todos los píxeles dentro de una caja (ventana).
print("\n3. Aplicando Desenfoque de Caja...")  # Indica el inicio del tercer filtro.

# cv2.blur(imagen, (ancho_caja, alto_caja)) -> Promedia una vecindad de 15x15 píxeles.
box_img = cv2.blur(img, (15, 15))  # Aplica el filtro de caja de 15x15.

cv2.imshow('3. Desenfoque de Caja (Blur)', box_img)  # Muestra el resultado del desenfoque de caja.
cv2.imwrite('3_desenfoque_caja.jpg', box_img)  # Guarda el resultado en el disco.
print("Guardada como '3_desenfoque_caja.jpg'. Presiona una tecla...")  # Confirma el guardado.
cv2.waitKey(0)  # Espera interacción del usuario.

# ==============================================================================
# 4. DESENFOQUE DE MEDIANA (MEDIAN BLUR)
# ==============================================================================
# Ordena los valores de los píxeles vecinos y elige el valor central (la mediana estadística).
# Es el mejor filtro para eliminar ruido tipo "sal y pimienta" (puntos blancos y negros).
print("\n4. Aplicando Desenfoque de Mediana...")  # Indica el inicio del cuarto filtro.

# cv2.medianBlur(imagen, tamano_apertura) -> El número (15) debe ser un entero impar mayor a 1.
median_img = cv2.medianBlur(img, 15)  # Aplica el filtro de mediana con vecindad de 15.

cv2.imshow('4. Desenfoque de Mediana', median_img)  # Muestra el efecto tipo "pintura al óleo".
cv2.imwrite('4_desenfoque_mediana.jpg', median_img)  # Guarda el resultado final en disco.
print("Guardada como '4_desenfoque_mediana.jpg'. Presiona una tecla para salir...")  # Confirma guardado.
cv2.waitKey(0)  # Espera la última tecla antes de cerrar.

# ==============================================================================
# CIERRE Y LIMPIEZA DE MEMORIA
# ==============================================================================
cv2.destroyAllWindows()  # Cierra todas las ventanas abiertas de OpenCV.
print("\n¡Práctica completada! Revisa las 4 imágenes generadas en tu carpeta.")  # Mensaje final.

```

---

## 📊 4. Resumen Comparativo para tu Bitácora de IA

| Filtro Aplicado | Función OpenCV | Comportamiento Matemático | Uso Principal en IA |
| --- | --- | --- | --- |
| **Gaussiano** | `cv2.GaussianBlur()` | Promedio ponderado (más peso al centro). | Preprocesamiento general antes de detectar bordes. |
| **Convolución** | `cv2.filter2D()` | Multiplicación matriz-imagen personalizada. | Base de las **Redes Neuronales Convolucionales (CNN)**. |
| **Caja (Box)** | `cv2.blur()` | Promedio simple con pesos iguales. | Suavizado rápido cuando no importa perder bordes. |
| **Mediana** | `cv2.medianBlur()` | Toma el valor estadístico central. | Eliminar ruido impulsivo (*"sal y pimienta"*). |

---

## ▶️ 5. Ejecución de la Práctica

1. Guarda tu código con `Ctrl + S`.
2. En la terminal de VS Code (con `(.venv)` activo), ejecuta:
```bash
python p10_desenfoque_0777.py

```


3. Ve presionando una tecla en cada ventana emergente y verifica en el panel izquierdo de VS Code que se hayan creado tus **4 archivos de imagen modificados** y el archivo **`requirements.txt`**.
