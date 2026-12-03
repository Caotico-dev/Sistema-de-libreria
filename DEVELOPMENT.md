# Guía de Desarrollo 👨‍💻

Guía completa para desarrolladores que deseen entender y contribuir al código de Sistema de Librería.

## 📋 Tabla de Contenidos

- [Arquitectura del Proyecto](#arquitectura-del-proyecto)
- [Estructura de Carpetas](#estructura-de-carpetas)
- [Entidades Principales](#entidades-principales)
- [Entity Framework Core](#entity-framework-core)
- [Componentes Principales](#componentes-principales)
- [Flujos de Negocio](#flujos-de-negocio)
- [Convenciones de Código](#convenciones-de-código)
- [Testing](#testing)
- [Debugging](#debugging)
- [Performance](#performance)

## 🏗️ Arquitectura del Proyecto

### Patrón Arquitectónico

El proyecto utiliza una arquitectura **en capas** simple:

```
┌─────────────────────────────────┐
│      User Interface Layer        │  ✨ Windows Forms (Form1-5)
│    (Presentación)                │
│  - FormInico (Dashboard)         │
│  - FormLibro (Gestión Libros)    │
│  - Forms Adicionales             │
└─────────────────────────────────┘
			  ↓
┌─────────────────────────────────┐
│    Data Access Layer             │  🗄️ Entity Framework Core
│  - BibliotecaContext             │
│  - DbSet<T>                      │
└─────────────────────────────────┘
			  ↓
┌─────────────────────────────────┐
│    Database Layer                │  📊 SQLite
│  - Biblioteca.db                 │
└─────────────────────────────────┘
```

### Flujo de Datos

```
Usuario Input
	↓
UI (Form) ← Valida entrada
	↓
DbContext ← Procesa lógica
	↓
SQLite ← Persiste datos
	↓
DbContext ← Devuelve datos
	↓
UI (Form) ← Muestra resultados
```

## 📂 Estructura de Carpetas

```
Sistema-de-libreria/
│
├── Sistema de Libreria/            # Proyecto principal
│   │
│   ├── Libros.cs                   # Entidad Libros
│   ├── Usuario.cs                  # Entidad Usuario
│   ├── Prestamos.cs                # Entidad Prestamos
│   │
│   ├── BibliotecaContext.cs        # DbContext (EF Core)
│   │
│   ├── Form1.cs                    # FormInico (Principal)
│   ├── Form1.Designer.cs           # Designer (auto-generado)
│   ├── Form1.resx                  # Recursos (auto-generado)
│   │
│   ├── Form2.cs                    # FormLibro
│   ├── Form2.Designer.cs
│   ├── Form2.resx
│   │
│   ├── Form3.cs                    # Gestión Préstamos
│   ├── Form4.cs                    # Gestión Usuarios
│   ├── Form5.cs                    # Componentes adicionales
│   │
│   ├── Program.cs                  # Punto de entrada
│   ├── Sistema de Libreria.csproj  # Configuración proyecto
│   │
│   ├── bin/                        # Binarios compilados
│   ├── obj/                        # Objetos compilados
│   │
│   ├── Biblioteca.db               # Base de datos (generada)
│   ├── Properties/
│   │   ├── Resources.resx
│   │   └── Resources.Designer.cs
│   └── ...
│
├── .gitignore
├── .github/
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── INSTALLATION.md
├── DEVELOPMENT.md
├── CHANGELOG.md
├── FAQ.md
├── SECURITY.md
└── Sistema de Libreria.sln         # Archivo solución
```

## 📚 Entidades Principales

### Libros.cs

```csharp
public class Libros
{
	// Primary Key
	public int LibroId { get; set; }

	// Propiedades
	public string Titulo { get; set; }
	public string Autor { get; set; }
	public string Genero { get; set; }
	public int AñosPublicacion { get; set; }
	public int Stock { get; set; }      // Disponibles
	public int Cantidad { get; set; }   // Total

	// Relación de Navegación
	public ICollection<Prestamos> Prestamos { get; set; }
}
```

### Usuario.cs

```csharp
public class Usuario
{
	// Primary Key
	public int UsuarioId { get; set; }

	// Propiedades
	public string Nombre { get; set; }
	public string CorreoElectronico { get; set; }
	public string Direccion { get; set; }
	public string Telefono { get; set; }

	// Relación de Navegación
	public ICollection<Prestamos> Prestamos { get; set; }
}
```

### Prestamos.cs

```csharp
public class Prestamos
{
	// Primary Key
	public int PrestamoId { get; set; }

	// Foreign Keys
	public int LibroId { get; set; }
	public int UsuarioId { get; set; }

	// Propiedades
	public DateTime FechaPrestamo { get; set; }
	public DateTime FechaDevolucion { get; set; }
	public bool Devuelto { get; set; }
	public bool Procesado { get; set; }

	// Relaciones de Navegación
	public Libros Libros { get; set; }
	public Usuario Usuario { get; set; }
}
```

## 🗄️ Entity Framework Core

### BibliotecaContext.cs

```csharp
public class BibliotecaContext : DbContext
{
	// DbSets (Tablas)
	public DbSet<Libros> Libros { get; set; }
	public DbSet<Usuario> Usuarios { get; set; }
	public DbSet<Prestamos> Prestamos { get; set; }

	// Configuración de conexión
	protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
		=> optionsBuilder.UseSqlite("Data source=Biblioteca.db");

	// Configuración de modelo y datos iniciales
	protected override void OnModelCreating(ModelBuilder modelBuilder)
	{
		// Configurar relaciones
		modelBuilder.Entity<Prestamos>()
			.HasOne(p => p.Libros)
			.WithMany(l => l.Prestamos)
			.HasForeignKey(p => p.LibroId);

		// Datos iniciales...
	}
}
```

### Operaciones CRUD Comunes

#### Crear (Create)
```csharp
var libro = new Libros 
{ 
	Titulo = "...", 
	Autor = "...", 
	// ... más propiedades
};

BibliotecaContext.Libros.Add(libro);
BibliotecaContext.SaveChanges();
```

#### Leer (Read)
```csharp
// Obtener todos
var libros = BibliotecaContext.Libros.ToList();

// Obtener uno
var libro = BibliotecaContext.Libros
	.FirstOrDefault(l => l.LibroId == id);

// Filtrar
var disponibles = BibliotecaContext.Libros
	.Where(l => l.Stock > 0)
	.ToList();
```

#### Actualizar (Update)
```csharp
var libro = BibliotecaContext.Libros.Find(id);
libro.Stock++;
BibliotecaContext.SaveChanges();
```

#### Eliminar (Delete)
```csharp
var libro = BibliotecaContext.Libros.Find(id);
BibliotecaContext.Libros.Remove(libro);
BibliotecaContext.SaveChanges();
```

## 🎨 Componentes Principales

### FormInico (Form1)

**Responsabilidades:**
- Mostrar lista de libros
- Mostrar alertas de stock bajo
- Mostrar préstamos vencidos
- Navegar a otros formularios

**Métodos Principales:**
```csharp
private void Form1_Load()          // Carga inicial
private void BuscarLibro()          // Búsqueda
private void Reporte()              // Genera alertas
private void button3_Click()       // Abrir gestión libros
private void button1_Click()       // Abrir gestión préstamos
```

### FormLibro (Form2)

**Responsabilidades:**
- CRUD de libros
- Validación de entrada
- Actualización de DataGrid

**Métodos Principales:**
```csharp
private void CrearLibro()
private void ActualizarLibro()
private void EliminarLibro()
private void CargarDatos()
```

### Formas Adicionales (3, 4, 5)

- **Form3:** Gestión de préstamos
- **Form4:** Gestión de usuarios
- **Form5:** Componentes auxiliares

## 📊 Flujos de Negocio

### Flujo de Préstamo

```
1. Usuario selecciona libro y usuario
2. Sistema verifica stock > 0
3. Sistema crea registro de Préstamo
4. Sistema decrementa stock
5. Sistema guarda cambios en BD
6. Sistema muestra confirmación
```

### Flujo de Devolución

```
1. Sistema obtiene préstamo
2. Usuario marca como devuelto
3. Sistema verifica estado
4. Sistema incrementa stock
5. Sistema marca como procesado
6. Sistema guarda cambios en BD
```

### Flujo de Alertas

```
1. Al cargar FormInico
2. Sistema consulta libros con stock <= 10
3. Sistema consulta préstamos vencidos no procesados
4. Sistema llena ListViews con alertas
5. Usuario ve alertas en tiempo real
```

## 💻 Convenciones de Código

### Nomenclatura

```csharp
// Clases y métodos públicos - PascalCase
public class BibliotecaContext { }
public void ObtenerLibros() { }

// Variables locales - camelCase
string nombreLibro;
int cantidadDisponible;

// Constantes - UPPER_SNAKE_CASE
private const int STOCK_MINIMO = 10;
private const string DB_NOMBRE = "Biblioteca.db";

// Propiedades - PascalCase
public int LibroId { get; set; }

// Privadas - _camelCase
private List<Libros> _librosCache;
```

### Formato de Código

```csharp
// ✅ Correcto
public void ActualizarStock(int cantidad)
{
	if (cantidad > 0)
	{
		Stock += cantidad;
		BibliotecaContext.SaveChanges();
	}
}

// ❌ Incorrecto
public void ActualizarStock(int cantidad) {
	if(cantidad>0) Stock+=cantidad; BibliotecaContext.SaveChanges();
}
```

### Documentación XML

```csharp
/// <summary>
/// Obtiene los libros disponibles en la biblioteca.
/// </summary>
/// <returns>Lista de libros con stock > 0</returns>
public List<Libros> ObtenerLibrosDisponibles()
{
	return BibliotecaContext.Libros
		.Where(l => l.Stock > 0)
		.ToList();
}
```

## 🧪 Testing

### Cómo Probar Localmente

1. **Función individual:**
   - Ejecuta desde UI
   - Verifica resultado esperado

2. **Integración:**
   - Tema completo (búsqueda → resultado)
   - Verifica persistencia en BD

3. **Base de datos:**
   - Verifica `Biblioteca.db` después de operaciones
   - Usa herramientas SQLite (DB Browser)

### Casos de Prueba

```
Gestión de Libros:
[ ] Crear libro válido
[ ] No crear con campos vacíos
[ ] Actualizar libro existente
[ ] Eliminar libro
[ ] Buscar libro por título

Gestión de Préstamos:
[ ] Crear préstamo válido
[ ] Marcar como devuelto
[ ] Verificar stock se decrementa
[ ] Verificar stock se incrementa al devolver
[ ] Alertas de vencidos funcionan

Reportes:
[ ] Stock bajo se muestra
[ ] Préstamos vencidos se muestran
[ ] Actualizaciones en tiempo real
```

## 🐛 Debugging

### Modo Debug en Visual Studio

1. Presiona **F5** en lugar de Ctrl+F5
2. Establece breakpoints (clic en línea de código)
3. Usa **Debug** → **Windows** → **Locals** para ver variables
4. Usa **F10** para avanzar línea a línea

### Debug de Base de Datos

1. Descarga [DB Browser for SQLite](https://sqlitebrowser.org/)
2. Abre `Biblioteca.db`
3. Verifica datos después de operaciones
4. Revisa esquema y relaciones

### Logs Útiles

```csharp
// Agregar logging simple
Debug.WriteLine($"Libro encontrado: {libro.Titulo}");

// En modo Release
System.Diagnostics.Debug.WriteLine("Mensaje de debug");
```

## ⚡ Performance

### Optimizaciones LINQ Comunes

```csharp
// ❌ Lento - Trae todos y filtra en memoria
var libros = BibliotecaContext.Libros
	.ToList()
	.Where(l => l.Stock > 0)
	.ToList();

// ✅ Rápido - Filtra en BD
var libros = BibliotecaContext.Libros
	.Where(l => l.Stock > 0)
	.ToList();

// ✅ Óptimo - Solo trae lo necesario
var libros = BibliotecaContext.Libros
	.Where(l => l.Stock > 0)
	.Select(l => new { l.LibroId, l.Titulo })
	.ToList();
```

### Índices

SQLite optimiza automáticamente las claves primarias y foráneas.

### Caching

Para grandes datasets, considera caché in-memory:

```csharp
private static List<Libros> _cache;

public List<Libros> ObtenerLibrosCacheado()
{
	if (_cache == null)
	{
		_cache = BibliotecaContext.Libros.ToList();
	}
	return _cache;
}
```

## 🚀 Compilación y Publicación

### Compilar en Release

```powershell
dotnet build -c Release
```

### Publicar

```powershell
dotnet publish -c Release
```

### Ejecutable Autónomo

```powershell
dotnet publish -c Release /p:SelfContained=true
```

## 📚 Recursos Útiles

- [C# Documentation](https://docs.microsoft.com/es-es/dotnet/csharp/)
- [Entity Framework Core](https://docs.microsoft.com/es-es/ef/core/)
- [Windows Forms](https://docs.microsoft.com/es-es/dotnet/desktop/winforms/)
- [LINQ](https://docs.microsoft.com/es-es/dotnet/csharp/programming-guide/concepts/linq/)

## 🔗 Enlaces Internos

- [README.md](README.md) - Descripción general
- [CONTRIBUTING.md](CONTRIBUTING.md) - Guía de contribución
- [INSTALLATION.md](INSTALLATION.md) - Guía de instalación
- [FAQ.md](FAQ.md) - Preguntas frecuentes

---

**Última actualización:** Diciembre 2026

¿Preguntas? Abre una [Issue en GitHub](https://github.com/Caotico-dev/Sistema-de-libreria/issues)