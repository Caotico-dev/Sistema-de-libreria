# Registro de Cambios (CHANGELOG)

Todos los cambios notables en este proyecto están documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere al [Versionado Semántico](https://semver.org/lang/es/).

## [1.0.0] - 2026-12-02

### 🎉 Agregado

#### Gestión de Libros
- ✨ Crear nuevos libros con información completa (título, autor, género, año de publicación)
- ✨ Actualizar información de libros existentes
- ✨ Eliminar libros del catálogo
- ✨ Búsqueda de libros por título (case-insensitive)
- ✨ Visualización de lista de libros en DataGrid
- ✨ Control automático de stock
- ✨ Alertas de stock bajo (≤ 10 unidades)
- ✨ Validaciones de entrada en formulario

#### Gestión de Usuarios
- ✨ Registro de nuevos usuarios
- ✨ Almacenamiento de datos de contacto (correo, dirección, teléfono)
- ✨ Actualización de información de usuario
- ✨ Historial de préstamos por usuario
- ✨ Validaciones de email único

#### Sistema de Préstamos
- ✨ Registro de nuevos préstamos
- ✨ Establecimiento de fechas de devolución
- ✨ Marcación de libros como devueltos
- ✨ Marcación de préstamos como procesados
- ✨ Decremento automático de stock en préstamo
- ✨ Incremento automático de stock al procesar devolución
- ✨ Historial completo de préstamos

#### Dashboard y Reportes
- ✨ Pantalla principal con información importante
- ✨ Alertas en tiempo real de stock bajo
- ✨ Notificaciones de préstamos vencidos
- ✨ ListViews interactivos para alertas
- ✨ Información consolidada de la biblioteca

#### Base de Datos
- ✨ Entity Framework Core DbContext
- ✨ SQLite como motor de base de datos
- ✨ Relaciones Uno-a-Muchos (Libro-Préstamos, Usuario-Préstamos)
- ✨ Claves foráneas automáticas
- ✨ Migración automática de esquema
- ✨ Datos iniciales incluidos

#### Interfaz de Usuario
- ✨ 5 formularios principales integrados
- ✨ DataGridViews para visualización de datos
- ✨ ListViews para alertas
- ✨ Botones de navegación entre formularios
- ✨ Diseño responsive
- ✨ Manejo de eventos de usuario

#### Documentación
- ✨ README.md con descripción completa
- ✨ Guía de instalación detallada
- ✨ Guía de desarrollo
- ✨ Guía de contribución
- ✨ Código de conducta
- ✨ Changelog
- ✨ FAQ con preguntas frecuentes
- ✨ Política de seguridad
- ✨ .gitignore completo
- ✨ Licencia MIT

#### Configuración del Repositorio
- ✨ Estructura del repositorio GitHub
- ✨ Archivo .gitignore optimizado
- ✨ Workflows preparados
- ✨ Configuración de issues y PRs

### 🔒 Seguridad

- ✅ Validación de entrada de usuario en todos los formularios
- ✅ Manejo de excepciones mejorado
- ✅ Protección contra inyección SQL (Entity Framework)
- ✅ Validaciones de datos antes de guardar
- ✅ Gestión apropiada de recursos (using)

### 📝 Notas

Esta es la versión inicial del proyecto. Incluye todas las funcionalidades básicas de un sistema de gestión de bibliotecas.

---

## Versionado

Este proyecto usa [Versionado Semántico](https://semver.org/lang/es/):

```
MAJOR.MINOR.PATCH
```

- **MAJOR (X.0.0):** Cambios incompatibles
- **MINOR (1.X.0):** Nuevas características compatible
- **PATCH (1.0.X):** Correcciones de bugs

### Ejemplos
- `1.0.0` → `1.1.0`: Nueva característica
- `1.0.0` → `1.0.1`: Corrección de bug
- `1.0.0` → `2.0.0`: Cambio importante

---

## 🚧 Roadmap Futuro

### v1.1.0 (Próximo Release)
- [ ] Validaciones mejoradas en formularios
- [ ] Búsqueda avanzada con filtros
- [ ] Optimización de queries LINQ
- [ ] Refactorización de código repetido

### v1.2.0
- [ ] Sistema de autenticación básico
- [ ] Exportación de reportes a PDF
- [ ] Mejora de interfaz
- [ ] Tests unitarios

### v2.0.0
- [ ] Multas por demora de devolución
- [ ] Sistema de reservas
- [ ] Notificaciones por email
- [ ] Renovación de préstamos
- [ ] Rol-based access control

### v3.0.0 (Largo Plazo)
- [ ] Aplicación web (ASP.NET Core)
- [ ] API REST
- [ ] Base de datos SQL Server
- [ ] Aplicación móvil
- [ ] Sistema de notificaciones en tiempo real

---

## Cómo Contribuir

¿Encontraste un bug o tienes una sugerencia?

1. Abre una [Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues)
2. Describe el cambio propuesto
3. Etiquétalo adecuadamente

¿Quieres hacer cambios?

1. Lee [CONTRIBUTING.md](CONTRIBUTING.md)
2. Fork el proyecto
3. Crea tu rama
4. Abre un Pull Request

---

## Enlaces Útiles

- 🐛 [Reportar un Bug](https://github.com/Caotico-dev/Sistema-de-libreria/issues/new?assignees=&labels=bug&title=%5BBUG%5D+&body=)
- 💡 [Solicitar Característica](https://github.com/Caotico-dev/Sistema-de-libreria/issues/new?assignees=&labels=enhancement&title=%5BFEATURE%5D+&body=)
- 📝 [Guía de Instalación](INSTALLATION.md)
- 👨‍💻 [Guía de Desarrollo](DEVELOPMENT.md)
- 🤝 [Guía de Contribución](CONTRIBUTING.md)

---

**Última actualización:** Diciembre 2026

**Versión Actual:** 1.0.0

**Status:** ✅ En desarrollo activo

---

Para más información, visita:
- 🔗 [GitHub Repository](https://github.com/Caotico-dev/Sistema-de-libreria)
- 📧 Email: danieljosez2003@gmail.com