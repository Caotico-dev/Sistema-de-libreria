# Guía Detallada de Instalación 📦

Guía paso a paso para instalar y configurar Sistema de Librería en tu máquina.

## 📋 Tabla de Contenidos

1. [Requisitos Previos](#requisitos-previos)
2. [Instalación de Dependencias](#instalación-de-dependencias)
3. [Clonación del Repositorio](#clonación-del-repositorio)
4. [Configuración del Proyecto](#configuración-del-proyecto)
5. [Ejecución](#ejecución)
6. [Verificación](#verificación)
7. [Solución de Problemas](#solución-de-problemas)

## ✅ Requisitos Previos

### Hardware
- **Procesador:** Dual-core o superior
- **RAM:** 4 GB mínimo (8 GB recomendado)
- **Almacenamiento:** 500 MB disponibles
- **Conexión:** Internet para descargar dependencias

### Software
- **Windows:** Windows 10 (Build 1909+) o Windows 11
- **.NET SDK:** 8.0 o superior
- **Git:** 2.40 o superior
- **Visual Studio:** 2022+ (recomendado, opcional)

## 💻 Instalación de Dependencias

### Paso 1: Instalar .NET 8 SDK

#### Opción A: Descarga Oficial
1. Ve a https://dotnet.microsoft.com/download/dotnet/8.0
2. Selecciona "SDK 8.0.x" (no solo Runtime)
3. Descarga el instalador para Windows
4. Ejecuta el instalador
5. Sigue las instrucciones en pantalla

#### Opción B: Package Manager (Windows)
```powershell
winget install Microsoft.DotNet.SDK.8
```

#### Verificar Instalación
```powershell
dotnet --version
```

**Salida esperada:** `8.0.x`

### Paso 2: Instalar Git

#### Opción A: Descarga Oficial
1. Ve a https://git-scm.com/download/win
2. Descarga el instalador
3. Ejecuta el instalador
4. Usa configuración predeterminada

#### Opción B: Package Manager
```powershell
winget install Git.Git
```

#### Verificar Instalación
```powershell
git --version
```

**Salida esperada:** `git version 2.x.x`

### Paso 3: Instalar Visual Studio 2026 (Opcional)

#### Opción A: Descarga Oficial
1. Ve a https://visualstudio.microsoft.com/es/downloads/
2. Descarga Visual Studio Community 2026
3. Ejecuta el Visual Studio Installer
4. Selecciona "Desarrollo para escritorio .NET"
5. Haz clic en Instalar

#### Opción B: Modificar Instalación Existente
1. Abre Visual Studio Installer
2. Haz clic en "Modificar"
3. Selecciona "Desarrollo para escritorio .NET"
4. Haz clic en "Modificar"

### Paso 4: Verificar Instalación Completa

```powershell
# Verificar .NET
dotnet --version

# Verificar Git
git --version

# Verificar PowerShell
$PSVersionTable.PSVersion
```

## 🔄 Clonación del Repositorio

### Opción A: Usando PowerShell/CMD (Recomendado)

1. **Abre PowerShell**
   - Win + R → escribe `powershell` → Enter

2. **Navega a tu carpeta deseada**
```powershell
# Opción 1: Documentos
cd $env:USERPROFILE\Documents

# Opción 2: Crear carpeta personalizada
mkdir "Mis Proyectos"
cd "Mis Proyectos"
```

3. **Clona el repositorio**
```powershell
git clone https://github.com/Caotico-dev/Sistema-de-libreria.git
cd Sistema-de-libreria
```

### Opción B: Usando Visual Studio

1. Abre Visual Studio 2026
2. Haz clic en "Continue without code"
3. Menú: **File** → **Clone Repository**
4. URL: `https://github.com/Caotico-dev/Sistema-de-libreria.git`
5. Ubicación local: Selecciona carpeta destino
6. Haz clic en **Clone**

### Opción C: Usando GitHub Desktop

1. Descarga [GitHub Desktop](https://desktop.github.com/)
2. Inicia sesión con tu cuenta GitHub
3. Menú: **File** → **Clone Repository**
4. URL: `https://github.com/Caotico-dev/Sistema-de-libreria.git`
5. Haz clic en **Clone**

## ⚙️ Configuración del Proyecto

### Paso 1: Abrir la Solución

#### Opción A: Visual Studio (Recomendado)
```powershell
# Desde el directorio de Sistema-de-libreria
start "Sistema de Libreria\Sistema de Libreria.sln"
```

O manualmente:
1. Abre Visual Studio
2. **File** → **Open** → **Project/Solution**
3. Navega a `Sistema de Libreria.sln`
4. Haz clic en Open

#### Opción B: CLI
```powershell
cd "Sistema de Libreria"
dotnet open
```

### Paso 2: Restaurar Dependencias NuGet

#### Opción A: Visual Studio
1. En Solution Explorer, haz clic derecho en la solución
2. Selecciona **Restore NuGet Packages**
3. Espera a que se complete

#### Opción B: CLI
```powershell
cd "Sistema de Libreria"
dotnet restore
```

**Salida esperada:**
```
Restoring packages...
Successfully restored...
```

### Paso 3: Compilar la Solución

#### Opción A: Visual Studio
- Menú: **Build** → **Build Solution**
- O presiona: **Ctrl + Shift + B**

#### Opción B: CLI
```powershell
dotnet build
```

**Salida esperada:**
```
Build succeeded with 0 Warnings.
```

### Paso 4: Verificar Compilación

```powershell
dotnet build --verbosity minimal
```

No debe haber errores ni advertencias.

## 🚀 Ejecución

### Opción A: Visual Studio (Recomendado)

1. **Selecciona proyecto de inicio** (si no está seleccionado)
   - Haz clic derecho en "Sistema de Libreria"
   - Selecciona "Set as Startup Project"

2. **Presiona F5** o haz clic en el botón verde de reproducción

3. **Espera a que se cargue** (puede tomar 10-30 segundos)

4. **Aparecerá la ventana de la aplicación**

### Opción B: CLI

```powershell
cd "Sistema de Libreria"
dotnet run
```

**Salida esperada:**
```
Building...
Build succeeded
Running...
```

### Opción C: Desde el Ejecutable

```powershell
# Publicar
cd "Sistema de Libreria"
dotnet publish -c Release

# Ejecutar
cd bin\Release\net8.0-windows\publish
.\Sistema\ de\ Libreria.exe
```

## ✅ Verificación de Instalación

### Checklist

- [ ] .NET 8 SDK está instalado
- [ ] Git está instalado
- [ ] Repositorio clonado correctamente
- [ ] NuGet packages restaurados
- [ ] Proyecto compila sin errores
- [ ] Base de datos se crea al ejecutar
- [ ] Aplicación se abre correctamente
- [ ] Puedes ver la pantalla principal

### Verificaciones Adicionales

#### 1. Verificar .NET SDK
```powershell
dotnet --version
dotnet --list-sdks
```

#### 2. Verificar Git
```powershell
git --version
git config --global user.name
```

#### 3. Verificar Proyecto
```powershell
cd "Sistema de Libreria"
dotnet list package
```

**Debe mostrar:**
```
Microsoft.EntityFrameworkCore.Sqlite
```

## 🐛 Solución de Problemas

### "dotnet: The term 'dotnet' is not recognized"

**Problema:** .NET SDK no está en el PATH

**Solución:**
1. Reinicia PowerShell/CMD
2. Si persiste, reinstala .NET SDK
3. Verifica: `dotnet --version`

### "git: The term 'git' is not recognized"

**Problema:** Git no está instalado o no en PATH

**Solución:**
1. Reinstala Git desde https://git-scm.com
2. Reinicia PowerShell/CMD
3. Verifica: `git --version`

### "Build failed"

**Problema:** Compilación fallida

**Solución:**
```powershell
# Limpia build anterior
dotnet clean

# Restaura dependencias
dotnet restore

# Intenta compilar de nuevo
dotnet build
```

### "Database is locked"

**Problema:** Otra instancia tiene la base de datos abierta

**Solución:**
1. Cierra todas las instancias de la aplicación
2. Elimina `Biblioteca.db-shm` si existe
3. Reinicia la aplicación

### "Could not find Biblioteca.db"

**Problema:** Base de datos no se crea automáticamente

**Solución:**
1. Verifica permisos de escritura en la carpeta
2. Intenta ejecutar como administrador
3. Verifica que EF Core está restaurado

### Puerto ya está en uso

**Problema:** Otro proceso usa el puerto

**Solución:**
```powershell
# Encuentra el proceso
Get-Process | Where-Object {$_.MainWindowTitle -like "*Libreria*"}

# Termina el proceso si es necesario
Stop-Process -Name "Sistema de Libreria" -Force
```

### Visual Studio no reconoce el proyecto

**Problema:** Problemas de configuración

**Solución:**
1. Cierra Visual Studio
2. Elimina carpeta `.vs`:
   ```powershell
   Get-Item ".vs" -Hidden | Remove-Item -Recurse
   ```
3. Abre nuevamente Visual Studio

### NuGet Packages no se restauran

**Problema:** Problemas de conectividad o caché

**Solución:**
```powershell
# Limpia NuGet cache
dotnet nuget locals all --clear

# Restaura de nuevo
dotnet restore --no-cache
```

## 📞 Obtener Ayuda

- 📖 Lee [README.md](README.md)
- 💬 Abre una [Issue en GitHub](https://github.com/Caotico-dev/Sistema-de-libreria/issues)
- 📧 Email: danieljosez2003@gmail.com
- ❓ Consulta [FAQ.md](FAQ.md)

## 🎯 Próximos Pasos

Una vez instalado:

1. Lee [DEVELOPMENT.md](DEVELOPMENT.md) para entender la arquitectura
2. Explora el código fuente
3. Consulta [FAQ.md](FAQ.md) para preguntas
4. Lee [CONTRIBUTING.md](CONTRIBUTING.md) si quieres contribuir

---

**¡Instalación completada!** 🎉

Tu Sistema de Librería está listo para usar.