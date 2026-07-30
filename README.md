# Mi Primer Repositorio - Lenguaje de Programación Visual (LPV 2026)

Este repositorio contiene un proyecto inicial y estructurado para la asignatura **Lenguaje de Programación Visual**, desarrollado en **Python** utilizando **Poetry** para la gestión de dependencias.

---

## 👨‍💻 Datos del Alumno

- **Autor / Usuario:** Carlos Benítez (`carlobeni`)
- **Correo electrónico:** [carlosbenitez.dev.acct@gmail.com](mailto:carlosbenitez.dev.acct@gmail.com)
- **Materia:** Lenguaje de Programación Visual (LPV 2026)
- **Repositorio:** `Mi-primer-repo-LPV2026-2`

---

## 📁 Estructura del Proyecto

```text
Mi-primer-repo-LPV2026-2/
│
├── src/
│   └── main.py          # Script principal con ejemplo práctico (numpy y matplotlib)
│
├── pyproject.toml       # Configuración del proyecto y definición de dependencias (Poetry)
├── poetry.lock          # Registro de versiones exactas de las dependencias instaladas
└── README.md            # Documentación del proyecto
```

---

## 🛠️ Tecnologías y Librerías

- **[Python](https://www.python.org/)** (>= 3.12)
- **[Poetry](https://python-poetry.org/)** - Gestor de entornos y paquetes
- **[NumPy](https://numpy.org/)** - Cálculo numérico y manejo de arreglos
- **[Matplotlib](https://matplotlib.org/)** - Generación y visualización de funciones/gráficos

---

## 🚀 Instrucciones de Ejecución

### 1. Requisitos previos
Asegúrate de tener instalados:
- Python 3.12 o superior.
- Poetry instalado globalmente o en tu entorno de desarrollo.

### 2. Instalación de dependencias
Clona el repositorio e instala las dependencias mediante Poetry:

```bash
poetry install
```

### 3. Ejecución del programa
Para ejecutar el script principal `src/main.py`:

```bash
poetry run python src/main.py
```

O activando el entorno virtual de Poetry:

```bash
poetry shell
python src/main.py
```

---

## 📊 Descripción del Ejemplo (`src/main.py`)

El archivo `src/main.py` genera una gráfica sencilla de la función trigonométrica $y = \sin(x)$ en el intervalo $[0, 2\pi]$ utilizando `numpy` para el cálculo vectorial y `matplotlib` para la representación visual en ventana interactiva.
