# TP2-WPF

Aplicación de escritorio hecha para **Programación 2** que permite **registrar alumnos** y mostrar su información académica en una interfaz gráfica.

## ¿Qué hace este programa?

- Abre una ventana principal con un botón para agregar alumnos.
- Muestra un formulario para cargar datos personales y académicos:
	- Nombre, DNI, Legajo
	- Materia
	- Asistencia
	- Entrega de TP1, TP2, TP3 y TP4
	- Parcial 1, Parcial 2
	- Situación (Promocionó / Rinde final)
	- Nota final
- Guarda los datos en memoria y actualiza una lista visual de alumnos en 3 columnas.

## Lenguaje y tecnologías

- **Lenguaje principal:** C#
- **Framework:** .NET 8
- **UI:** WPF (Windows Presentation Foundation) con XAML
- **Tipo de aplicación:** Desktop para Windows

## Ejecutar el proyecto

Desde la carpeta raíz del repositorio:

```bash
dotnet run --project .\TP2-WPF\TP2-WPF.csproj
```