# 🧟‍♂️ Refugio de Supervivientes Zombi

Sistema de gestión y simulación por consola desarrollado en **C**, enfocado en la administración dinámica de memoria, estructuras de datos, manejo seguro de archivos y desarrollo iterativo bajo metodología ágil (**Scrum / Kanban**)[cite: 2, 10].

---

## 📋 Descripción del proyecto

Este programa simula la administración de un refugio postapocalíptico donde el gestor debe tomar decisiones estratégicas para mantener con vida a la población y administrar recursos limitados[cite: 2, 4, 5]. Todo el estado del sistema se maneja sin variables globales y con asignación dinámica de memoria (`malloc`, `realloc` y `free`), garantizando cero fugas de memoria al cerrar[cite: 2, 6].

### ✨ Características principales

* **Gestión dinámica de supervivientes:** Registro, listado, búsqueda y baja de habitantes con crecimiento dinámico de capacidad y validación estricta de datos (edad y salud)[cite: 1, 3, 4].
* **Control de inventario:** Administración de agua, comida, medicamentos y municiones con validaciones que impiden saldos negativos[cite: 1, 4, 5].
* **Bitácora de acontecimientos:** Historial dinámico que registra automáticamente cada ingreso, baja, expedición, pérdida de recursos y evento aleatorio[cite: 1, 4, 5, 6].
* **Expediciones y eventos aleatorios:** Mecánicas basadas en probabilidad (`rand`) que ponen a prueba la estabilidad del refugio (llegada de médicos, ataques de hordas, robos, hallazgo de suministros y cortes de energía)[cite: 1, 5, 6].
* **Persistencia segura:** Guardado atómico mediante archivos temporales (`.tmp` + `rename`) para evitar corrupción de datos y recuperación automática con validación de integridad al iniciar.

---

## 🛠️ Compilación y ejecución

Para compilar el proyecto sin advertencias y con verificación de memoria:

```bash
gcc -Wall -Wextra -g -fsanitize=address practica3.c -o refugio
./refugio
