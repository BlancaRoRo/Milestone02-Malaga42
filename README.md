*Este proyecto ha sido creado como parte del currículo de 42 por blromero*

# **'Descripción'**
Este repositorio contiene el ***Milestone 02*** del currículo de 42 Málaga: un conjunto de módulos para aprender ***Python*** paso a paso, desde lo más básico hasta la programación orientada a objetos avanzada y la validación de datos.

Cada módulo está dividido en ejercicios (`ex0`, `ex1`, ...) que aumentan de dificultad. El objetivo principal es entender cómo funciona el lenguaje: tipos de datos, control de errores, estructuras de datos, archivos, organización del código en paquetes, entornos virtuales, clases abstractas y patrones de diseño.

Todo el código está escrito con **type hints** y comprobado con **mypy**.

# **'Instrucciones'**

*Ejecución*
Cada ejercicio es un script independiente que se ejecuta directamente con Python:

`python3 M00/ex0/ft_hello_garden.py`

Algunos ejercicios reciben argumentos por línea de comandos:

`python3 M03/ex4/ft_inventory_system.py sword:1 potion:5`

*Comprobación de tipos*
`mypy M01/ex6/ft_garden_analytics.py`

*Entorno virtual*
Los ejercicios que usan librerías externas necesitan un entorno virtual:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r M05-07/ex0/requirements.txt   # pandas, numpy
pip install -r M05-07/ex1/requirements.txt   # python-dotenv
pip install pydantic                          # M09
```

*Instalación*
Tan solo debes descargar o clonar este repositorio y ejecutar los ejercicios en tu entorno local (Python 3.10 o superior).

# **'Estructura del proyecto'**

Los módulos se pueden agrupar en tres bloques según lo que trabajan.

## 1. Fundamentos del lenguaje
Sintaxis básica, tipos de datos y control de errores.

| Módulo | Ejercicios | Qué se trabaja |
|--------|------------|----------------|
| **M00** — Primeros pasos | `ft_hello_garden`, `ft_plot_area`, `ft_harvest_total`, `ft_count_harvest_iterative`, `ft_count_harvest_recursive`, ... | Funciones, `input`, operaciones, condicionales, bucles y recursividad |
| **M01** — Clases y objetos | `ft_garden_data`, `ft_plant_growth`, `ft_plant_factory`, `ft_garden_security`, `ft_plant_types`, `ft_garden_analytics` | Clases, `__init__`, encapsulación con getters/setters, herencia, clases anidadas, `@staticmethod` y `@classmethod` |
| **M02** — Excepciones | `ft_first_exception`, `ft_raise_exception`, `ft_different_errors`, `ft_custom_errors`, `ft_finally_block` | `try`/`except`, `raise`, tipos de errores, jerarquía de excepciones propias y `finally` |

## 2. Datos, archivos y organización del código
Cómo se guardan y procesan los datos, cómo se trabaja con archivos y cómo se organiza un proyecto en Python.

| Módulo | Ejercicios | Qué se trabaja |
|--------|------------|----------------|
| **M03** — Estructuras de datos | `ft_command_quest`, `ft_score_analytics`, `ft_coordinate_system`, `ft_achievement_tracker`, `ft_inventory_system`, `ft_data_stream`, `ft_data_alchemist` | Argumentos con `sys.argv`, listas, tuplas, sets, diccionarios, generadores con `yield` y comprensiones |
| **M04** — Archivos y flujos | `ft_ancient_text`, `ft_archive_creation`, `ft_stream_management`, `ft_vault_security` | Abrir, leer y escribir archivos, `stdin`/`stdout`/`stderr`, gestión de errores de E/S y `with` |
| **M05-07** — Paquetes y entorno | `alchemy/`, `ft_alembic_*`, `ft_distillation_0`, `ft_transmutation_0`, `ft_kaboom_*`, `ex0/`, `ex1/` | Módulos y paquetes, `__init__.py`, imports absolutos y relativos, importaciones circulares, entornos virtuales, `requirements.txt` y variables de entorno con `.env` |

## 3. POO avanzada y validación de datos
Diseño de código reutilizable y validación de datos con librerías externas.

| Módulo | Ejercicios | Qué se trabaja |
|--------|------------|----------------|
| **M06-08** — Abstracción y patrones | `data_processor`, `data_stream`, `data_pipeline`, `ex3/`, `ex4/`, `battle`, `capacitor`, `tournament` | Clases abstractas (`ABC`, `@abstractmethod`), polimorfismo, `Protocol`, patrón *Factory*, patrón *Strategy* y sistemas de plugins |
| **M09** — Validación con Pydantic | `space_station`, `alien_contact`, `space_crew` | Modelos con `BaseModel`, `Field`, `Enum`, validadores propios con `model_validator` y gestión de `ValidationError` |

## Otros archivos
* **`requirements.txt`**: dependencias de los ejercicios que usan librerías externas.
* **`.env.example`**: plantilla con las variables de entorno necesarias. Se copia como `.env` y se rellena con los valores reales (el `.env` no se sube al repositorio).
* **`.gitignore`**: evita subir entornos virtuales, cachés de Python y archivos con secretos.

## Recursos
*   **Documentación oficial de Python:** Utilizada para entender el comportamiento de cada función, módulo y estructura del lenguaje.
*   **mypy:** Utilizado para comprobar que los type hints son correctos en todos los ejercicios.
*   **IA:** Usada como apoyo para la resolución de dudas específicas y la revisión de conceptos.
