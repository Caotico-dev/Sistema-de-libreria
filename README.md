# Sistema de Librería 📚

Un sistema completo de gestión de bibliotecas desarrollado en **C# con .NET 8** y **Windows Forms**, utilizando Entity Framework Core para la persistencia de datos.

[![.NET](https://img.shields.io/badge/.NET-8.0-blue.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-Caotico--dev-black.svg)](https://github.com/Caotico-dev)
[![Status](https://img.shields.io/badge/status-Active-success.svg)]()

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características Principales](#características-principales)
- [Tecnologías](#tecnologías)
- [Instalación Rápida](#instalación-rápida)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Modelo de Datos](#modelo-de-datos)
- [Guía de Uso](#guía-de-uso)
- [Mejoras Futuras](#mejoras-futuras)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## 📖 Descripción

Sistema de Librería es una aplicación de escritorio que permite gestionar de manera eficiente una biblioteca. Proporciona funcionalidades para administrar libros, usuarios, y registrar préstamos, con un control automático de devoluciones y alertas de stock bajo.

### Objetivo Principal
Facilitar la administración completa de una biblioteca pequeña o mediana, automatizando procesos de préstamo, devolución y control de inventario.

## ✨ Características Principales

### 📖 Gestión de Libros
- ✅ Crear nuevos libros con información completa
- ✅ Actualizar datos de libros existentes
- ✅ Eliminar libros del catálogo
- ✅ Control automático de stock
- ✅ Búsqueda rápida por título
- ✅ Alertas de stock bajo (≤ 10 unidades)

### 👥 Gestión de Usuarios
- ✅ Registrar nuevos usuarios
- ✅ Almacenar datos de contacto (correo, teléfono, dirección)
- ✅ Historial completo de préstamos
- ✅ Actualizar información de usuario

### 🎫 Sistema de Préstamos
- ✅ Registrar préstamos de libros
- ✅ Establecer fechas de devolución
- ✅ Registrar devoluciones
- ✅ Marcar préstamos como procesados
- ✅ Historial de transacciones

### ⚠️ Reportes y Alertas
- ✅ Alertas en tiempo real de stock bajo
- ✅ Notificaciones de préstamos vencidos
- ✅ Dashboard con información importante

## 🛠️ Tecnologías

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| .NET | 8.0 | Framework base |
| C# | 11+ | Lenguaje de programación |
| Windows Forms | - | Interfaz gráfica |
| Entity Framework Core | 9.0 | ORM |
| SQLite | 3 | Base de datos |

## 🚀 Instalación Rápida

### Requisitos Previos
- Windows 10/11
- .NET 8.0 SDK
- Git
- Visual Studio 2022+ (opcional)

### Pasos

1. **Clonar el repositorio**
```bash
git clone https://github.com/Caotico-dev/Sistema-de-libreria.git
cd Sistema-de-libreria
```

2. **Restaurar dependencias**
```bash
cd "Sistema de Libreria"
dotnet restore
```

3. **Compilar**
```bash
dotnet build
```

4. **Ejecutar**
```bash
dotnet run
```

Para instalación detallada, consulta [INSTALLATION.md](INSTALLATION.md)

## 📂 Estructura del Proyecto

```
Sistema-de-libreria/
│
├── Sistema de Libreria/
│   ├── Models/
│   │   ├── Libros.cs                 # Entidad de libros
│   │   ├── Usuario.cs                # Entidad de usuarios
│   │   └── Prestamos.cs              # Entidad de préstamos
│   │
│   ├── Data/
│   │   └── BibliotecaContext.cs      # DbContext de Entity Framework
│   │
│   ├── Forms/
│   │   ├── Form1.cs (FormInico)      # Pantalla principal/Dashboard
│   │   ├── Form2.cs (FormLibro)      # Gestión de libros
│   │   ├── Form3.cs                  # Gestiónde préstamos
│   │   ├── Form4.cs                  # Gestión de usuarios
│   │   └── Form5.cs                  # Componentes adicionales
│   │
│   ├── Properties/
│   │   └── Resources.resx            # Recursos de la aplicación
│   │
│   ├── Biblioteca.db                 # Base de datos (se genera)
│   ├── Program.cs                    # Punto de entrada
│   └── Sistema de Libreria.csproj    # Archivo del proyecto
│
├── .gitignore                         # Archivos a ignorar
├── .github/                           # Configuración GitHub
├── LICENSE                            # Licencia MIT
├── README.md                          # Este archivo
├── CONTRIBUTING.md                    # Guía de contribución
├── INSTALLATION.md                    # Guía de instalación
├── CODE_OF_CONDUCT.md                 # Código de conducta
├── CHANGELOG.md                        # Registro de cambios
├── SECURITY.md                         # Política de seguridad
├── DEVELOPMENT.md                      # Guía de desarrollo
├── FAQ.md                              # Preguntas frecuentes
└── Sistema de Libreria.sln            # Archivo de solución
```

## 🗄️ Modelo de Datos

### Diagrama de Relaciones

```
┌──────────────────┐         ┌─────────────────┐
│     LIBROS       │         │    USUARIOS     │
├──────────────────┤         ├─────────────────┤
│ PK: LibroId      │◄─────┬─►│ PK: UsuarioId   │
│ Titulo           │      │  │ Nombre          │
│ Autor            │      │  │ Correo          │
│ Genero           │      │  │ Direccion       │
│ AñosPublicacion  │      │  │ Telefono        │
│ Stock            │      │  └─────────────────┘
│ Cantidad         │   PRESTAMOS
└──────────────────┘   ┌──────────────┐
					   │ PK: PrestamoId
					   │ FK: LibroId   │
					   │ FK: UsuarioId │
					   │ FechaPrestamo │
					   │ FechaDevolucion
					   │ Devuelto      │
					   │ Procesado     │
					   └──────────────┘
```

### Tablas Principales

**LIBROS**
| Campo | Tipo | PK/FK |
|-------|------|-------|
| LibroId | int | PK |
| Titulo | string | - |
| Autor | string | - |
| Genero | string | - |
| AñosPublicacion | int | - |
| Stock | int | - |
| Cantidad | int | - |

**USUARIOS**
| Campo | Tipo | PK/FK |
|-------|------|-------|
| UsuarioId | int | PK |
| Nombre | string | - |
| CorreoElectronico | string | - |
| Direccion | string | - |
| Telefono | string | - |

**PRESTAMOS**
| Campo | Tipo | PK/FK |
|-------|------|-------|
| PrestamoId | int | PK |
| UsuarioId | int | FK |
| LibroId | int | FK |
| FechaPrestamo | DateTime | - |
| FechaDevolucion | DateTime | - |
| Devuelto | bool | - |
| Procesado | bool | - |

## 💻 Guía de Uso

### Pantalla Principal (FormInico)
La pantalla de inicio muestra:
- 📚 Lista de todos los libros disponibles
- ⚠️ Alertas de libros con stock bajo
- 🚨 Préstamos vencidos pendientes
- 🔘 Botones de navegación

### Gestionar Libros (FormLibro)
- ➕ Crear nuevo libro
- ✏️ Editar información de libro
- 🗑️ Eliminar libro
- 🔍 Buscar por ID o título

### Gestionar Préstamos
- ➕ Registrar nuevo préstamo
- ✅ Marcar como devuelto
- 🔄 Renovar préstamo
- 📋 Ver historial

## 🚧 Mejoras Futuras

- [ ] Autenticación de usuarios con roles
- [ ] Multas por demora de devolución
- [ ] Exportación de reportes a PDF
- [ ] Sistema de reservas
- [ ] Notificaciones por email
- [ ] Renovación automática de préstamos
- [ ] Búsqueda avanzada
- [ ] Base de datos en SQL Server
- [ ] Aplicación Web (ASP.NET)
- [ ] API REST
- [ ] Unit Tests
- [ ] Internacionalización

## 🐛 Solución de Problemas

### La BD no se crea
Verifica permisos de escritura en la carpeta del proyecto.

### Error "Database is locked"
Cierra todas las instancias de la aplicación y reinicia.

### Los datos no se guardan
Asegúrate de llamar a `SaveChanges()` en el contexto.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Por favor:

1. Lee [CONTRIBUTING.md](CONTRIBUTING.md)
2. Fork el proyecto
3. Crea tu rama (`git checkout -b feature/amazing`)
4. Commit cambios (`git commit -m 'Add amazing feature'`)
5. Push (`git push origin feature/amazing`)
6. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo licencia **MIT**. Ver [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Caotico-dev**
- 🔗 GitHub: [@Caotico-dev](https://github.com/Caotico-dev)
- 📧 Email: danieljosez2003@gmail.com

## 📞 Soporte

¿Preguntas?
- 📋 [Abre un Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues)
- 💬 [Discusiones](https://github.com/Caotico-dev/Sistema-de-libreria/discussions)
- 📖 Lee [FAQ.md](FAQ.md)

## 📚 Documentación Adicional

- [Guía de Instalación](INSTALLATION.md)
- [Guía de Desarrollo](DEVELOPMENT.md)
- [Guía de Contribución](CONTRIBUTING.md)
- [Preguntas Frecuentes](FAQ.md)
- [Registro de Cambios](CHANGELOG.md)

---

**Versión:** 1.0.0  
**Última actualización:** Diciembre 2026  
**Status:** ✅ En desarrollo activo 