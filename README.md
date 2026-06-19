# Avalonia UI - Track 02

## Autor

Proyecto académico desarrollado para la práctica de Avalonia UI - Track 02.
Jared Eliezer Cabrera Catalan

CARNET INDEL: 6931969

Práctica desarrollada en **C# con Avalonia UI**, framework multiplataforma compatible con Windows, Linux y macOS.

## Ejercicios incluidos

### Ejercicio 06 - Registro de Beneficiario

Sistema para registrar beneficiarios de una ONG con información personal y socioeconómica.

**Características:**

* TabControl con 4 pestañas.
* Cálculo automático de edad.
* Validación de documentos duplicados.
* Avatar con iniciales.
* Departamento y municipio dependientes.
* Guardar borrador y registro definitivo.

---

### Ejercicio 07 - Agendamiento de Citas

Sistema para programación de citas médicas en una clínica comunitaria.

**Características:**

* Calendario con restricciones de fechas.
* Horarios disponibles dinámicos.
* Selección única de horario.
* Resumen actualizado en tiempo real.
* Recordatorios por SMS.

---

### Ejercicio 08 - Matrícula Escolar

Asistente (Wizard) de inscripción estudiantil en 4 pasos.

**Características:**

* Navegación entre pasos.
* Validaciones por etapa.
* Conservación de datos al retroceder.
* Resumen final de matrícula.
* Confirmación de inscripción.

---

### Ejercicio 09 - Solicitud de Crédito

Formulario para solicitud de crédito en cooperativa agropecuaria.

**Características:**

* Cálculo automático de cuotas.
* Fórmula de amortización francesa.
* Sincronización Slider/TextBox.
* Validaciones de reglamento.
* Guardado de borrador.

---

### Ejercicio 10 - Reporte Ciudadano

Sistema para reportar incidencias municipales.

**Características:**

* Selección visual de incidentes.
* Simulación de ubicación GPS.
* Control de severidad visual.
* Carga de fotografías.
* Notificaciones por SMS.

---

## Tecnologías utilizadas

* C#
* .NET
* Avalonia UI
* AXAML
* MVVM (si fue implementado)

---

## Instrucciones para compilar y ejecutar

### Requisitos previos

* .NET SDK 8.0 o superior.
* Visual Studio 2022, Visual Studio Code o JetBrains Rider.
* Avalonia UI.

### Pasos

1. Abrir la solución (.sln) en Visual Studio 2022.
2. Esperar a que se restauren los paquetes NuGet automáticamente.
3. Si es necesario, ejecutar:

```bash
dotnet restore
```

4. Compilar la solución:

```bash
dotnet build
```

5. Ejecutar el proyecto presionando **F5** o utilizando:

```bash
dotnet run
```

### Configuración utilizada

* Framework: .NET 10
* Interfaz gráfica: Avalonia UI
* Lenguaje: C#
* Arquitectura: MVVM


## Estructura del proyecto

```text
AvaloniaUI/
│
├── Ej06_RegistroBeneficiario
├── Ej07_AgendamientoCitas
├── Ej08_MatriculaEscolar
├── Ej09_SolicitudCredito
├── Ej10_ReporteCiudadano
│
└── README.md
```

---


