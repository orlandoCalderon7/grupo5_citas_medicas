# Clínica El Buen Pastor | API de Citas Médicas

API REST en C# y ASP.NET Core (.NET 10) para gestionar pacientes, médicos y citas médicas. Los registros se almacenan en memoria con `List<T>`; no se requiere base de datos, Docker ni autenticación. Los datos se reinician al detener la aplicación.

## Caratula

| Campo | Información |
|---|---|
| Institución | Zegel |
| Curso | Desarrollo de Servicios Web |
| Docente | Felix Rafael Contreras Martinez |
| Grupo | 05 |
| Integrantes | Calderon Agip Jose Orlando |
| | Pomacarhua Alberco Hilda Lisbet |
| | Querevalu Puescas Elmer David |
| Repositorio | [grupo5_citas_medicas](https://github.com/orlandoCalderon7/grupo5_citas_medicas) |
| Link del Video Youtube | https://www.youtube.com/watch?v=0qFmvHeNhsU |
| Link del ONE Drive capturas de pantalla |https://drive.google.com/drive/folders/1dzBQeR2pzeoeP1ct87rt9JAmAWLrV7Su?usp=sharing |

## Indice

1. [Requisitos y ejecución](#1-requisitos-y-ejecución)
2. [Arquitectura](#2-arquitectura)
3. [Endpoints y respuestas](#3-endpoints-y-respuestas)
4. [Reglas de negocio](#4-reglas-de-negocio)
5. [Validaciones y manejo de errores](#5-validaciones-y-manejo-de-errores)
6. [Datos precargados](#6-datos-precargados)
7. [Pruebas con Postman](#7-pruebas-con-postman)
8. [Conclusión](#8-conclusión)

## 1. Requisitos y ejecución

- .NET SDK 10 (el entorno original del equipo utiliza 10.0.402).
- Git y Postman.
- Visual Studio, VS Code o una terminal.

Desde una terminal PowerShell:

```powershell
git clone https://github.com/orlandoCalderon7/grupo5_citas_medicas.git
cd grupo5_citas_medicas
dotnet restore
dotnet build --no-restore
dotnet run --project src/ClinicaElBuenPastor.Api --launch-profile http --urls "http://localhost:5000"
```

Si ya tienes el repositorio, abre su carpeta en vez de clonarlo nuevamente. Mantén la consola abierta.

- API: `http://localhost:5000/api/citas`

El perfil `http` establece `ASPNETCORE_ENVIRONMENT=Development`. El puerto de ejecución se establece explícitamente en 5000. Para detener la aplicación, pulsa `Ctrl+C`.

Para comprobar que la documentación interactiva no se expone en producción, detén la API e inicia:

```powershell
$env:ASPNETCORE_ENVIRONMENT = "Production"
dotnet run --project src/ClinicaElBuenPastor.Api --no-launch-profile --urls "http://localhost:5000"
```

En Production, los endpoints de negocio continúan disponibles y `/scalar/v1` y `/openapi/v1.json` deben devolver 404. Al terminar, detén la API y elimina la variable de entorno de prueba:

```powershell
Remove-Item Env:ASPNETCORE_ENVIRONMENT -ErrorAction SilentlyContinue
```

## 2. Arquitectura

```text
grupo5_citas_medicas/
├── ClinicaElBuenPastor.slnx
├── src/
│   └── ClinicaElBuenPastor.Api/
│       ├── Controllers/      # Rutas y respuestas HTTP
│       ├── Dtos/             # Validación de datos de entrada
│       ├── Exceptions/       # Una excepción de dominio por archivo
│       ├── Middleware/       # GlobalExceptionHandler
│       ├── Models/           # Entidades y EstadoCitaEnum
│       ├── Reglas/           # Horario, estados y solapamiento
│       ├── Services/         # Interfaces, servicios, almacén y datos iniciales
│       ├── Properties/
│       └── Program.cs
├── docs/
│   ├── Clinica_El_Buen_Pastor.postman_collection.json
│   ├── OBSERVACIONES_Y_CAMBIOS.md
│   └── GUIA_PRESENTACION.md
└── README.md
```

Flujo: **cliente → controlador → servicio → almacén en memoria**. Las reglas se aplican en los servicios y los errores se traducen a respuestas HTTP mediante el manejador global.

**POO:** los controladores heredan de `ControllerBase`; las interfaces `IPacienteService`, `IMedicoService` e `ICitaService` definen contratos e implementan abstracción; los servicios encapsulan sus operaciones y el almacén concentra el acceso a las listas internas. La inyección de dependencias utiliza Singleton para conservar los datos durante la ejecución.

## 3. Endpoints y respuestas

Todos los controladores declaran `500` como respuesta inesperada con `ProblemDetails`. Las respuestas específicas por operación están documentadas mediante `ProducesResponseType`.

| Método | Ruta | Éxito | Errores previstos |
|---|---|---:|---|
| GET | `/api/pacientes` | 200 | — |
| GET | `/api/pacientes/{id}` | 200 | 404 |
| POST | `/api/pacientes` | 201 | 400, 409 |
| PUT | `/api/pacientes/{id}` | 200 | 400, 404, 409 |
| DELETE | `/api/pacientes/{id}` | 204 | 404, 409 |
| GET | `/api/medicos` | 200 | — |
| GET | `/api/medicos/{id}` | 200 | 404 |
| POST | `/api/medicos` | 201 | 400 |
| PUT | `/api/medicos/{id}` | 200 | 400, 404 |
| DELETE | `/api/medicos/{id}` | 204 | 404, 409 |
| GET | `/api/citas?estado=Pendiente&medicoId=1` | 200 | 400 |
| GET | `/api/citas/{id}` | 200 | 404 |
| POST | `/api/citas` | 201 | 400, 404, 409, 422 |
| PUT | `/api/citas/{id}/reprogramar` | 200 | 400, 404, 409, 422 |
| PATCH | `/api/citas/{id}/confirmar` | 200 | 404, 422 |
| PATCH | `/api/citas/{id}/atender` | 200 | 404, 422 |
| DELETE | `/api/citas/{id}` | 200 | 404, 422 |

Los filtros de citas son opcionales. DELETE en citas es una cancelación lógica: conserva el historial y devuelve el registro con estado `Cancelada`. DELETE en pacientes y médicos es físico, solamente cuando no hay citas vinculadas.

### Ejemplos de entrada

**POST `/api/pacientes`**

```json
{
  "nombre": "Paciente de prueba",
  "documento": "87654321",
  "telefono": "987654321"
}
```

**POST `/api/medicos`**

```json
{
  "nombre": "Dr. Javier Prueba",
  "especialidad": "Medicina General"
}
```

**POST `/api/citas`**

Para generar un ejemplo válido desde PowerShell con una fecha dinámica en hora local de Perú:

```powershell
$fecha = [DateTime]::UtcNow.AddHours(-5).Date.AddDays(7).AddHours(10).ToString("yyyy-MM-ddTHH:mm:ss")
$body = @{ pacienteId = 1; medicoId = 1; fechaHora = $fecha; motivo = "Consulta general de control" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:5000/api/citas" -ContentType "application/json" -Body $body
```

Resultado esperado: `201 Created`, ID generado, duración 30 y estado `Pendiente`. La primera cita nueva recibe ID 3 cuando la API está recién iniciada.

## 4. Reglas de negocio

| Código | Regla | Implementación |
|---|---|---|
| RN01 | Cada cita dura 30 minutos. | `HorarioCitaReglas` y `CitaService` |
| RN02 | La cita exige 30 minutos de anticipación. | `HorarioCitaReglas` |
| RN03 | Atención 08:00–18:00; último inicio válido 17:30. | `HorarioCitaReglas` |
| RN04 | No se permite superposición del médico ni del paciente. Una cita cancelada libera su horario. | `SolapamientoCitaReglas` |
| RN05 | Paciente y médico deben existir. | `CitaService` |
| RN06 | Cancelar exige 2 horas de anticipación. | `HorarioCitaReglas` |
| RN07 | Solo una cita pendiente se confirma; solo una confirmada se atiende. | `EstadoCitaReglas` |
| RN08 | Reprogramar devuelve el estado a Pendiente. | `CitaService` |
| RN09 | Atendida y Cancelada son estados terminales. | `EstadoCitaReglas` |
| RN10 | El documento de paciente es único al crear y actualizar. | `PacienteService` |
| RN11 | No se eliminan pacientes ni médicos con citas registradas. | `PacienteService` / `MedicoService` |

La fecha se envía como ISO 8601 en hora local de Perú **sin sufijo Z ni desfase**, por ejemplo, el valor generado por el comando anterior. La regla temporal usa UTC-5 para no depender del huso configurado en el servidor.

Ciclo de vida:

```mermaid
stateDiagram-v2
    [*] --> Pendiente: POST /api/citas
    Pendiente --> Confirmada: confirmar
    Confirmada --> Pendiente: reprogramar
    Confirmada --> Atendida: atender
    Pendiente --> Cancelada: cancelar (2 h antes)
    Confirmada --> Cancelada: cancelar (2 h antes)
    Atendida --> [*]
    Cancelada --> [*]
```

Las citas pendientes también pueden reprogramarse. En el alcance académico original, atender requiere confirmación previa; no se añadió una regla que obligue a esperar hasta la hora programada.

## 5. Validaciones y manejo de errores

Los DTO aplican Data Annotations: `Required`, `Range`, `StringLength` y `Phone`. Las fechas de entrada son `DateTime?` con `Required` para que omitirlas devuelva 400. El model binding valida el formato; la anticipación, horarios y solapamientos son reglas de negocio, separadas de los DTO.

| HTTP | Significado |
|---|---|
| 200 | Consulta, actualización o cancelación exitosa. |
| 201 | Recurso creado; incluye cabecera Location. |
| 204 | Eliminación exitosa sin cuerpo. |
| 400 | Datos de entrada inválidos (`ValidationProblemDetails`). |
| 404 | Recurso no encontrado. |
| 409 | Conflicto de horario, documento duplicado o recurso vinculado. |
| 422 | Regla de negocio incumplida. |
| 500 | Error inesperado; mensaje seguro sin datos internos. |

Ejemplo de respuesta **422**:

```json
{
  "title": "Regla de negocio incumplida",
  "status": 422,
  "detail": "Solo se puede atender una cita Confirmada."
}
```

El manejador global centraliza las excepciones. El enum de estado usa un conversor específico en `EstadoCitaEnum` para mantener valores JSON como `"Pendiente"` sin configurar un conversor global en `Program.cs`.

## 6. Datos precargados

| ID | Paciente | Documento | Teléfono |
|---:|---|---|---|
| 1 | Ana Torres | 45678912 | 987654321 |
| 2 | Luis Rojas | 70123456 | 912345678 |

| ID | Médico | Especialidad |
|---:|---|---|
| 1 | Dr. Carlos Medina | Medicina General |
| 2 | Dra. Rosa Quispe | Pediatría |

| ID | Paciente | Médico | Fecha inicial | Estado |
|---:|---:|---:|---|---|
| 1 | 1 | 1 | Mañana, 09:00 | Pendiente |
| 2 | 2 | 2 | Mañana, 10:00 | Confirmada |

Las fechas de muestra se calculan al iniciar el almacén. Todos los datos son ficticios, para demostración.

## 7. Pruebas con Postman

Colección: [`docs/Clinica_El_Buen_Pastor.postman_collection.json`](docs/Clinica_El_Buen_Pastor.postman_collection.json).

1. Inicia la API recién reiniciada, en el puerto 5000.
2. En Postman selecciona **Import** y abre el JSON de la colección.
3. Confirma la variable de colección `baseUrl = http://localhost:5000`, sin barra final. Evita un Environment que sobrescriba esa variable.
4. Selecciona **Run collection**, una iteración y todas las solicitudes en orden.
5. El primer paso genera fechas futuras en hora de Lima y limpia variables de IDs. Los POST exitosos guardan IDs automáticamente.
6. Revisa los resultados de las aserciones. Un 400, 404, 409 o 422 es éxito de la prueba cuando es el código esperado.
7. Reinicia la API antes de repetir la colección completa. No mezcles la corrida con pruebas manuales que alteren los datos.

Se incluyen **34 solicitudes y 75 aserciones programadas**. Cubren los 17 endpoints y verifican estados, validaciones, códigos HTTP y relaciones. No se incorporó un endpoint artificial para provocar un 500: se declara y maneja globalmente.

| N.º | Caso | HTTP esperado |
|---:|---|---:|
| 1 | Listar citas precargadas | 200 |
| 2 | Listar pacientes | 200 |
| 3 | Crear paciente | 201 |
| 4 | Consultar paciente | 200 |
| 5 | Actualizar paciente | 200 |
| 6 | Rechazar documento duplicado al actualizar | 409 |
| 7 | Eliminar paciente sin citas | 204 |
| 8 | Listar médicos | 200 |
| 9 | Crear médico | 201 |
| 10 | Consultar médico | 200 |
| 11 | Actualizar médico | 200 |
| 12 | Eliminar médico sin citas | 204 |
| 13 | Crear cita válida | 201 |
| 14 | Rechazar cruce del médico | 409 |
| 15 | Rechazar cruce del paciente | 409 |
| 16 | Rechazar fecha omitida y datos inválidos | 400 |
| 17 | Rechazar fecha pasada | 422 |
| 18 | Rechazar cita que cruza medianoche | 422 |
| 19 | Rechazar paciente inexistente | 404 |
| 20 | Consultar cita creada | 200 |
| 21 | Filtrar citas por estado y médico | 200 |
| 22 | Consultar cita inexistente | 404 |
| 23 | Rechazar atención sin confirmar | 422 |
| 24 | Confirmar cita | 200 |
| 25 | Reprogramar cita confirmada | 200 |
| 26 | Confirmar nuevamente | 200 |
| 27 | Marcar cita atendida | 200 |
| 28 | Rechazar cambios de cita atendida | 422 |
| 29 | Crear cita para cancelar | 201 |
| 30 | Cancelar cita mediante DELETE lógico | 200 |
| 31 | Rechazar segunda cancelación | 422 |
| 32 | Proteger paciente con citas | 409 |
| 33 | Proteger médico con citas | 409 |
| 34 | Reservar horario liberado tras cancelar | 201 |

Los valores anteriores son resultados esperados. La evidencia real se obtiene al ejecutar la colección y capturar el resumen de Postman; no se deben presentar como resultados ejecutados antes de realizar la corrida.

## 8. Conclusión

La API aplica una arquitectura por capas, usa inyección de dependencias y separa la validación de entrada de las reglas de negocio. El manejo de estados conserva el historial de citas y los controles de disponibilidad reducen conflictos. La documentación de respuestas HTTP y la colección automatizada permiten comprobar el comportamiento del sistema sin depender de una base de datos.


