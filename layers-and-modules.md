# 🧩 Capas y módulos

[🏠 Volver al menú principal](README.md)

Este documento describe la estructura actual del módulo `users`. En este proyecto, los directorios se crean manualmente según las necesidades del módulo: no los genera npm y no es obligatorio que todos los módulos tengan exactamente las mismas capas o subdirectorios.

## 🧭 Capas del módulo `users`

### 🎯 Domain — `src/users/domain/`

Contiene las entidades y reglas de negocio de usuarios, junto con las invariantes que mantienen válido su estado. Es independiente de los casos de uso y de detalles tecnológicos como bases de datos, interfaces o frameworks.

- **Entities — `domain/entities/`:** objetos del negocio con identidad y estado; definen comportamientos y reglas para conservar un estado válido.
- **Repositories — `domain/repositories/`:** contratos para consultar y guardar entidades, sin especificar cómo ni dónde se almacenan. Las implementaciones concretas viven en capas externas.

### ⚙️ Application — `src/users/application/`

Contiene los casos de uso y coordina entidades y reglas del dominio para completar acciones del sistema. Define los contratos que necesita para interactuar con componentes externos y no depende de detalles de base de datos, interfaz o framework.

- **Use cases — `application/use-cases/`:** acciones concretas, por ejemplo registrar, iniciar sesión o cerrar sesión; coordinan los pasos de cada acción mediante reglas del dominio y contratos requeridos.

### 🗄️ Infrastructure — `src/users/infrastructure/`

Implementa dependencias concretas requeridas por las capas internas, como repositorios o integraciones con servicios externos.

- **Repositories — `infrastructure/repositories/`:** implementa los contratos de repositorio definidos en el dominio y resuelve el almacenamiento y consulta de entidades. La estructura documentada comienza con almacenamiento en memoria; una futura base de datos puede sustituirlo respetando los contratos, y la configuración de la aplicación deberá seleccionar la implementación.

### 🌐 Presentation — `src/users/presentation/`

Recibe peticiones externas, invoca casos de uso y prepara las respuestas. Puede contener rutas, controladores, validación de entrada y manejo de respuestas y errores.

## 🔄 Relación entre capas

El flujo de una petición va desde presentación hacia aplicación y dominio. La infraestructura proporciona implementaciones de contratos internos; las capas internas no deben depender de detalles de infraestructura.

```mermaid
flowchart LR
    Request["Petición externa"] --> Presentation["🌐 Presentation<br/>Recibe y valida"]
    Presentation --> Application["⚙️ Application<br/>Invoca el caso de uso"]
    Application --> Domain["🎯 Domain<br/>Reglas, entidades y contratos"]
    Application -. "usa contrato" .-> RepositoryPort["Contrato de repositorio<br/>Domain"]
    Infrastructure["🗄️ Infrastructure<br/>Implementación concreta"] -. "implementa" .-> RepositoryPort
    Application --> Response["Respuesta preparada"]
    Presentation --> Response
    Response --> Client["Cliente"]
```

## 📖 Documentación por directorio

- [Domain](src/users/domain/README.md)
- [Domain: entities](src/users/domain/entities/README.md)
- [Domain: repositories](src/users/domain/repositories/README.md)
- [Application](src/users/application/README.md)
- [Application: use cases](src/users/application/use-cases/README.md)
- [Infrastructure](src/users/infrastructure/README.md)
- [Infrastructure: repositories](src/users/infrastructure/repositories/README.md)
- [Presentation](src/users/presentation/README.md)

---

[🏠 Volver al menú principal](README.md) · ⏭️ **Siguiente:** aún no definido.
