# Política de Seguridad 🔒

Política de seguridad y reporte de vulnerabilidades para Sistema de Librería.

## 📋 Tabla de Contenidos

- [Reportar Vulnerabilidades](#reportar-vulnerabilidades)
- [Medidas de Seguridad](#medidas-de-seguridad)
- [Buenas Prácticas](#buenas-prácticas)
- [Actualización de Dependencias](#actualización-de-dependencias)

## 🚨 Reportar Vulnerabilidades

### Protocolo Responsable de Divulgación

Si descubres una vulnerabilidad de seguridad:

1. **NO** abras una Issue pública
2. **NO** publiques la vulnerabilidad en redes sociales
3. **SÍ** contacta directamente al autor

### Cómo Reportar

**Email:** danieljosez2003@gmail.com

**Asunto:** `[SECURITY] Vulnerabilidad en Sistema de Librería`

**Contenido:**
```
Tipo de vulnerabilidad: [ej. SQL Injection, XSS, etc.]
Ubicación: [archivo, línea]
Descripción: [descripción clara]
Impacto: [qué puede pasar]
Pasos para reproducir: [instrucciones]
Solución sugerida: [si la tienes]
```

### Tiempo de Respuesta

- **Confirmación inicial:** 48 horas
- **Actualización:** Cada semana
- **Resolución:** Tan pronto como sea posible

### Responsabilidad Compartida

- Los reportes se mantienen en confidencialidad
- Te acreditaremos cuando publiquemos el fix
- No hay recompensas, es voluntario

## 🛡️ Medidas de Seguridad Actuales

### Protección Contra Inyección SQL

✅ **Implementado:**
```csharp
// SEGURO - Entity Framework previene inyección SQL
var libro = BibliotecaContext.Libros
	.FirstOrDefault(l => l.Titulo == userInput);

// Entity Framework parametriza automáticamente
```

**NO hacer (vulnerable):**
```csharp
// ❌ INSEGURO - Concatenación de strings
string query = "SELECT * FROM Libros WHERE Titulo = '" + userInput + "'";
```

### Validación de Entrada

✅ **Implementado parcialmente:**
```csharp
if (!string.IsNullOrWhiteSpace(userInput))
{
	// Procesar
}
```

**Mejorar:**
```csharp
public bool ValidarTitulo(string titulo)
{
	if (string.IsNullOrWhiteSpace(titulo))
		return false;

	if (titulo.Length > 255)
		return false;

	// Validar caracteres permitidos
	if (!Regex.IsMatch(titulo, @"^[a-zA-Z0-9\s\-.,¿?¡!áéíóúñ]+$"))
		return false;

	return true;
}
```

### Manejo de Excepciones

✅ **Implementado:**
```csharp
try
{
	// Código
}
catch (Exception ex)
{
	MessageBox.Show("Error al procesar datos.");
	Debug.WriteLine(ex);  // No mostrar en UI
}
```

### Gestión de Recursos

✅ **Implementado:**
```csharp
// Usar using para liberar recursos automáticamente
using (var context = new BibliotecaContext())
{
	// Operaciones
} // Se libera automáticamente
```

## 🔐 Buenas Prácticas

### ✅ DO's (Hacer)

- ✅ Validar siempre entrada de usuario
- ✅ Usar Entity Framework (previene inyección SQL)
- ✅ Usar `using` para recursos
- ✅ Capturar excepciones específicas
- ✅ Loguear errores sin detallar internos
- ✅ Usar strings seguros
- ✅ Verificar permisos de archivos
- ✅ Mantener dependencias actualizadas
- ✅ Revisar código regularmente
- ✅ Documentar cambios de seguridad

### ❌ DON'Ts (No Hacer)

- ❌ Concatenar strings en queries
- ❌ Ejecutar SQL dinámico
- ❌ Confiar en validación del cliente
- ❌ Dejar credenciales en código
- ❌ Usar try-catch genérico siempre
- ❌ Mostrar errores internos al usuario
- ❌ Ignorar advertencias de compiler
- ❌ Usar componentes desactualizados
- ❌ Almacenar datos sensibles sin encriptar
- ❌ Hacer públicos datos privados

## 📦 Actualización de Dependencias

### Versiones Actuales (v1.0.0)

```
Microsoft.EntityFrameworkCore.Sqlite: 9.0.0-rc.2.24474.1
```

### Comprobar Actualizaciones

```powershell
# Listar paquetes
dotnet list package

# Listar paquetes con versiones más nuevas
dotnet list package --outdated

# Actualizar un paquete
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version latest
```

### Política de Actualización

1. **Verificar cambios:** Lee release notes
2. **Probar localmente:** Compila y ejecuta tests
3. **Documentar:** Actualiza CHANGELOG.md
4. **Publicar:** Crea nuevo release

## 🔍 Auditoría de Seguridad

### Checklist de Revisión

- [ ] No hay SQL inyectado
- [ ] Validación de entrada implementada
- [ ] Manejo de excepciones correcto
- [ ] Recursos se liberan correctamente
- [ ] No hay datos sensibles en logs
- [ ] Dependencias actualizadas
- [ ] Permisos de archivos correctos
- [ ] No hay hardcoding de valores
- [ ] Código comentado sobre seguridad

### Herramientas Recomendadas

- **Visual Studio:** Code Analysis
- **Roslyn Analyzers:** Para análisis estático
- **OWASP:** Guías de seguridad
- **Snyk:** Escaneo de vulnerabilidades

## 🌐 Seguridad en Producción

### Base de Datos

```csharp
// NO hacer esto en producción
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
	=> optionsBuilder.UseSqlite("Data source=Biblioteca.db");

// Mejor: Usar configuración
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
	=> optionsBuilder.UseSqlite(GetConnectionString());
```

### Configuración

- No almacenar credenciales en código
- Usar variables de entorno
- Usar secretos del proyecto
- Usar archivos de configuración seguros

### Logs

```csharp
// ❌ Inseguro - Loguea contraseña
Debug.WriteLine($"Usuario: {user} Password: {pass}");

// ✅ Seguro - No loguea información sensible
Debug.WriteLine($"Intento de login fallido para usuario: {user}");
```

## 🔐 Autenticación Futura

Para versiones futuras:

```csharp
// Clase Usuario mejorada con seguridad
public class Usuario
{
	public int UsuarioId { get; set; }
	public string Nombre { get; set; }
	public string Username { get; set; }           // Único
	public string PasswordHash { get; set; }       // Hash, no plaintext
	public DateTime FechaCreacion { get; set; }
	public int RoleId { get; set; }                // Roles
	public bool Activo { get; set; }
}

// Usar bcrypt para hashar contraseñas
using BCrypt.Net;
string passwordHash = BCrypt.HashPassword(password);
bool isCorrect = BCrypt.Verify(password, passwordHash);
```

## 📋 Cumplimiento

### Estándares Aplicables

- OWASP Top 10
- CWE/SANS Top 25
- Seguridad de Software .NET

### Auditoría Interna

Se recomienza revisar la seguridad:
- Cada 3 meses
- Cuando se agrega funcionalidad sensible
- Después de reportes de vulnerabilidad

## 📞 Contacto

**Reportar vulnerabilidades:**
📧 danieljosez2003@gmail.com

**Preguntas de seguridad:**
💬 Abre una [Discussion](https://github.com/Caotico-dev/Sistema-de-libreria/discussions)

---

**Última actualización:** Diciembre 2026

**Versión de Política:** 1.0

**Status:** Activo