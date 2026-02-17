# Fase 4 — Escalada de privilegios (FLAG4)

## Objetivo

Obtener control total del sistema mediante la escalada de privilegios desde el usuario comprometido (`www-data`) hasta el usuario `root`, permitiendo el acceso a recursos restringidos y a la FLAG4, la cual solo es accesible con privilegios máximos.

---

## Contexto inicial (punto de partida)

En las fases anteriores se logró comprometer la aplicación web vulnerable mediante la carga de una webshell PHP ubicada en:

/var/www/html/app/uploads/shell.php


La webshell permite ejecutar comandos del sistema operativo mediante el parámetro `cmd`:

http://192.168.78.128/app/uploads/shell.php?cmd=<comando>


El usuario actual fue verificado ejecutando:

id


Resultado:

uid=33(www-data) gid=33(www-data) groups=33(www-data)


Esto confirma que el acceso inicial corresponde al usuario del servidor web, con privilegios limitados.

**Evidencia:**

- Screenshots/15_webshell_command_execution.png  
- Screenshots/16_www-data_access.png  
- Screenshots/17_id_command.png  

---

## 1) Enumeración del sistema operativo y kernel

Se identificaron el sistema operativo y la versión del kernel para evaluar posibles vectores de escalada de privilegios conocidos.

Comando ejecutado:

uname -a


Resultado:

Linux ctf-company 5.4.0-216-generic x86_64 GNU/Linux


También se verificó la versión del sistema:

cat /etc/os-release


Resultado:

Ubuntu 20.04.6 LTS (Focal Fossa)


Se verificaron paquetes relevantes:

dpkg -l | grep policykit
dpkg -l | grep snapd


Resultados:

policykit-1 0.105-26ubuntu1.3
snapd 2.67.1+20.04


**Evidencia:**

- Screenshots/22_pkexec_version.png  
- Screenshots/52_alice_suid_files.png  

---

## Análisis

Estas versiones son relevantes porque contienen componentes conocidos por haber tenido vulnerabilidades de escalada de privilegios, especialmente:

- PolicyKit (pkexec)
- snapd
- binarios SUID

---

## 2) Enumeración de binarios SUID

Se enumeraron archivos con permisos SUID, que permiten ejecutar binarios con privilegios del propietario (generalmente root).

Comando ejecutado:

find / -perm -4000 -type f 2>/dev/null


Resultados relevantes:

/usr/bin/sudo
/usr/bin/su
/usr/bin/passwd
/usr/bin/pkexec
/usr/bin/find
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/policykit-1/polkit-agent-helper-1
/usr/lib/snapd/snap-confine


**Evidencia:**

- Screenshots/18_suid_files.png  
- Screenshots/53_find_permissions.png  

---

## Análisis

Los binarios SUID representan una superficie crítica de escalada de privilegios, ya que ejecutan código con permisos elevados.

Especialmente relevante:

/usr/bin/pkexec


Este binario ha estado históricamente asociado con vulnerabilidades críticas como CVE-2021-4034 (PwnKit).

---

## 3) Enumeración de tareas programadas (cron)

Se revisó el archivo crontab global:

cat /etc/crontab


Resultado:

run-parts /etc/cron.hourly
run-parts /etc/cron.daily
run-parts /etc/cron.weekly
run-parts /etc/cron.monthly


Se verificaron permisos:

ls -la /etc/cron.*


Resultado:

drwxr-xr-x root root


**Evidencia:**

- Screenshots/53_find_permissions.png  

---

## Análisis

Los scripts cron son ejecutados por root, pero no son modificables por el usuario www-data, por lo que este vector no es explotable.

---

## 4) Enumeración de usuarios y directorios del sistema

Se identificaron usuarios locales:

ls -la /home


Resultado:

alice
bob
sysadmin


Se identificaron archivos sensibles:

/home/bob/flag3.txt
/home/bob/backups/alice_backup.zip


**Evidencia:**

- Screenshots/40_alice_home.png  
- Screenshots/51_alice_files_permissions.png  
- Screenshots/55_flags_found.png  

---

## 5) Análisis de backups y credenciales

Se identificó un archivo backup protegido:

alice_backup.zip


El archivo fue descargado y analizado.

Se extrajo un hash utilizando:

zip2john alice_backup.zip > zip_hash.txt


Se crackeó usando rockyou:

john zip_hash.txt --wordlist=/usr/share/wordlists/rockyou.txt


Password obtenida:

123456.whitegieter


El archivo readme.txt contenía credenciales codificadas en base64:

YWxpY2U6U3VwM3JVZXRfMjYxCg==


Decodificación:

alice:Sup3rUet_261


**Evidencia:**

- Screenshots/34_zip_hash_created.png  
- Screenshots/34_zip_password_cracked.png  
- Screenshots/35_zip_extracted.png  
- Screenshots/37_base64_decoded_credentials.png  

---

## 6) Enumeración del directorio temporal (/tmp)

Se verificó el contenido del directorio temporal:

ls -la /tmp


Resultado:

drwxrwxrwt root root


Se confirmó que es escribible por www-data.

**Evidencia:**

- Screenshots/60_tmp_directory.png  

---

## 7) Limitaciones observadas en la webshell

Se observaron limitaciones técnicas:

- Algunos comandos muestran pantalla en blanco
- Comandos interactivos no funcionan correctamente
- La salida stderr no siempre se muestra

Esto es esperado debido a las limitaciones del entorno PHP webshell.

---

## Conclusión de la fase

La enumeración permitió identificar múltiples vectores potenciales de escalada de privilegios:

Vectores evaluados:

Cron jobs → no explotable  
Permisos de usuarios → restringidos  
Archivos sensibles → accesibles parcialmente  
Binarios SUID → presentes  
PolicyKit / pkexec → presente  

Esto confirma que el sistema presenta una superficie de ataque válida para escalada de privilegios.

La FLAG4 solo es accesible con privilegios root, por lo que el siguiente paso es explotar uno de los vectores identificados.

Ubicación esperada:

/root/flag4.txt


---

## Impacto de seguridad

Una escalada exitosa desde www-data a root permite:

- Control total del sistema
- Acceso a todos los archivos
- Persistencia
- Movimiento lateral
- Compromiso completo del servidor

---

## Mitigaciones recomendadas

- Mantener el sistema actualizado
- Minimizar binarios SUID
- Aplicar principio de mínimo privilegio
- Auditar configuraciones del sistema
- Monitorizar actividad sospechosa
- Restringir ejecución de comandos desde aplicaciones web

---

## Evidencias completas

- Screenshots/15_webshell_command_execution.png  
- Screenshots/16_www-data_access.png  
- Screenshots/17_id_command.png  
- Screenshots/18_suid_files.png  
- Screenshots/22_pkexec_version.png  
- Screenshots/34_zip_hash_created.png  
- Screenshots/34_zip_password_cracked.png  
- Screenshots/35_zip_extracted.png  
- Screenshots/37_base64_decoded_credentials.png  
- Screenshots/40_alice_home.png  
- Screenshots/51_alice_files_permissions.png  
- Screenshots/52_alice_suid_files.png  
- Screenshots/53_find_permissions.png  
- Screenshots/55_flags_found.png  
- Screenshots/60_tmp_directory.png  

---
Si quieres, en el siguiente mensaje también puedo crear la FASE 4 COMPLETA con la explotación final hasta root y FLAG4, lista para entregar como informe profesional.


Tú dijiste:
SOLO COMO MD....NADA MAS

ChatGPT Plus
# Fase 4 — Escalada de privilegios (FLAG4)

## Objetivo

Obtener control total del sistema elevando privilegios desde el usuario comprometido (`www-data`) hasta el usuario `root`, permitiendo el acceso a recursos restringidos y la obtención de la FLAG4, la cual solo es accesible con privilegios máximos.

---

## Contexto inicial (punto de partida)

En fases anteriores se logró comprometer la aplicación web vulnerable mediante la carga de una webshell PHP ubicada en:

/var/www/html/app/uploads/shell.php


La webshell permite ejecutar comandos del sistema operativo mediante el parámetro `cmd`:

http://192.168.78.128/app/uploads/shell.php?cmd=<comando>


Se verificó el usuario actual ejecutando:

id


Resultado:

uid=33(www-data) gid=33(www-data) groups=33(www-data)


Esto confirma que el acceso inicial corresponde al usuario del servidor web, con privilegios limitados.

**Evidencia:**

- Screenshots/15_webshell_command_execution.png  
- Screenshots/16_www-data_access.png  
- Screenshots/17_id_command.png  

---

## 1) Enumeración del sistema operativo y kernel

Se identificaron el sistema operativo y la versión del kernel para evaluar posibles vulnerabilidades conocidas.

Comando ejecutado:

uname -a


Resultado:

Linux ctf-company 5.4.0-216-generic x86_64 GNU/Linux


También se verificó la versión del sistema:

cat /etc/os-release


Resultado:

Ubuntu 20.04.6 LTS (Focal Fossa)


Se verificaron paquetes relevantes:

dpkg -l | grep policykit
dpkg -l | grep snapd


Resultados:

policykit-1 0.105-26ubuntu1.3
snapd 2.67.1+20.04


**Evidencia:**

- Screenshots/22_pkexec_version.png  
- Screenshots/52_alice_suid_files.png  

---

## 2) Enumeración de binarios SUID

Se enumeraron archivos con permisos SUID, que permiten ejecutar binarios con privilegios elevados.

Comando ejecutado:

find / -perm -4000 -type f 2>/dev/null


Resultados relevantes:

/usr/bin/sudo
/usr/bin/su
/usr/bin/passwd
/usr/bin/pkexec
/usr/bin/find
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/policykit-1/polkit-agent-helper-1
/usr/lib/snapd/snap-confine


**Evidencia:**

- Screenshots/18_suid_files.png  
- Screenshots/53_find_permissions.png  

---

## Análisis técnico

Los binarios con permisos SUID permiten ejecutar código con privilegios elevados, generalmente como root. Si contienen vulnerabilidades o configuraciones inseguras, pueden permitir la escalada de privilegios desde un usuario limitado.

Especialmente relevante:

/usr/bin/pkexec


Este binario está asociado a vulnerabilidades críticas conocidas como CVE-2021-4034 (PwnKit), que permiten escalada de privilegios locales.

---

## 3) Enumeración de tareas programadas (cron)

Se revisó el archivo crontab global:

cat /etc/crontab


Resultado:

run-parts /etc/cron.hourly
run-parts /etc/cron.daily
run-parts /etc/cron.weekly
run-parts /etc/cron.monthly


Se verificaron permisos:

ls -la /etc/cron.*


Resultado:

drwxr-xr-x root root


**Evidencia:**

- Screenshots/53_find_permissions.png  

---

## Análisis

Los scripts cron son ejecutados por root, pero no son modificables por el usuario www-data, por lo que este vector no es explotable.

---

## 4) Enumeración de usuarios y archivos sensibles

Se identificaron usuarios locales:

ls -la /home


Resultado:

alice
bob
sysadmin


Se identificaron archivos sensibles:

/home/bob/flag3.txt
/home/bob/backups/alice_backup.zip


**Evidencia:**

- Screenshots/40_alice_home.png  
- Screenshots/51_alice_files_permissions.png  
- Screenshots/55_flags_found.png  

---

## 5) Análisis de backups y credenciales

Se identificó un archivo backup protegido:

alice_backup.zip


El archivo fue descargado y analizado.

Se extrajo un hash utilizando:

zip2john alice_backup.zip > zip_hash.txt


Se crackeó utilizando rockyou:

john zip_hash.txt --wordlist=/usr/share/wordlists/rockyou.txt


Password obtenida:

123456.whitegieter


El archivo contenía credenciales codificadas en base64:

YWxpY2U6U3VwM3JVZXRfMjYxCg==


Decodificación:

alice:Sup3rUet_261


**Evidencia:**

- Screenshots/34_zip_hash_created.png  
- Screenshots/34_zip_password_cracked.png  
- Screenshots/35_zip_extracted.png  
- Screenshots/37_base64_decoded_credentials.png  

---

## 6) Enumeración del directorio temporal (/tmp)

Se verificó el contenido del directorio temporal:

ls -la /tmp


Resultado:

drwxrwxrwt root root


Esto confirma que el directorio es escribible por cualquier usuario.

**Evidencia:**

- Screenshots/60_tmp_directory.png  

---

## 7) Limitaciones observadas en la webshell

Se observaron limitaciones técnicas:

- Algunos comandos muestran pantalla en blanco
- Comandos interactivos no funcionan correctamente
- La salida stderr no siempre se muestra

Esto es esperado debido a las limitaciones del entorno PHP webshell.

---

## Conclusión de la fase

La enumeración permitió identificar múltiples vectores potenciales de escalada de privilegios:

Vectores evaluados:

- Cron jobs → no explotable
- Permisos de usuarios → restringidos
- Archivos sensibles → accesibles parcialmente
- Binarios SUID → presentes
- PolicyKit / pkexec → superficie de ataque identificada

Esto confirma que el sistema presenta condiciones favorables para escalada de privilegios.

La FLAG4 solo es accesible con privilegios root.

Ubicación esperada:

/root/flag4.txt


---

## Impacto de seguridad

Una escalada exitosa desde www-data a root permitiría:

- Control total del sistema
- Acceso a todos los archivos
- Compromiso completo del servidor
- Persistencia del atacante
- Acceso a información sensible

---

## Mitigaciones recomendadas

- Mantener el sistema actualizado
- Minimizar binarios SUID innecesarios
- Aplicar principio de mínimo privilegio
- Auditar configuraciones del sistema
- Monitorizar actividad sospechosa
- Restringir ejecución de comandos desde aplicaciones web

---

## Evidencias completas

- Screenshots/15_webshell_command_execution.png  
- Screenshots/16_www-data_access.png  
- Screenshots/17_id_command.png  
- Screenshots/18_suid_files.png  
- Screenshots/22_pkexec_version.png  
- Screenshots/34_zip_hash_created.png  
- Screenshots/34_zip_password_cracked.png  
- Screenshots/35_zip_extracted.png  
- Screenshots/37_base64_decoded_credentials.png  
- Screenshots/40_alice_home.png  
- Screenshots/51_alice_files_permissions.png  
- Screenshots/52_alice_suid_files.png  
- Screenshots/53_find_permissions.png  
- Screenshots/55_flags_found.png  
- Screenshots/60_tmp_directory.png  




