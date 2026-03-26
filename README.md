# Sistema de Gestión de Ventanillas - Banco "Tu Plata es Mía"

Sistema de gestión de atención en ventanillas bancarias desarrollado en C# (.NET), aplicando estructuras de datos recursivas (listas y colas) y simulación de atención con colas de prioridad.

## Descripción

El sistema administra la atención de clientes en ventanillas de un banco, gestionando cajeros, servicios (depósitos, retiros, pagos) y atenciones. Incluye una simulación en tiempo real que distribuye clientes en ventanillas preferenciales y normales según su prioridad, con colas de capacidad limitada y tiempos de atención diferenciados.

## Estructura de Clases

```
CClientes          → Datos del cliente, cálculo de edad, prioridad y tipo de ventanilla
CCajero             → Datos del cajero asignado a ventanilla
Servicios           → Tipos de operación (depósitos, retiros, pagos)
Atenciones          → Registro de cada atención con ticket, monto y duración
Ventanilla          → Ventanilla física con cajero, estado y tipo (preferencial/normal)

CLista              → Lista enlazada recursiva genérica (almacena todas las entidades)
cCola               → Cola recursiva genérica (FIFO)
CColaPrioridad      → Cola con ordenamiento por prioridad

CGestionBanco       → Clase gestora principal (registro, listados, reportes, simulación)
CMenu               → Menú interactivo por consola
CBiblioteca          → Validaciones utilitarias (DNI, email, teléfono)
```

## Sistema de Prioridades

| Tipo de cliente         | Prioridad | Ventanilla     | Tiempo de atención |
|-------------------------|-----------|----------------|--------------------|
| Con niños               | 1 (alta)  | Preferencial   | 5 segundos         |
| Mayor de 60 años        | 2         | Preferencial   | 7 segundos         |
| Con discapacidad        | 2         | Preferencial   | 6 segundos         |
| Cliente común           | 3 (baja)  | Normal         | 3-5 segundos       |

## Modelo de Ventanillas

```
Preferencial    Ventanilla 2    Ventanilla 3    Ventanilla 4    Ventanilla 5
(ilimitada)     (máx. 4)        (máx. 4)        (máx. 4)        (máx. 4)
    │               │               │               │               │
    ▼               ▼               ▼               ▼               ▼
  >60 años      Normal          Normal          Normal          Normal
  Con niños     Normal          Normal          Normal          Normal
  Discapac.     Normal          Normal          Normal          Normal
                Normal          Normal          Normal          Normal
```

## Funcionalidades

### Registro
- Clientes (con validación de DNI, email, teléfono)
- Cajeros
- Servicios bancarios
- Ventanillas
- Atenciones (emisión de ticket)

### Listados
- Clientes, cajeros, servicios, ventanillas y atenciones registradas

### Reportes
- Atenciones por servicio entre dos fechas
- Totales de retiros/depósitos por servicio entre dos fechas
- Atenciones realizadas por cajero
- Transacciones por cliente (últimos 2 meses) → exportable a TXT
- Reporte por ventanilla y atenciones → exportable a TXT
- Historial de atenciones por cliente

### Simulación
- Carga masiva de clientes desde archivo CSV
- Distribución balanceada en colas por ventanilla
- Simulación tick-a-tick con controles (pausar/reanudar/salir)
- Asignación automática de servicios y montos
- Registro de atenciones al finalizar cada operación

## Conceptos Aplicados

- **Estructuras de datos recursivas:** listas enlazadas (`CLista`) y colas (`cCola`) implementadas sin usar colecciones del framework
- **Colas de prioridad:** ordenamiento automático por nivel de prioridad al encolar clientes (`CColaPrioridad`)
- **Recursividad:** todos los recorridos, búsquedas, conteos y reportes se realizan de forma recursiva
- **Encapsulamiento:** atributos privados con propiedades públicas de acceso
- **Simulación en tiempo real:** procesamiento concurrente de ventanillas con control de teclado
- **Exportación de datos:** generación de reportes en archivos TXT
- **Validaciones:** DNI (8 dígitos), email (contiene @), teléfono (9 dígitos)

## Archivos del Proyecto

| Archivo             | Descripción                                      |
|---------------------|--------------------------------------------------|
| `Program.cs`        | Punto de entrada de la aplicación                |
| `CMenu.cs`          | Menú interactivo principal                       |
| `CGestionBanco.cs`  | Lógica de negocio, reportes y simulación         |
| `CClientes.cs`      | Clase cliente con prioridad y tipo de ventanilla |
| `CCajero.cs`        | Clase cajero                                     |
| `Servicios.cs`      | Clase servicio bancario                          |
| `Atenciones.cs`     | Clase atención/ticket                            |
| `Ventanilla.cs`     | Clase ventanilla con estado                      |
| `CLista.cs`         | Lista enlazada recursiva genérica                |
| `cCola.cs`          | Cola recursiva genérica                          |
| `CColaPrioridad.cs` | Cola con prioridad para clientes                 |
| `CBiblioteca.cs`    | Funciones de validación                          |

## Compilación

El proyecto fue desarrollado en **Visual Studio** (Windows) con **.NET Console App**:

1. Abrir Visual Studio y crear un proyecto de consola C#
2. Agregar todos los archivos `.cs` al proyecto
3. Compilar y ejecutar (Ctrl + F5)

## Tecnologías

- C# (.NET)
- Visual Studio (IDE)
- Estructuras de datos recursivas
- Programación Orientada a Objetos
