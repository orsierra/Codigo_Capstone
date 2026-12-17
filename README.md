# Sistema de gestión académica para un colegio

Aplicación web en Django que centraliza la gestión académica y administrativa de un colegio de caso de estudio. Es un proyecto de título grupal de Ingeniería en Informática, Duoc UC, 2024.

## Problema

Los procesos académicos del colegio estaban repartidos en sistemas aislados. La aplicación reúne en un solo lugar los cursos, los alumnos, la asistencia, las calificaciones y los informes.

## Qué hace

- **Profesores:** libro de clases, asistencia, calificaciones, observaciones, bitácora e informes por curso.
- **Alumnos:** consulta de asistencia y notas.
- **Apoderados:** consulta de asistencia, notas y observaciones, con notificaciones.
- **Dirección y subdirección:** planificación académica e informes académicos y financieros.
- **Matrícula y finanzas:** admisión de estudiantes, pagos y contratos.
- **Sostenedor:** vista de los establecimientos.

Los informes y contratos se pueden descargar en PDF.

## Tecnologías

Python, Django 5.1, SQLite, HTML, CSS, pandas y WeasyPrint (PDF).

## Cómo ejecutarlo

```bash
git clone https://github.com/orsierra/Codigo_Capstone.git
cd Codigo_Capstone
python -m venv venv
venv\Scripts\activate        # En Linux o macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

La aplicación queda en http://127.0.0.1:8000/. WeasyPrint puede pedir bibliotecas adicionales del sistema en Windows.

## Estructura

- `Colegio/`: configuración del proyecto Django.
- `core/`: modelos, vistas, formularios, plantillas y comandos de carga de datos.
- `scripts/`: respaldo diario de la base de datos.

## Datos

Los establecimientos y usuarios incluidos son de ejemplo.

## Equipo

Proyecto desarrollado por un equipo de tres estudiantes.
