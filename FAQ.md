# Preguntas Frecuentes (FAQ) ❓

Respuestas a las preguntas más comunes sobre Sistema de Librería.

## 📋 Tabla de Contenidos

- [Instalación](#instalación)
- [Uso](#uso)
- [Base de Datos](#base-de-datos)
- [Problemas Técnicos](#problemas-técnicos)
- [Desarrollo](#desarrollo)
- [Contribución](#contribución)

## 🚀 Instalación

### ¿Qué requisitos necesito?

**Mínimos:**
- Windows 10
- .NET 8.0 SDK
- 500 MB de espacio en disco

**Recomendados:**
- Windows 11
- 8 GB RAM
- Visual Studio 2026 Community
- Conexión a internet

Ver [INSTALLATION.md](INSTALLATION.md) para detalles.

### ¿Cómo instalo el proyecto?

1. Clona el repositorio:
```bash
git clone https://github.com/Caotico-dev/Sistema-de-libreria.git
```

2. Restaura dependencias:
```bash
cd "Sistema de Libreria"
dotnet restore
```

3. Compila:
```bash
dotnet build
```

4. Ejecuta:
```bash
dotnet run
```

### ¿Puedo instalarlo en Linux o Mac?

Actualmente es **Windows only** porque usa **Windows Forms**.

**Futuro:** Se planea crear una versión web (ASP.NET Core) compatible con todas las plataformas.

### ¿Necesito Visual Studio?

**No, es opcional.** Puedes usar:
- ✅ PowerShell + dotnet CLI
- ✅ Visual Studio Code + C# extension
- ✅ Visual Studio Community (recomendado)

### ¿Dónde descargo .NET 8?

Ve a: https://dotnet.microsoft.com/download/dotnet/8.0

Descarga el SDK (no solo Runtime).

## 💻 Uso

### ¿Cómo cambio a idioma español?

Las interfaces están principalmente en español.

Para traducir completamente, ver [DEVELOPMENT.md](DEVELOPMENT.md) - sección Internacionalización.

### ¿Cómo busco un libro?

1. En la pantalla principal, ingresa el título en "Buscar Libro"
2. Haz clic en el botón de búsqueda
3. Si existe, se mostrará en la tabla

La búsqueda es **case-insensitive** (no importa mayúsculas).

### ¿Cómo registro un préstamo?

1. Haz clic en "Gestionar Préstamos"
2. Selecciona el usuario
3. Selecciona el libro
4. Establece fecha de devolución
5. Haz clic en "Registrar Préstamo"

El stock se decrementa automáticamente.

### ¿Cómo registro una devolución?

1. Haz clic en "Gestionar Préstamos"
2. Encuentra el préstamo
3. Haz clic en "Marcar como Devuelto"
4. Haz clic en "Procesar Devolución"

El stock se incrementa automáticamente.

### ¿Puedo editar un libro después de crearlo?

Sí, en "Gestionar Libros" → "Editar Libro" → modifica y guarda.

### ¿Qué significa "Procesado" en préstamos?

- **No:** Préstamo registrado, esperando devolución
- **Sí:** Devolución confirmada y registrada

## 🗄️ Base de Datos

### ¿Dónde está la base de datos?

En: `Sistema de Libreria/Biblioteca.db`

Es un archivo **SQLite** automático.

### ¿Cómo veo los datos directamente?

Descarga [DB Browser for SQLite](https://sqlitebrowser.org/) y abre `Biblioteca.db`.

### ¿Cómo borro la base de datos?

1. Cierra la aplicación
2. Elimina `Biblioteca.db`
3. Abre la aplicación (se recreará vacía)

### ¿Cómo hago backup de datos?

Copia el archivo `Biblioteca.db` a una ubicación segura.

### ¿Puedo usar SQL Server en lugar de SQLite?

Actualmente no, pero está en el roadmap para v2.0.

Ver [CHANGELOG.md](CHANGELOG.md) para futuras versiones.

### ¿Cuántos datos puedo almacenar?

SQLite puede manejar hasta **1 TB teóricamente**.

Para una biblioteca pequeña es más que suficiente.

## 🐛 Problemas Técnicos

### La aplicación no inicia

**Posibles causas:**
1. .NET 8 no está instalado
2. Falta Visual C++ Redistributable
3. Carpeta de permisos incorrectos

**Solución:**
```bash
# Verifica .NET
dotnet --version

# Reinstala si es necesario
```

### "Database is locked"

Significa que otra instancia tiene la BD abierta.

**Solución:**
1. Cierra todas las instancias
2. Elimina `Biblioteca.db-shm` si existe
3. Reinicia

### Los cambios no se guardan

Verifica que la carpeta tenga permisos de escritura.

Si persiste, ejecuta como administrador.

### "Object reference not set to an instance"

Significa que hay un `null` no manejado.

**Si es un error común:**
- Abre una [Issue en GitHub](https://github.com/Caotico-dev/Sistema-de-libreria/issues)
- Proporciona pasos para reproducir

### La búsqueda no funciona

Asegúrate de:
- ✅ Ingresar el título completo (o caracteres iniciales)
- ✅ El libro existe en la BD
- ✅ La base de datos se cargó correctamente

### ¿Por qué es lento?

Si tienes muchos registros (>10,000):

1. Los índices están automáticos en claves primarias
2. Considera fragmentar búsquedas
3. Usa paginación (futuro)

## 👨‍💻 Desarrollo

### ¿Dónde está el código?

En la carpeta `Sistema de Libreria/`:
- `*.cs` - Archivos de código C#
- `Form*.Designer.cs` - Genera automáticamente
- `BibliotecaContext.cs` - Base de datos

### ¿Cómo agrego una nueva característica?

1. Lee [CONTRIBUTING.md](CONTRIBUTING.md)
2. Fork el proyecto
3. Crea rama `feature/nombre`
4. Haz cambios
5. Abre Pull Request

### ¿Cuál es la arquitectura?

Tres capas:
1. **Presentación:** Windows Forms
2. **Datos:** Entity Framework Core
3. **Base de datos:** SQLite

Ver [DEVELOPMENT.md](DEVELOPMENT.md) para detalles.

### ¿Cómo agrego una validación?

En el formulario `Form*.cs`:

```csharp
if (string.IsNullOrWhiteSpace(textBox.Text))
{
	MessageBox.Show("Campo requerido");
	return;
}

// Procesar
```

O en la entidad con Data Annotations.

### ¿Cómo debugueo?

1. Abre en Visual Studio
2. Establece breakpoint (clic en línea)
3. Presiona F5
4. Paso a paso con F10

Ver [DEVELOPMENT.md](DEVELOPMENT.md) para debugging.

## 🤝 Contribución

### ¿Cómo contribuyo?

1. Fork en GitHub
2. Crea rama desde `master`
3. Haz cambios
4. Abre Pull Request

Lee [CONTRIBUTING.md](CONTRIBUTING.md) para guía completa.

### ¿Hay guidelines de código?

Sí, ve [CONTRIBUTING.md](CONTRIBUTING.md) - sección Estándares de Código.

**Resumen:**
- PascalCase para clases/métodos
- camelCase para variables
- Documentación XML en métodos públicos
- Máximo 100 caracteres por línea

### ¿Qué tipos de contribución aceptan?

- ✅ Bug fixes
- ✅ Nuevas características
- ✅ Documentación
- ✅ Optimizaciones
- ✅ Traducciones

### ¿Necesito permiso para contribuir?

**No.** Abre un PR directamente.

Los mantenedores revisarán y comentarán en 48 horas.

### ¿Puedo agregar dependencias?

Sí, pero justifica bien en el PR.

Preferencia por:
- ✅ Paquetes oficiales de Microsoft
- ✅ Proyectos populares y mantenidos
- ❌ Dependencias obscuras

## 📚 Documentación

### ¿Cómo busco algo en la documentación?

- 📖 [README.md](README.md) - Descripción general
- 📦 [INSTALLATION.md](INSTALLATION.md) - Cómo instalar
- 👨‍💻 [DEVELOPMENT.md](DEVELOPMENT.md) - Cómo desarrollar
- 🤝 [CONTRIBUTING.md](CONTRIBUTING.md) - Cómo contribuir
- 🔒 [SECURITY.md](SECURITY.md) - Seguridad
- 🔄 [CHANGELOG.md](CHANGELOG.md) - Historial

### ¿Dónde reporto un error en la documentación?

Abre una [Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues) con etiqueta "documentation".

## 🚀 Mejoras Futuras

### ¿Cuándo llega v2.0?

No hay fecha fija. Depende de:
- Contribuciones
- Tiempo disponible del autor
- Demanda de usuarios

Ver [CHANGELOG.md](CHANGELOG.md) para roadmap.

### ¿Habrá versión web?

Sí está planeado para v3.0.

Sería ASP.NET Core + React/Angular.

### ¿Habrá API?

Sí, está considerado para v3.0.

Permitiría aplicaciones móviles.

### ¿Habrá autenticación?

Sí, está planeado para v2.0.

Incluiría roles (Admin, Bibliotecario, Usuario).

## 📞 ¿Preguntas No Respondidas?

- 🐛 [Abre una Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues)
- 💬 [Usa Discussions](https://github.com/Caotico-dev/Sistema-de-libreria/discussions)
- 📧 Email: danieljosez2003@gmail.com

---

**Última actualización:** Diciembre 2026

**Versión de Documento:** 1.0