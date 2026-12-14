# Backupator2022

Backupator2022 es una aplicación de escritorio para Windows escrita en C# con Windows Forms.

El proyecto se encuentra en una etapa inicial: actualmente contiene la estructura base de una solución .NET Framework 4.7.2, pero todavía no tiene implementada la funcionalidad de respaldo.

## Estado del proyecto

- Plataforma: Windows
- Interfaz: Windows Forms
- Lenguaje: C#
- Framework: .NET Framework 4.7.2
- IDE recomendado: Visual Studio 2022

## Requisitos

- Windows
- Visual Studio 2022
- Carga de trabajo **Desarrollo de escritorio de .NET** con compatibilidad con .NET Framework 4.7.2

## Abrir y ejecutar

1. Abre `Backupator2022.sln` con Visual Studio.
2. Selecciona la configuración `Debug`.
3. Ejecuta el proyecto `Backupator2022`.

También puedes compilarlo desde una Developer Command Prompt con:

```powershell
msbuild Backupator2022.sln /p:Configuration=Debug
```

## Compilar una versión

```powershell
msbuild Backupator2022.sln /p:Configuration=Release
```

El ejecutable generado se ubicará en:

```text
Backupator2022\bin\Release\Backupator2022.exe
```

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para ver los términos completos.

