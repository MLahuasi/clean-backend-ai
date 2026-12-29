# 🧱 Clean Architecture para Backend

Ejemplo práctico de backend con Arquitectura Limpia, pruebas automatizadas, SQLite y desarrollo asistido por IA con OpenCode y LLMs.

## 🧰 Stack del proyecto

- 🟢 **Node.js** `>=24` (se utilizó `24.18.0` durante la inicialización).
- 📦 **npm** para gestionar dependencias y ejecutar scripts.
- 🔷 **TypeScript** `~5.9.3`, con tipos de Node.js `^24.0.0`.
- 🗄️ **SQLite** como base de datos prevista para el ejemplo.
- 🤖 **OpenCode y LLMs** como apoyo al desarrollo.
- 🧪 **Pruebas automatizadas** previstas; aún no hay framework de pruebas configurado.

## 🚀 Inicialización realizada

En PowerShell, se inicializó el proyecto y se seleccionó Node.js 24.18.0 con NVM para Windows:

```powershell
npm init -y
nvm list
nvm use 24.18.0
npm i
```

`npm init -y` creó el manifiesto inicial. Después se modificó `package.json` manualmente para definir la descripción, el modo ESM, los scripts, el requisito de Node.js y las dependencias de desarrollo: `@types/node` y `typescript`.

En la ejecución registrada de `npm i` se añadieron 3 paquetes y la auditoría indicó 0 vulnerabilidades. El resultado puede cambiar con futuras instalaciones.

## 📚 Documentación

- 🧩 [Capas y módulos](layers-and-modules.md): responsabilidades de las capas del módulo `users`, sus relaciones y estructura actual.

## 🗂️ Estructura creada manualmente

Los comandos `npm init -y` y `npm i` no generan la estructura de capas. Para este ejemplo se crearon manualmente `src/` y los directorios del módulo `users`:

```text
src/
└── users/
    ├── application/
    │   └── use-cases/
    ├── domain/
    │   ├── entities/
    │   └── repositories/
    ├── infrastructure/
    │   └── repositories/
    └── presentation/
```

Esta es la estructura de este ejemplo, no una estructura que npm cree automáticamente.

## 🛠️ Comandos disponibles

Los siguientes comandos están declarados en `package.json`:

| Comando | Propósito previsto | Estado actual |
| --- | --- | --- |
| `npm start` | Iniciar la aplicación. | Sin configurar. |
| `npm run dev` | Ejecutar la aplicación en modo desarrollo. | Sin configurar. |
| `npm test` | Ejecutar las pruebas automatizadas. | Sin configurar. |
| `npm run typecheck` | Comprobar los tipos con TypeScript. | Sin configurar. |

⚠️ Por ahora, todos estos scripts ejecutan `echo "Error: no test specified" && exit 1`. Por tanto, muestran ese mensaje y terminan con código de error `1`; todavía no inician la aplicación ni ejecutan pruebas o comprobaciones de tipos.
