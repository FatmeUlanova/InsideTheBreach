# Fase 2 — Explotación de vulnerabilidad web (SQL Injection)

---

## Objetivo

Explotar una vulnerabilidad SQL Injection en el sistema de autenticación para acceder a información interna almacenada en la base de datos y obtener credenciales de usuario.

---

## Paso 1 — Acceso al sistema de login

Se accedió al endpoint de autenticación:

http://192.168.78.128/app/login.php

La página mostraba un formulario de autenticación con campos:

- Username
- Password

Esto indica que el sistema utiliza una base de datos para validar usuarios.

### Evidencia

Screenshots:

- Screenshots/10_login_form.png

---

## Paso 2 — Prueba de SQL Injection

Se introdujo el siguiente payload en el campo username:

admin' OR '1'='1

Password:

test

Este payload intenta manipular la consulta SQL.

---

## Explicación técnica

La aplicación probablemente ejecuta una consulta similar a:

SELECT * FROM users
WHERE username='$username'
AND password='$password'

El payload modifica la consulta a:

SELECT * FROM users
WHERE username='admin' OR '1'='1'
AND password='test'

La condición '1'='1' siempre es verdadera.

Esto permite bypass de autenticación.

---

## Paso 3 — Resultado de la explotación

El sistema respondió con:

Login successful
Internal session established

Y devolvió los siguientes datos:

id: 1
username: admin
password: admin123

Esto confirma que la consulta SQL fue manipulada exitosamente.

Se logró exfiltración directa de credenciales desde la base de datos.

### Evidencia

Screenshots:

- Screenshots/11_sqli_data_exfiltration.png

---

## Vulnerabilidad identificada

Nombre:

SQL Injection

Tipo:

Authentication Bypass  
Data Exfiltration

Categoría OWASP Top 10:

Injection

---

## Impacto de seguridad

Un atacante puede:

- bypass authentication
- acceder a cuentas administrativas
- extraer credenciales
- acceder a la base de datos
- comprometer completamente el sistema

Esta vulnerabilidad permite acceso no autorizado a información sensible.

---

## Credenciales obtenidas

username: admin  
password: admin123  

Estas credenciales pueden ser utilizadas para acceso adicional al sistema.

---

## Conclusión

La vulnerabilidad SQL Injection fue explotada exitosamente.

Se logró:

- bypass de autenticación
- acceso al sistema interno
- extracción de credenciales de administrador

Esto proporciona acceso inicial al sistema y permite continuar con la siguiente fase de explotación.

---

## Estado de la fase

SQL Injection confirmada.

Credenciales obtenidas exitosamente.


