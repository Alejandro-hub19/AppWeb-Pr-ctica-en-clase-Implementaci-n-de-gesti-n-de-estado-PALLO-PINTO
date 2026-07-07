# Gestión de Estado: Sesiones y Carrito de Compras

**UTEQ – Ingeniería de Software – Aplicaciones Web 2025-2026**
Práctica en clase (GA – Formativa) | Autor: Pallo Pinto

Implementación comparativa de un carrito de compras con sesiones del servidor en tres plataformas:

| Carpeta | Plataforma | URL local |
|---|---|---|
| `1-php-carrito/` | PHP 8 con `$_SESSION` | http://localhost/carrito/index.php |
| `2-CarritoASP/` | ASP.NET Core 8 con `ISession` | https://localhost:5001 |
| `3-carrito-spring/` | Java 21 / Spring Boot 3 con `HttpSession` | http://localhost:8080/carrito |

Las tres implementan el mismo flujo: **agregar** un producto (nombre + precio validado en el servidor), **eliminar** por índice y **limpiar** el carrito, usando el patrón Post/Redirect/Get y cookies de sesión con los flags de seguridad `HttpOnly`, `Secure` y `SameSite=Strict`.

## Cómo ejecutar cada plataforma

### 1. PHP 8 (XAMPP o Docker)
Copiar la carpeta `1-php-carrito` a `htdocs/carrito` (XAMPP) y abrir `http://localhost/carrito/index.php`.
Con Docker: `docker run -d -p 8080:80 -v ./1-php-carrito:/var/www/html php:8.2-apache`

> Nota: `session.cookie_secure = 1` está activo como pide la práctica. Chrome y Firefox permiten cookies Secure en `localhost`, así que el carrito persiste igual en desarrollo.

### 2. ASP.NET Core 8
```bash
cd 2-CarritoASP
dotnet run
# Abrir https://localhost:5001 (ruta por defecto: /Carrito/Index)
```

### 3. Spring Boot 3
```bash
cd 3-carrito-spring
mvn spring-boot:run     # o ./mvnw spring-boot:run si se genera el wrapper
# Abrir http://localhost:8080/carrito
```

## Tabla comparativa

| Criterio | PHP 8 | ASP.NET Core 8 | Spring Boot 3 |
|---|---|---|---|
| Iniciar sesión | `session_start()` en cada script | `AddSession()` + `UseSession()` | Automático; `HttpSession` inyectada |
| Guardar objeto | `$_SESSION[k] = array(...)` nativo | Serializar a JSON + `Session.SetString()` | `session.setAttribute(k, objeto)` directo |
| Leer objeto | `$_SESSION[k] ?? []` | `Session.GetString()` + deserializar | `session.getAttribute(k)` con cast |
| Destruir sesión | `session_destroy()` | `Session.Clear()` | `session.invalidate()` |
| Cookie por defecto | `PHPSESSID` | `.AspNetCore.Session` | `JSESSIONID` (aquí: `CARRITO_SESSION`) |
| Timeout defecto | 24 min | 20 min | 30 min |
| Serialización | Automática (`serialize()`) | Manual (JSON) | Automática si implementa `Serializable` |
| Almacenamiento | Archivos en `/tmp` o Redis | Memoria, Redis, SQL Server | Memoria JVM, Redis, JDBC |
| Escalabilidad | Sticky sessions o Redis | Redis nativo (`AddStackExchangeRedisCache`) | Spring Session + Redis |

## ¿Por qué el PFC usa JWT en lugar de sesiones de servidor?

Para una aplicación web tradicional multi-página (como esta práctica), las sesiones de servidor son la herramienta correcta. El PFC, en cambio, es una **SPA Angular que consume una API REST de Spring Boot**: ahí conviene JWT en cookie HttpOnly porque mantiene la API **stateless** (cualquier instancia valida el token sin almacenar nada), escala horizontalmente sin configuración adicional, es compatible con CORS, y la cookie HttpOnly protege el token contra XSS. La revocación se resuelve con una blacklist en Redis usando el JTI, y el accessToken de corta vida (1 h) se renueva con un refreshToken en cookie separada.

## Respuestas a las preguntas de reflexión

1. **Dos instancias PHP tras un balanceador:** las sesiones en archivos locales fallan porque cada servidor tiene su propio `/tmp`. Se resuelve con almacenamiento compartido: en PHP configurando `session.save_handler = redis` (o sticky sessions en el balanceador); en Spring Boot con **Spring Session + Redis**, que centraliza las sesiones para todas las instancias.
2. **`session_unset()` vs `session_destroy()`:** `session_unset()` borra las variables de `$_SESSION` pero la sesión (y su ID/cookie) sigue viva — útil para "vaciar carrito". `session_destroy()` elimina la sesión completa del servidor — apropiado para cerrar sesión (logout), idealmente borrando también la cookie.
3. **¿Por qué JSON en ASP.NET Core?** `ISession` solo almacena `byte[]`/`string` (está pensado para almacenamiento distribuido como Redis o SQL, donde el objeto debe viajar serializado). Por eso se serializa manualmente con `JsonSerializer`. En Java el servlet container guarda la referencia al objeto en memoria de la JVM, por eso admite objetos directos (que deben ser `Serializable` si se externaliza el almacenamiento).
4. **XSS con HttpOnly activo:** el atacante **no puede leer** `PHPSESSID` desde JavaScript (eso es exactamente lo que impide HttpOnly). Pero sí puede hacer daño: su script se ejecuta *dentro* de la sesión de la víctima, así que puede enviar peticiones al servidor en su nombre (agregar/eliminar productos, cambiar datos), desfigurar la página o robar otra información del DOM.
5. **accessToken de 1 h y cierre del navegador:** el JWT es stateless, así que sigue siendo válido hasta expirar aunque el usuario cierre el navegador — el servidor no "sabe" que se fue. La mitigación: el accessToken es de corta vida (limita la ventana de riesgo) y el refreshToken viaja en cookie HttpOnly (JavaScript no puede robarlo); además, con la blacklist por JTI se puede revocar un token comprometido antes de que expire.

## Checklist de verificación (con el docente)

- [ ] PHP: el carrito persiste al navegar entre páginas del mismo servidor
- [ ] PHP: `PHPSESSID` tiene el flag HttpOnly en DevTools (F12 > Application > Cookies)
- [ ] PHP: "Vaciar carrito" deja el carrito vacío pero la sesión persiste
- [ ] ASP.NET: compila y arranca con `dotnet run` sin errores
- [ ] ASP.NET: `.AspNetCore.Session` tiene HttpOnly, Secure y SameSite=Strict
- [ ] ASP.NET: los `Producto` se serializan/deserializan correctamente
- [ ] Spring Boot: arranca con `mvn spring-boot:run` sin errores
- [ ] Spring Boot: el record `Producto` implementa `Serializable`
- [ ] Spring Boot: la cookie `CARRITO_SESSION` tiene HttpOnly
- [ ] Tabla comparativa completada
- [ ] Reflexión JWT vs sesiones explicada
