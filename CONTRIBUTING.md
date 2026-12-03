# Guía de Contribución 🤝

¡Gracias por tu interés en contribuir a Sistema de Librería! Este documento proporciona pautas e instrucciones para contribuir al proyecto.

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [¿Cómo Contribuir?](#cómo-contribuir)
- [Proceso Pull Request](#proceso-pull-request)
- [Estándares de Código](#estándares-de-código)
- [Reportar Errores](#reportar-errores)
- [Sugerir Mejoras](#sugerir-mejoras)

## 🤝 Código de Conducta

Este proyecto y todos los participantes están sujetos a nuestro [Código de Conducta](CODE_OF_CONDUCT.md). 

Al participar, se espera que:
- Seas respetuoso con otros colaboradores
- Manejes las críticas constructivamente
- Mantengas un ambiente inclusivo
- Reportes problemas de forma profesional

## 🚀 ¿Cómo Contribuir?

### Tipos de Contribuciones

1. **🐛 Reportar Errores**
   - Errores en la funcionalidad
   - Excepciones no manejadas
   - Problemas de rendimiento

2. **✨ Solicitar Características**
   - Nuevas funcionalidades
   - Mejoras de interfaz
   - Optimizaciones

3. **📚 Mejorar Documentación**
   - Clarificar instrucciones
   - Agregar ejemplos
   - Correcciones gramaticales

4. **💻 Enviar Código**
   - Solución de errores
   - Nuevas características
   - Refactorización

## 🐛 Reportar Errores

### Antes de Reportar

- ✅ Verifica que el error no haya sido reportado
- ✅ Intenta reproducir el problema
- ✅ Recopila información del sistema

### Crear Reporte de Error

Abre una [Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues) con:

```
## Descripción del Error
Descripción clara y concisa del problema.

## Pasos para Reproducir
1. Paso 1
2. Paso 2
3. Paso 3
...

## Comportamiento Esperado
Qué debería suceder.

## Comportamiento Actual
Qué sucede realmente.

## Capturas de Pantalla
Si es aplicable

## Entorno
- OS: Windows 10/11
- .NET Version: 8.0
- Visual Studio: Community 2026
- Rama: master

## Información Adicional
Logs, errores, etc.
```

## 💡 Sugerir Mejoras

Abre una [Issue](https://github.com/Caotico-dev/Sistema-de-libreria/issues) con:

```
## Mejora Sugerida
Descripción clara de la mejora.

## Motivación
Por qué sería útil.

## Ejemplos
Ejemplos de implementación.

## Contexto Adicional
Más información.
```

## 📝 Proceso Pull Request

### 1. Preparación

**Fork el repositorio**
```bash
git clone https://github.com/tu-usuario/Sistema-de-libreria.git
cd Sistema-de-libreria
git remote add upstream https://github.com/Caotico-dev/Sistema-de-libreria.git
```

**Crea una rama**
```bash
git fetch upstream
git checkout -b feature/nombre-descriptivo upstream/master
```

### 2. Nomenclatura de Ramas

```
feature/descripcion    - Nuevas características
fix/descripcion        - Corrección de errores
docs/descripcion       - Documentación
refactor/descripcion   - Refactorización
test/descripcion       - Tests
```

**Ejemplos:**
```
feature/search-by-author
fix/database-connection-error
docs/installation-guide
refactor/form-structure
test/add-unit-tests
```

### 3. Realizar Cambios

1. **Develop y test localmente**
   ```bash
   dotnet build
   dotnet run
   ```

2. **Commits significativos**
   ```bash
   git add .
   git commit -m "type: brief description"
   ```

3. **Formato de commits**
   ```
   feat: agregar búsqueda por autor
   fix: corregir error de stock
   docs: actualizar guía de instalación
   refactor: mejorar estructura del DbContext
   test: agregar tests para préstamos
   ```

### 4. Actualizar Rama

```bash
git fetch upstream
git rebase upstream/master
```

### 5. Push a tu Fork

```bash
git push origin feature/nombre-descriptivo
```

### 6. Abrir Pull Request

En GitHub:
1. Ve a tu fork
2. Haz clic en "New Pull Request"
3. Selecciona `Caotico-dev/Sistema-de-libreria` como destino
4. Completa la plantilla

### Template Pull Request

```markdown
## Descripción
Explicación breve de los cambios.

## Tipo de Cambio
- [ ] Bug fix
- [ ] Nueva característica
- [ ] Cambio importante
- [ ] Documentación
- [ ] Tests

## Cambios Realizados
- Cambio 1
- Cambio 2
- Cambio 3

## Pruebas Realizadas
- Test 1
- Test 2

## Checklist
- [ ] Código sigue estándares del proyecto
- [ ] Auto-revisión completada
- [ ] Comentarios añadidos si es necesario
- [ ] Documentación actualizada
- [ ] Sin nuevas advertencias
- [ ] Probado localmente

## Relacionado
Closes #(número del issue)
```

## 📐 Estándares de Código

### Convenciones de Nombrado

```csharp
// Clases - PascalCase
public class BibliotecaContext { }

// Métodos públicos - PascalCase
public void ObtenerLibros() { }

// Propiedades - PascalCase
public int LibroId { get; set; }

// Variables locales - camelCase
string nombreLibro;
int cantidadLibros;

// Constantes - UPPER_SNAKE_CASE
private const int STOCK_MINIMO = 10;

// Privadas - _camelCase
private List<Libros> _librosCache;
```

### Formato

```csharp
// ✅ CORRECTO
public class Libros
{
	public int LibroId { get; set; }
	public string Titulo { get; set; }

	public bool ActualizarStock(int cantidad)
	{
		if (cantidad > 0)
		{
			Stock += cantidad;
			return true;
		}
		return false;
	}
}

// ❌ INCORRECTO
public class Libros {
public int LibroId {get;set;}
public void ActualizarStock(int cantidad) {
if(cantidad>0) Stock+=cantidad;
}}
```

### Documentación XML

```csharp
/// <summary>
/// Obtiene todos los libros disponibles.
/// </summary>
/// <returns>Lista de libros con stock > 0</returns>
/// <exception cref="InvalidOperationException">
/// Se lanza cuando la BD no está disponible.
/// </exception>
public List<Libros> ObtenerLibrosDisponibles()
{
	return BibliotecaContext.Libros
		.Where(l => l.Stock > 0)
		.ToList();
}
```

### Estructura de Clases

```csharp
namespace Sistema_de_Libreria
{
	/// <summary>
	/// Entidad que representa un libro.
	/// </summary>
	public class Libros
	{
		// 1. Propiedades
		public int LibroId { get; set; }
		public string Titulo { get; set; }

		// 2. Propiedades de Navegación
		public ICollection<Prestamos> Prestamos { get; set; }

		// 3. Constructores
		public Libros() { }

		// 4. Métodos Públicos
		public void ActualizarStock(int cantidad) { }

		// 5. Métodos Privados
		private bool ValidarStock() { }
	}
}
```

### Mejores Prácticas

- ✅ Usa `using` para recursos
- ✅ Valida entrada de usuario
- ✅ Usa LINQ cuando sea posible
- ✅ Evita números mágicos (usa constantes)
- ✅ Manejo de excepciones apropiado
- ✅ Usa `async/await` para I/O
- ✅ Sigue principio DRY
- ✅ Métodos pequeños y enfocados
- ✅ Comentarios solo cuando sea necesario

## 🔄 Revisión de Pull Request

1. Un mantenedor revisará tu PR
2. Puede solicitar cambios
3. Realiza las mejoras
4. El PR se fusionará cuando sea aprobado

## 🎯 Prioridades de Revisión

1. **Crítico:** Bugs graves
2. **Alto:** Bugs importantes, docs
3. **Medio:** Nuevas features, mejoras
4. **Bajo:** Optimizaciones, estilo

## ✨ Reconocimiento

Los contribuidores serán reconocidos en:
- 📝 README.md (Sección Contributors)
- 📋 Release notes
- 👥 GitHub contributors page

## ❓ Preguntas

Abre una [Discussion](https://github.com/Caotico-dev/Sistema-de-libreria/discussions) o contacta:
- 📧 Email: danieljosez2003@gmail.com
- 💬 GitHub Issues

## 📚 Recursos Útiles

- [Guía de Instalación](INSTALLATION.md)
- [Guía de Desarrollo](DEVELOPMENT.md)
- [FAQ](FAQ.md)
- [Changelog](CHANGELOG.md)

---

**Gracias por contribuir 🙌**

Tu ayuda hace de Sistema de Librería un mejor proyecto para todos.