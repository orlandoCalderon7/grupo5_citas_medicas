# Clínica El Buen Pastor · API de Citas Médicas

API RESTful desarrollada en **C# y .NET** para gestionar pacientes, médicos y citas médicas de la Clínica El Buen Pastor. Permite registrar, consultar, confirmar, reprogramar, atender y cancelar citas, aplicando reglas de negocio, validaciones y manejo centralizado de errores.

> Los datos se almacenan **en memoria** mediante colecciones `List<T>`. No usa base de datos, por lo que la información se reinicia cada vez que la API se detiene.

---

## Carátula
- **Curso:** Desarrollo de Servicios Web
- **Docente:** Felix Rafael Contreras Martinez
- **Grupo:** Grupo 5
- **Integrantes:**
  1. Elmer David Querevalu Puescas
  2. Hilda Lisbet Pomacarhua Alberco
  3. Jose Orlando Calderon Agip
- **Enlace al repositorio:** https://github.com/orlandoCalderon7/grupo5_citas_medicas

---

## Contenido

1. [Tecnologías](#tecnologías)
2. [Requisitos](#requisitos)
3. [Instalación y ejecución](#instalación-y-ejecución)
4. [Arquitectura](#arquitectura)
5. [Endpoints](#endpoints)
6. [Reglas de negocio](#reglas-de-negocio)
7. [Validaciones y manejo de errores](#validaciones-y-manejo-de-errores)
8. [Documentación con Scalar](#documentación-con-scalar)
9. [Pruebas con Postman](#pruebas-con-postman)
10. [Datos de ejemplo](#datos-de-ejemplo)
11. [Equipo](#equipo)

---

## Tecnologías

| Tecnología | Uso |
|---|---|
| C# / .NET (ASP.NET Core Web API) | Lenguaje y framework |
| `List<T>` | Almacenamiento en memoria |
| Data Annotations | Validación de DTOs |
| Middleware personalizado | Manejo global de excepciones |
| Postman | Pruebas funcionales y de integración |

---

## Requisitos

- [.NET SDK](https://dotnet.microsoft.com/download) (versión usada: `10.0.402`)
- Git
- Postman (opcional, para las pruebas)
- Visual Studio Code o Visual Studio

---

## Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone <https://github.com/orlandoCalderon7/grupo5_citas_medicas>
cd Clinica_El_Buen_Pastor

# 2. Restaurar dependencias
dotnet restore

# 3. Compilar
dotnet build

# 4. Ejecutar la API en el puerto 5000
dotnet run --project src/ClinicaElBuenPastor.Api --urls "http://localhost:5000"
```

La API queda disponible en `http://localhost:5000`.

**Detener la API:** `Ctrl + C` en la terminal.

> Los datos viven en memoria. Reinicia la API antes de repetir una corrida completa de pruebas.

---

## Arquitectura

El proyecto sigue una **arquitectura por capas** con responsabilidades separadas.

```
Clinica_El_Buen_Pastor/
├── src/
│   └── ClinicaElBuenPastor.Api/
│       ├── Controllers/     # Endpoints HTTP
│       ├── Services/        # Lógica de negocio e interfaces
│       ├── Models/          # Entidades y enumeraciones
│       ├── Dtos/            # Objetos de entrada/salida con validaciones
│       ├── Exceptions/      # Excepciones de dominio
│       ├── Middleware/      # Manejo global de errores
│       └── Program.cs       # Configuración y registro de servicios
├── docs/
│   └── Clinica_El_Buen_Pastor.postman_collection.json
└── README.md
```

### Responsabilidad de cada capa

| Capa | Responsabilidad |
|---|---|
| **Controllers** | Reciben la petición HTTP y devuelven la respuesta. No contienen lógica de negocio. |
| **Services** | Aplican las reglas de negocio y acceden a las listas en memoria. Se inyectan por interfaz. |
| **Models** | Definen las entidades (`Paciente`, `Medico`, `Cita`) y el enum `EstadoCita`. |
| **Dtos** | Definen los datos de entrada y aplican validaciones con anotaciones. |
| **Exceptions** | Representan errores de negocio (no encontrado, conflicto, regla incumplida). |
| **Middleware** | Captura excepciones y devuelve respuestas JSON uniformes. |

---

## Endpoints

### Pacientes

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/pacientes` | Lista los pacientes |
| GET | `/api/pacientes/{id}` | Obtiene un paciente |
| POST | `/api/pacientes` | Crea un paciente |
| PUT | `/api/pacientes/{id}` | Actualiza un paciente |
| DELETE | `/api/pacientes/{id}` | Elimina un paciente |

### Médicos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/medicos` | Lista los médicos |
| GET | `/api/medicos/{id}` | Obtiene un médico |
| POST | `/api/medicos` | Crea un médico |
| PUT | `/api/medicos/{id}` | Actualiza un médico |
| DELETE | `/api/medicos/{id}` | Elimina un médico |

### Citas

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/citas` | Lista citas (filtros: `estado`, `medicoId`) |
| GET | `/api/citas/{id}` | Obtiene una cita |
| POST | `/api/citas` | Crea una cita |
| PUT | `/api/citas/{id}/reprogramar` | Reprograma una cita |
| PATCH | `/api/citas/{id}/confirmar` | Confirma una cita |
| PATCH | `/api/citas/{id}/atender` | Marca la cita como atendida |
| DELETE | `/api/citas/{id}` | Cancela una cita |

### Ejemplo: crear una cita

```http
POST /api/citas
Content-Type: application/json
```

```json
{
  "pacienteId": 1,
  "medicoId": 1,
  "fechaHora": "2026-12-01T10:00:00",
  "motivo": "Consulta general de control"
}
```

Respuesta `201 Created`:

```json
{
  "id": 1,
  "pacienteId": 1,
  "medicoId": 1,
  "fechaHora": "2026-12-01T10:00:00",
  "duracionMinutos": 30,
  "motivo": "Consulta general de control",
  "estado": "Pendiente"
}
```

---

## Reglas de negocio

| # | Regla |
|---|---|
| 1 | Cada cita dura **30 minutos**. |
| 2 | La fecha debe ser **futura**, con al menos **30 minutos de anticipación**. |
| 3 | El horario de atención es de **08:00 a 18:00**. |
| 4 | Un médico **no puede tener dos citas solapadas**. |
| 5 | Un paciente **no puede tener dos citas solapadas**. |
| 6 | El paciente y el médico deben **existir**. |
| 7 | Solo se puede **cancelar con al menos 2 horas** de anticipación. |
| 8 | Reprogramar una cita **Confirmada** la devuelve a **Pendiente**. |
| 9 | Solo se puede **atender** una cita **Confirmada**. |
| 10 | **Atendida** y **Cancelada** son estados terminales: no admiten más cambios. |

### Ciclo de vida de una cita

```
Pendiente ──► Confirmada ──► Atendida
    │             │
    │             └──► (reprogramar) ──► Pendiente
    └──────────────┴──► Cancelada
```

---

## Validaciones y manejo de errores

Un **middleware global** captura todas las excepciones y devuelve un JSON uniforme:

```json
{
  "title": "Regla de negocio incumplida",
  "status": 422,
  "detail": "La cita está Cancelada y ya no admite cambios."
}
```

| Código | Significado | Ejemplo |
|---|---|---|
| 200 / 201 / 204 | Operación exitosa | Crear, listar, cancelar |
| 400 | Datos inválidos | Motivo vacío o IDs en 0 |
| 404 | Recurso no encontrado | `GET /api/citas/999` |
| 409 | Conflicto | Cita solapada |
| 422 | Regla de negocio incumplida | Fecha pasada, cancelar una cita ya cancelada |
| 500 | Error interno | Excepción no controlada |

### Validaciones de entrada (DTOs)

- `pacienteId` y `medicoId`: obligatorios y mayores a 0.
- `fechaHora`: obligatoria, formato ISO 8601.
- `motivo`: obligatorio, entre 5 y 200 caracteres.

---


## Pruebas con Postman

La colección está en `docs/Clinica_El_Buen_Pastor.postman_collection.json`.

### Cómo usarla

1. Abre Postman y pulsa **Import**.
2. Selecciona el archivo JSON.
3. Verifica que la variable `baseUrl` sea `http://localhost:5000`.
4. Inicia la API.
5. Ejecuta **Run collection** en orden: Pacientes, Médicos y Citas.

### Tipos de pruebas

- **Funcionales:** validan cada endpoint de forma individual (códigos 200, 201, 400, 404, 409, 422).
- **De integración:** recorren el ciclo de vida completo de una cita: crear, confirmar, reprogramar, reconfirmar, atender y cancelar.

### Casos cubiertos en Citas

| # | Caso | Esperado |
|---|---|---|
| 1 | Crear cita válida | 201 |
| 2 | Crear cita solapada | 409 |
| 3 | Crear cita con datos inválidos | 400 |
| 4 | Crear cita en fecha pasada | 422 |
| 5 | Crear segunda cita (otro paciente) | 201 |
| 6 | Listar citas | 200 |
| 7 | Filtrar por estado y médico | 200 |
| 8 | Obtener cita por ID | 200 |
| 9 | Obtener cita inexistente | 404 |
| 10 | Atender cita Pendiente | 422 |
| 11 | Confirmar cita | 200 |
| 12 | Reprogramar cita confirmada (vuelve a Pendiente) | 200 |
| 13 | Reconfirmar tras reprogramar | 200 |
| 14 | Atender cita | 200 |
| 15 | Reprogramar cita Atendida | 422 |
| 16 | Cancelar segunda cita | 200/204 |
| 17 | Cancelar cita ya cancelada | 422 |

---

## Datos de ejemplo

La API inicia con datos precargados.

**Pacientes**

| Id | Nombre | Documento | Teléfono |
|---|---|---|---|
| 1 | Ana Torres | 45678912 | 987654321 |
| 2 | Luis Rojas | 70123456 | 912345678 |

**Médicos**

| Id | Nombre | Especialidad |
|---|---|---|
| 1 | Dr. Carlos Medina | <Especialidad> |
| 2 | Dra. Rosa Quispe | <Especialidad> |

---


**Curso:** Desarrollo de Servicios Web
**Institución:** Zegel
