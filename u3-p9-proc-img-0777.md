# 🖥️ Práctica: Procesamiento de imágenes con OpenCV y Python

> **Proyecto:** `u3-p9-proc-img-0777`  
> **Asignatura:** Soluciona problemas de Visión Artificial  
> **Nivel:** Cero a principiante · **Semestre:** Tercero · **Especialidad:** Inteligencia Artificial

## 🎯 Propósito

Aplicar técnicas básicas de procesamiento digital de imágenes con Python y OpenCV: transformaciones geométricas, operaciones aritméticas, enmascaramiento y fusión.

Al finalizar, el estudiante podrá leer, visualizar, transformar y guardar imágenes procesadas.

---

## 1. 🛠️ Preparar el proyecto en Visual Studio Code

### 1.1 Crear la carpeta

Crea una carpeta llamada `u3-p9-proc-img-0777`. Abre VS Code y selecciona **Archivo → Abrir carpeta** para abrirla.

Abre la terminal desde **Terminal → Nuevo terminal** y comprueba la ubicación:

```powershell
pwd
```

### 1.2 Crear el entorno virtual

```powershell
python -m venv .env-proc-img-0777
```

El comando `-m venv` crea un entorno virtual independiente para las librerías de este proyecto.

### 1.3 Activar el entorno virtual

En PowerShell:

```powershell
.\.env-proc-img-0777\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación, ejecuta lo siguiente en esa terminal y vuelve a activar:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

La terminal debe mostrar `(.env-proc-img-0777)` al inicio de la línea.

### 1.4 Seleccionar el intérprete

1. Presiona `Ctrl + Shift + P`.
2. Busca `Python: Select Interpreter`.
3. Selecciona `.env-proc-img-0777\Scripts\python.exe`.

Así VS Code ejecutará el Python del entorno del proyecto.

## 2. 📁 Estructura de carpetas y archivos

Crea las carpetas y archivos siguientes:

```text
u3-p9-proc-img-0777/
│
├── .env-proc-img-0777/
├── imagenes-originales/
│   ├── imagen-original-0777.jpg
│   └── imagen-secundaria-0777.jpg
├── resultados-img-0777/
├── codigo-proc-img-0777.py
└── requirements.txt
```

- `imagenes-originales`: contiene las dos fotografías de entrada.
- `imagen-original-0777.jpg`: imagen principal que se transformará.
- `imagen-secundaria-0777.jpg`: segunda fotografía para las operaciones entre imágenes.
- `resultados-img-0777`: recibirá automáticamente los resultados.
- `codigo-proc-img-0777.py`: programa principal.
- `requirements.txt`: lista de dependencias.

**Preparación de las fotografías:** utiliza dos imágenes JPG diferentes. Para que las operaciones aritméticas y la fusión funcionen directamente, ambas deben tener exactamente el mismo ancho y alto. Por ejemplo, ambas pueden medir 640 × 480 píxeles. Evita imágenes demasiado grandes para que el procesamiento sea ágil.

## 3. 📦 Instalar las librerías

### 3.1 Crear `requirements.txt`

Escribe:

```text
opencv-python
numpy
```

### 3.2 Instalar

Con el entorno virtual activado, ejecuta:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3.3 Verificar la instalación

```powershell
python -c "import cv2; import numpy; print('OpenCV:', cv2.__version__); print('NumPy:', numpy.__version__)"
```

- `opencv-python`: proporciona las funciones de procesamiento de imágenes.
- `numpy`: permite trabajar con matrices y valores numéricos de los píxeles.

## 4. 🧠 Conceptos básicos

Una imagen digital en color puede entenderse como una matriz de píxeles. Cada píxel almacena valores de color. OpenCV normalmente lee las imágenes a color en orden **BGR** (azul, verde y rojo), no RGB.

En esta práctica:

- **Imagen original:** fotografía que se conserva sin modificar.
- **Imagen procesada:** resultado de aplicar una operación.
- **Traslación:** desplaza la imagen horizontal o verticalmente.
- **Rotación:** gira la imagen alrededor de un punto.
- **Volteo:** refleja la imagen horizontal o verticalmente.
- **Cizallamiento:** inclina la imagen en una dirección.
- **Escalado:** cambia sus dimensiones.
- **Operación aritmética:** calcula nuevos valores de píxeles usando dos imágenes.
- **Máscara:** selecciona qué regiones se muestran.
- **Fusión:** combina dos imágenes mediante una proporción.

## 5. 💻 Código completo y funcional

Abre `codigo-proc-img-0777.py` y copia el programa completo. El programa conserva las fotografías originales, crea las transformaciones y guarda cada resultado en `resultados-img-0777`.

```python
import cv2
import numpy as np
from pathlib import Path

# --------------------------------------------------
# 1. RUTAS DEL PROYECTO
# --------------------------------------------------

CARPETA_PROYECTO = Path(__file__).resolve().parent
CARPETA_IMAGENES = CARPETA_PROYECTO / "imagenes-originales"
CARPETA_RESULTADOS = CARPETA_PROYECTO / "resultados-img-0777"

RUTA_ORIGINAL = CARPETA_IMAGENES / "imagen-original-0777.jpg"
RUTA_SECUNDARIA = CARPETA_IMAGENES / "imagen-secundaria-0777.jpg"

# Crear la carpeta de resultados si no existe
CARPETA_RESULTADOS.mkdir(parents=True, exist_ok=True)

# --------------------------------------------------
# 2. LEER LAS IMÁGENES ORIGINALES
# --------------------------------------------------

imagen = cv2.imread(str(RUTA_ORIGINAL))
imagen_b = cv2.imread(str(RUTA_SECUNDARIA))

if imagen is None:
    raise FileNotFoundError(
        f"No se pudo leer la imagen principal: {RUTA_ORIGINAL}"
    )

if imagen_b is None:
    raise FileNotFoundError(
        f"No se pudo leer la imagen secundaria: {RUTA_SECUNDARIA}"
    )

alto, ancho = imagen.shape[:2]

# Las operaciones aritméticas y la fusión requieren
# imágenes del mismo tamaño.
if imagen.shape != imagen_b.shape:
    raise ValueError(
        "Las dos imágenes deben tener las mismas dimensiones y canales. "
        f"Principal: {imagen.shape}; secundaria: {imagen_b.shape}"
    )

print("Imagen principal leída correctamente.")
print("Ancho:", ancho, "píxeles")
print("Alto:", alto, "píxeles")

# --------------------------------------------------
# 3. FUNCIÓN PARA GUARDAR Y MOSTRAR RESULTADOS
# --------------------------------------------------

def guardar_mostrar(nombre, resultado):
    ruta = CARPETA_RESULTADOS / nombre

    guardado = cv2.imwrite(str(ruta), resultado)

    if not guardado:
        raise OSError(f"No se pudo guardar el archivo: {ruta}")

    print("Imagen guardada:", ruta.name)

    # Mostrar el resultado en una ventana de OpenCV
    cv2.imshow(nombre, resultado)
    cv2.waitKey(0)
    cv2.destroyAllWindows()


# Mostrar y guardar una copia de la imagen original
guardar_mostrar("00-imagen-original.jpg", imagen)

# --------------------------------------------------
# 4. TRASLACIÓN
# --------------------------------------------------

# Mover 100 píxeles a la derecha y 50 hacia abajo.
matriz_traslacion = np.float32([
    [1, 0, 100],
    [0, 1, 50]
])

imagen_trasladada = cv2.warpAffine(
    imagen,
    matriz_traslacion,
    (ancho, alto)
)

guardar_mostrar("01-traslacion.jpg", imagen_trasladada)


# --------------------------------------------------
# 5. ROTACIÓN: 30, 45 Y 75 GRADOS
# --------------------------------------------------

centro = (ancho // 2, alto // 2)

for angulo in [30, 45, 75]:

    matriz_rotacion = cv2.getRotationMatrix2D(
        centro,
        angulo,
        1.0
    )

    imagen_rotada = cv2.warpAffine(
        imagen,
        matriz_rotacion,
        (ancho, alto)
    )

    guardar_mostrar(
        f"02-rotacion-{angulo}-grados.jpg",
        imagen_rotada
    )


# --------------------------------------------------
# 6. VOLTEAR: HORIZONTAL Y VERTICAL
# --------------------------------------------------

# 1 = horizontal
imagen_horizontal = cv2.flip(imagen, 1)
guardar_mostrar("03-volteo-horizontal.jpg", imagen_horizontal)

# 0 = vertical
imagen_vertical = cv2.flip(imagen, 0)
guardar_mostrar("04-volteo-vertical.jpg", imagen_vertical)


# --------------------------------------------------
# 7. CIZALLAMIENTO: HORIZONTAL Y VERTICAL
# --------------------------------------------------

# Cizallamiento horizontal: desplaza las filas
# proporcionalmente a su coordenada vertical.
factor_horizontal = 0.3

matriz_cizallamiento_h = np.float32([
    [1, factor_horizontal, 0],
    [0, 1, 0]
])

imagen_cizallada_h = cv2.warpAffine(
    imagen,
    matriz_cizallamiento_h,
    (ancho, alto)
)

guardar_mostrar(
    "05-cizallamiento-horizontal.jpg",
    imagen_cizallada_h
)

# Cizallamiento vertical: desplaza las columnas
# proporcionalmente a su coordenada horizontal.
factor_vertical = 0.3

matriz_cizallamiento_v = np.float32([
    [1, 0, 0],
    [factor_vertical, 1, 0]
])

imagen_cizallada_v = cv2.warpAffine(
    imagen,
    matriz_cizallamiento_v,
    (ancho, alto)
)

guardar_mostrar(
    "06-cizallamiento-vertical.jpg",
    imagen_cizallada_v
)


# --------------------------------------------------
# 8. ESCALADO: ACERCAR Y ALEJAR
# --------------------------------------------------

# Acercar: 1.5 significa 150 % del tamaño original.
imagen_acercada = cv2.resize(
    imagen,
    None,
    fx=1.5,
    fy=1.5,
    interpolation=cv2.INTER_LINEAR
)

guardar_mostrar("07-escalado-acercar.jpg", imagen_acercada)

# Alejar: 0.5 significa 50 % del tamaño original.
imagen_alejada = cv2.resize(
    imagen,
    None,
    fx=0.5,
    fy=0.5,
    interpolation=cv2.INTER_AREA
)

guardar_mostrar("08-escalado-alejar.jpg", imagen_alejada)


# --------------------------------------------------
# 9. ARITMÉTICA DE IMÁGENES: PÍXEL A PÍXEL
# --------------------------------------------------

# SUMAR: combina los valores de ambas imágenes.
suma = cv2.add(imagen, imagen_b)
guardar_mostrar("09-suma.jpg", suma)

# RESTAR: calcula la diferencia entre los píxeles.
resta = cv2.subtract(imagen, imagen_b)
guardar_mostrar("10-resta.jpg", resta)

# MULTIPLICAR: multiplica los valores de los píxeles.
multiplicacion = cv2.multiply(
    imagen,
    imagen_b,
    scale=1.0 / 255.0
)
guardar_mostrar("11-multiplicacion.jpg", multiplicacion)

# DIVIDIR: evita la división entre cero.
divisor = np.where(imagen_b == 0, 1, imagen_b).astype(np.uint8)

division = cv2.divide(
    imagen,
    divisor,
    scale=255.0
)

guardar_mostrar("12-division.jpg", division)


# --------------------------------------------------
# 10. ENMASCARAMIENTO
# --------------------------------------------------

# Crear una máscara negra del mismo tamaño.
mascara = np.zeros((alto, ancho), dtype=np.uint8)

# Dibujar un círculo blanco en la máscara.
centro_mascara = (ancho // 2, alto // 2)
radio = min(ancho, alto) // 4

cv2.circle(
    mascara,
    centro_mascara,
    radio,
    255,
    -1
)

# Aplicar la máscara a la imagen original.
imagen_enmascarada = cv2.bitwise_and(
    imagen,
    imagen,
    mask=mascara
)

guardar_mostrar("13-enmascaramiento.jpg", imagen_enmascarada)


# --------------------------------------------------
# 11. FUSIÓN DE IMÁGENES
# --------------------------------------------------

# alpha controla la participación de la primera imagen.
# beta controla la participación de la segunda.
# gamma es un valor de brillo adicional.

imagen_fusionada = cv2.addWeighted(
    imagen,
    0.6,
    imagen_b,
    0.4,
    0
)

guardar_mostrar("14-fusion.jpg", imagen_fusionada)


# --------------------------------------------------
# 12. FINALIZAR
# --------------------------------------------------

print("\n¡Práctica terminada!")
print("Todos los resultados están en:")
print(CARPETA_RESULTADOS)
```

---

## 6. 🔍 Explicación paso a paso de cada técnica

### 6.1 Leer la imagen original

```python
imagen = cv2.imread(str(RUTA_ORIGINAL))
```

**Explicación:**

- `cv2.imread()`: lee una imagen almacenada en el equipo.
- `RUTA_ORIGINAL`: indica dónde se encuentra el archivo.
- `imagen`: variable que almacena la imagen como una matriz de píxeles.

Para conocer sus dimensiones:

```python
alto, ancho = imagen.shape[:2]
print("Alto:", alto)
print("Ancho:", ancho)
```

`shape` proporciona las dimensiones de la imagen. En una imagen a color también existe una tercera dimensión correspondiente a los canales.

### 6.2 Traslación

<kbd>Función: `cv2.warpAffine()`</kbd>

**¿Qué hace?** Desplaza una imagen de una posición a otra sin cambiar su tamaño.

```python
matriz_traslacion = np.float32([
    [1, 0, 100],
    [0, 1, 50]
])

resultado = cv2.warpAffine(
    imagen,
    matriz_traslacion,
    (ancho, alto)
)
```

**Explicación:**

- `1`: conserva la escala horizontal y vertical.
- `100`: desplaza 100 píxeles hacia la derecha.
- `50`: desplaza 50 píxeles hacia abajo.
- `(ancho, alto)`: establece el tamaño de salida.

### 6.3 Rotación

<kbd>Función: `cv2.getRotationMatrix2D()`</kbd>

**¿Qué hace?** Gira una imagen alrededor de un punto determinado.

```python
centro = (ancho // 2, alto // 2)

matriz = cv2.getRotationMatrix2D(
    centro,
    45,
    1.0
)

resultado = cv2.warpAffine(
    imagen,
    matriz,
    (ancho, alto)
)
```

**Parámetros:**

- `centro`: punto central de la rotación.
- `45`: ángulo de giro en grados.
- `1.0`: conserva el tamaño de la imagen.

En el programa completo se repite el procedimiento para 30°, 45° y 75°.

### 6.4 Voltear una imagen

<kbd>Función: `cv2.flip()`</kbd>

**Volteo horizontal:**

```python
resultado = cv2.flip(imagen, 1)
```

El valor `1` refleja la imagen de izquierda a derecha.

**Volteo vertical:**

```python
resultado = cv2.flip(imagen, 0)
```

El valor `0` refleja la imagen de arriba hacia abajo.

### 6.5 Cizallamiento

<kbd>Función: `cv2.warpAffine()`</kbd>

**¿Qué hace?** Inclina una imagen horizontal o verticalmente, modificando la posición de sus píxeles.

**Cizallamiento horizontal:**

```python
matriz = np.float32([
    [1, 0.3, 0],
    [0, 1, 0]
])

resultado = cv2.warpAffine(
    imagen,
    matriz,
    (ancho, alto)
)
```

El valor `0.3` determina la intensidad de la inclinación horizontal.

**Cizallamiento vertical:**

```python
matriz = np.float32([
    [1, 0, 0],
    [0.3, 1, 0]
])

resultado = cv2.warpAffine(
    imagen,
    matriz,
    (ancho, alto)
)
```

En este caso, la inclinación se produce verticalmente.

### 6.6 Escalado

<kbd>Función: `cv2.resize()`</kbd>

**Acercar:**

```python
resultado = cv2.resize(
    imagen,
    None,
    fx=1.5,
    fy=1.5,
    interpolation=cv2.INTER_LINEAR
)
```

- `fx=1.5`: aumenta el ancho al 150 %.
- `fy=1.5`: aumenta el alto al 150 %.
- `INTER_LINEAR`: método de interpolación para ampliar.

**Alejar:**

```python
resultado = cv2.resize(
    imagen,
    None,
    fx=0.5,
    fy=0.5,
    interpolation=cv2.INTER_AREA
)
```

- `fx=0.5`: reduce el ancho al 50 %.
- `fy=0.5`: reduce el alto al 50 %.
- `INTER_AREA`: método adecuado para reducir imágenes.

### 6.7 Aritmética de imágenes

Las operaciones se realizan entre los valores de los píxeles correspondientes de dos imágenes del mismo tamaño.

**Sumar:**

```python
resultado = cv2.add(imagen, imagen_b)
```

Combina los valores de los píxeles. Los valores superiores al límite permitido se saturan.

**Restar:**

```python
resultado = cv2.subtract(imagen, imagen_b)
```

Resta los valores de los píxeles de la segunda imagen a los de la primera. Los resultados negativos se limitan a cero.

**Multiplicar:**

```python
resultado = cv2.multiply(
    imagen,
    imagen_b,
    scale=1.0 / 255.0
)
```

Multiplica los valores correspondientes y aplica el factor de escala para mantener los resultados dentro del rango habitual de una imagen de 8 bits.

**Dividir:**

```python
divisor = np.where(imagen_b == 0, 1, imagen_b).astype(np.uint8)

resultado = cv2.divide(
    imagen,
    divisor,
    scale=255.0
)
```

Divide los píxeles de la primera imagen entre los de la segunda. Se sustituyen los valores cero del divisor para evitar una división entre cero.

### 6.8 Enmascaramiento

<kbd>Funciones: `cv2.circle()` y `cv2.bitwise_and()`</kbd>

**¿Qué hace?** Permite mostrar solamente una región seleccionada de la imagen.

```python
mascara = np.zeros((alto, ancho), dtype=np.uint8)

cv2.circle(
    mascara,
    (ancho // 2, alto // 2),
    100,
    255,
    -1
)

resultado = cv2.bitwise_and(
    imagen,
    imagen,
    mask=mascara
)
```

**Explicación:**

- `np.zeros()`: crea una máscara negra.
- `cv2.circle()`: dibuja un círculo blanco.
- `255`: representa la región seleccionada.
- `-1`: rellena completamente el círculo.
- `cv2.bitwise_and()`: conserva los píxeles de la imagen donde la máscara es blanca.

### 6.9 Fusión de imágenes

<kbd>Función: `cv2.addWeighted()`</kbd>

**¿Qué hace?** Combina dos imágenes utilizando porcentajes de participación.

```python
resultado = cv2.addWeighted(
    imagen,
    0.6,
    imagen_b,
    0.4,
    0
)
```

**Explicación de parámetros:**

- `imagen`: primera fotografía.
- `0.6`: participa con el 60 %.
- `imagen_b`: segunda fotografía.
- `0.4`: participa con el 40 %.
- `0`: no agrega brillo adicional.

La suma de los porcentajes es 100 %.

---

## 7. ▶️ Ejecutar el programa

Antes de ejecutar, verifica que:

- El entorno virtual esté activado.
- El intérprete de Python sea el correcto.
- Las dos imágenes estén dentro de `imagenes-originales`.
- Los nombres de las imágenes coincidan exactamente con los indicados en el código.
- Ambas imágenes tengan las mismas dimensiones.

En la terminal de VS Code ejecutar:

```powershell
python codigo-proc-img-0777.py
```

El programa mostrará las imágenes una por una. Presiona cualquier tecla mientras la ventana de OpenCV esté activa para continuar con el siguiente resultado.

**Nota:** las ventanas de visualización requieren un entorno gráfico. Ejecuta el programa localmente en VS Code, no en una terminal sin interfaz gráfica.

## 8. 🖼️ Resultados esperados

Al finalizar, la carpeta `resultados-img-0777` tendrá los siguientes archivos:

```text
resultados-img-0777/
│
├── 00-imagen-original.jpg
├── 01-traslacion.jpg
├── 02-rotacion-30-grados.jpg
├── 02-rotacion-45-grados.jpg
├── 02-rotacion-75-grados.jpg
├── 03-volteo-horizontal.jpg
├── 04-volteo-vertical.jpg
├── 05-cizallamiento-horizontal.jpg
├── 06-cizallamiento-vertical.jpg
├── 07-escalado-acercar.jpg
├── 08-escalado-alejar.jpg
├── 09-suma.jpg
├── 10-resta.jpg
├── 11-multiplicacion.jpg
├── 12-division.jpg
├── 13-enmascaramiento.jpg
└── 14-fusion.jpg
```

## 9. 📝 Actividad de aprendizaje

Realiza las siguientes actividades en tu equipo de cómputo:

1. Selecciona dos fotografías diferentes y colócalas en la carpeta correspondiente.
2. Ejecuta el programa y observa la imagen original.
3. Identifica las diferencias entre la imagen original y cada transformación.
4. Compara los resultados de las rotaciones de 30°, 45° y 75°.
5. Identifica las diferencias entre el volteo horizontal y vertical.
6. Modifica los factores de cizallamiento y observa los cambios.
7. Cambia los factores de escalado a `2.0` y `0.25`.
8. Experimenta con diferentes imágenes para las operaciones aritméticas.
9. Cambia el radio del círculo de la máscara.
10. Modifica los porcentajes de fusión a 0.7 y 0.3.

## 10. ❓ Cuestionario de evaluación

1. ¿Qué función de OpenCV permite trasladar una imagen?
2. ¿Qué diferencia existe entre rotación y volteo?
3. ¿Qué sucede cuando se modifica el ángulo de rotación?
4. ¿Para qué se utiliza `cv2.warpAffine()`?
5. ¿Qué diferencia existe entre cizallamiento horizontal y vertical?
6. ¿Qué significa `fx=1.5` en `cv2.resize()`?
7. ¿Por qué las imágenes deben tener las mismas dimensiones para las operaciones aritméticas de esta práctica?
8. ¿Qué sucede cuando se suman dos imágenes?
9. ¿Para qué sirve una máscara?
10. ¿Qué función permite fusionar dos imágenes mediante porcentajes?

## 11. 📋 Evidencias de aprendizaje

| Evidencia | Características | Instrumento |
|---|---|---|
| Carpeta del proyecto | Contiene entorno, imágenes, código y requerimientos. | Lista de cotejo |
| Código Python | Ejecuta las ocho técnicas solicitadas sin errores. | Guía de observación |
| Resultados procesados | Presenta las 17 imágenes generadas, incluida la original. | Lista de cotejo |
| Cuestionario | Responde correctamente los conceptos de procesamiento. | Cuestionario |

## 12. 🏁 Producto final

El estudiante entregará la carpeta `u3-p9-proc-img-0777` con:

- El archivo `codigo-proc-img-0777.py`.
- El archivo `requirements.txt`.
- Las dos imágenes originales.
- La carpeta `resultados-img-0777` con las imágenes procesadas.
- El cuestionario contestado.

**Criterio de logro:** el programa debe ejecutarse correctamente y generar los resultados de traslación, rotación, volteo, cizallamiento, escalado, aritmética de imágenes, enmascaramiento y fusión.

---

**💡 Reto adicional:** modifica el programa para crear una máscara rectangular y otra con forma de triángulo. Compara qué regiones de la fotografía se conservan en cada caso.
