# Hábitos de escucha musical: Springfield vs. Shelbyville

Análisis exploratorio en Python y pandas sobre 65.079 registros de reproducciones de una plataforma de streaming. El objetivo es responder si la actividad musical cambia según la ciudad y el día de la semana.

> Versión propia, reescrita y ampliada, de un proyecto **aprobado** en el programa de Ciencia de Datos de TripleTen (sprint 3, manipulación de datos). No reproduce el enunciado ni las pistas del curso.

## Problema

Comparar la actividad de los usuarios de dos ciudades (Springfield y Shelbyville) en tres días de la semana, y distinguir si las diferencias se deben a **cuánto escucha cada usuario** o a **cuántos usuarios se conectan**.

## Método

1. **Diagnóstico de calidad.** Encabezados inconsistentes, 10.108 valores ausentes y 3.826 duplicados explícitos.
2. **Limpieza con funciones reutilizables:** normalización de encabezados, imputación de ausentes con la categoría `unknown`, eliminación de duplicados y unificación de variantes de género (`hip`, `hop`, `hip-hop` → `hiphop`).
3. **Comprobaciones automáticas** (`assert`) que detienen el análisis si alguna regla de calidad falla.
4. **Análisis descriptivo** por ciudad y día, con volumen, distribución semanal relativa y reproducciones por usuario activo.

## Hallazgos

| | Springfield | Shelbyville |
|---|---:|---:|
| Reproducciones | 42.741 | 18.512 |
| Usuarios distintos | 29.358 | 12.423 |
| Reproducciones por usuario | 1,46 | 1,49 |
| Peso del miércoles en la semana | 25,9 % | 37,8 % |

- Springfield tiene más del doble de reproducciones, pero **porque tiene más usuarios**. La intensidad de uso es prácticamente igual en ambas ciudades.
- **El miércoles se comporta al revés en cada ciudad.** Es el día de menor actividad en Springfield y el de mayor actividad en Shelbyville.
- Las variaciones entre días se explican por el número de usuarios que se conectan, ya que las reproducciones por usuario activo se mantienen entre 1,31 y 1,34.

![Distribución semanal](figuras/02_distribucion_semanal.png)
![Usuarios y reproducciones por usuario](figuras/03_usuarios_y_reproducciones_por_usuario.png)

## Limitaciones

- Solo hay tres días (lunes, miércoles y viernes) y las horas se concentran en tres franjas (8–9 h, 13–14 h y 20–21 h). Probablemente es una muestra, no el registro completo.
- Se desconocen el periodo y el método de recolección.
- Se asume que `user_id` identifica a un mismo usuario de una sola ciudad.
- El análisis es descriptivo: no incluye pruebas estadísticas ni inferencia causal.

## Cómo reproducirlo

```bash
pip install -r requirements.txt
# coloca music_project_en.csv en data/
jupyter notebook sprint03_habitos_musicales.ipynb
```

Los datos no se incluyen porque fueron suministrados por TripleTen y sus derechos de redistribución no están verificados.

## Tecnologías

Python · pandas · matplotlib · Jupyter

## Competencias demostradas

Diagnóstico y limpieza de datos, funciones reutilizables, validación automática de calidad, análisis comparativo con `groupby` y `crosstab`, normalización para comparar grupos de distinto tamaño, visualización y comunicación prudente de resultados.

## Uso de IA

El proyecto original se desarrolló con apoyo de IA para explicar conceptos y revisar código, y fue aprobado por TripleTen. Esta versión se reestructuró con asistencia de IA (Claude): funciones, comprobaciones, gráficos y la ampliación de reproducciones por usuario. Todas las cifras salen de ejecutar el código sobre los datos y fueron revisadas por la autora.
