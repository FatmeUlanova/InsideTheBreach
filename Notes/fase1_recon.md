# Fase 1 — Reconocimiento y Enumeración (FLAG1)

---

## Objetivo

El objetivo de esta fase es identificar la superficie de ataque de la aplicación web, descubrir endpoints ocultos y localizar posibles puntos de entrada al sistema, incluyendo endpoints legacy accesibles.

Esta fase corresponde al reconocimiento inicial, una etapa crítica en cualquier evaluación de seguridad.

---

## Información del laboratorio

**Máquina atacante:**  
Kali Linux  
IP: 192.168.78.129  

**Máquina objetivo:**  
Breach VM  
IP: 192.168.78.128  

**Servicio objetivo:**  
Aplicación web corporativa interna  

**URL objetivo:**  
http://192.168.78.128

---

## Paso 1 — Acceso inicial a la aplicación web

Se accedió a la aplicación web utilizando un navegador.

URL accedida:

http://192.168.78.128

La página cargó correctamente y mostró un portal interno corporativo denominado:

CTF Company — Internal Client Management Platform

### Análisis

Esto confirma que:

- El servidor web está activo
- El servicio HTTP está accesible desde la red
- Existe una aplicación web funcional expuesta

Esto representa el punto de entrada inicial para el reconocimiento.

### Evidencia

Screenshots:

- Screenshots/01_home.png

---

## Paso 2 — Análisis del código fuente HTML

Se inspeccionó el código fuente de la página utilizando la función:

CTRL + U (View Source)

Durante el análisis, se encontró el siguiente comentario HTML:

<!-- legacy endpoint still accessible -->

### Análisis de seguridad

Este comentario indica que existe un endpoint legacy accesible.

Los endpoints legacy son rutas antiguas que permanecen activas por compatibilidad, pero a menudo no están correctamente protegidas.

Esto representa una vulnerabilidad de tipo:

Information Disclosure

Ya que revela la existencia de recursos internos.

### Evidencia

Screenshots:

- Screenshots/02_sourcecode_legacy.png  
- Screenshots/03_sourcecode_endpoints.png  

---

## Paso 3 — Identificación de endpoints visibles

El código fuente también reveló endpoints importantes:

/app/login.php  
/app/upload.html  

### Análisis de seguridad

Estos endpoints indican la existencia de:

- Sistema de autenticación
- Sistema de subida de archivos

Ambos representan posibles vectores de ataque.

### Evidencia

Screenshots:

- Screenshots/04_login_page.png  
- Screenshots/05_upload_page.png  

---

## Paso 4 — Enumeración de directorios con Gobuster

Se utilizó la herramienta Gobuster para descubrir directorios ocultos.

### Comando utilizado

gobuster dir -u http://192.168.78.128 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 50

### Resultados encontrados

Gobuster identificó los siguientes endpoints:

/app  
/includes  
/assets  
/index.php  
/robots.txt  

### Análisis de seguridad

Estos directorios confirman la estructura interna de la aplicación y amplían la superficie de ataque.

El archivo robots.txt es particularmente interesante, ya que puede contener rutas sensibles.

### Evidencia

Screenshots:

- Screenshots/06_gobuster_results.png

---

## Paso 5 — Análisis del archivo robots.txt

Se accedió al archivo:

http://192.168.78.128/robots.txt

Contenido encontrado:

User-agent: *  
Disallow: /internal_old/  

### Análisis de seguridad

El archivo robots.txt revela la existencia del endpoint:

/internal_old/

Este es un endpoint legacy que los desarrolladores intentaron ocultar de los motores de búsqueda.

Sin embargo, robots.txt no proporciona protección de seguridad.

Cualquier usuario puede acceder directamente.

Esto constituye una vulnerabilidad de tipo:

Information Disclosure

### Evidencia

Screenshots:

- Screenshots/07_robots_txt.png

---

## Paso 6 — Acceso al endpoint legacy

Se accedió manualmente al endpoint descubierto:

http://192.168.78.128/internal_old/

El sistema mostró una página denominada:

Deprecated Internal Endpoint

Esta página contenía una flag almacenada utilizando un método de cifrado legacy.

### Evidencia

Screenshots:

- Screenshots/08_internal_old_endpoint.png

---

## Paso 7 — Obtención de FLAG1

La siguiente flag fue encontrada:

FLAG1{Erbpa_Pbzcryrgr}

El sistema indicaba que la flag estaba cifrada usando un método legacy.

---

## Paso 8 — Decodificación de la flag (ROT13)

El texto fue identificado como cifrado utilizando ROT13, un método clásico de cifrado débil.

Se utilizó el siguiente comando en Kali Linux:

echo "Erbpa_Pbzcryrgr" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

Resultado obtenido:

Recon_Complete

FLAG1 final:

FLAG1{Recon_Complete}

### Evidencia

Screenshots:

- Screenshots/09_flag1_rot13_decode.png

---

## Vulnerabilidades identificadas

Se identificaron las siguientes vulnerabilidades:

1. Information Disclosure  
   Exposición de endpoint legacy accesible públicamente

2. Improper Access Control  
   Endpoint interno accesible sin autenticación

3. Weak Cryptography  
   Uso de cifrado ROT13, fácilmente reversible

---

## Impacto de seguridad

Un atacante puede:

- Descubrir endpoints internos
- Acceder a información sensible
- Obtener conocimiento de la estructura interna del sistema
- Utilizar esta información para ataques posteriores

Esto proporciona el acceso inicial al sistema.

---

## Conclusión

La fase de reconocimiento fue completada exitosamente.

Se identificó y accedió a un endpoint legacy vulnerable:

/internal_old/

Se obtuvo y decodificó correctamente la flag:

FLAG1{Recon_Complete}

Esto confirma la exposición de recursos internos y establece la base para la siguiente fase de explotación.

---

## Estado de la fase

Fase 1 completada exitosamente.
