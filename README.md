# Ciberseguridad Labs

Hola, soy Thomas. Estudié Sistemas (llegué al semestre 4 de 9 en TESCI) y estoy retomando mi formación especializándome en ciberseguridad. Practico desde mi celular con Termux, en sesiones cortas después del trabajo.

Este repositorio documenta lo que voy aprendiendo, con la evidencia de cada práctica. Todo se hace **solo en mi propia red y en sitios públicos de ejemplo**.

## Lo que he practicado

| # | Tema | Qué hice |
|---|------|----------|
| 1 | Fundamentos de redes | DNS con `dig`, encabezados HTTPS con `curl -I`, IP local con Python cuando Android negó permisos |
| 2 | IP privada/pública, NAT, TCP vs UDP | Localicé mi gateway con `ping`, comprobé que los dispositivos comparten la IP pública y elegí TCP/UDP según el caso |
| 3 | Viaje de un paquete y Linux básico | `traceroute` hasta Google, crear/leer archivos y ver permisos con `ls -la` |
| 4 | Operaciones con archivos en Linux | `grep`, `>>`, `cp`, `mv` y `rm -i` con confirmación |
| 5 | Escaneo con nmap (mi red) | Descubrimiento de hosts con `-sn`, puertos abiertos y detección de servicios con `-sV`; guardé el escaneo en un archivo privado |
| 6 | HTTP con curl | HEAD vs GET, códigos 200/301/404, seguir redirecciones con `-L`, encabezados de seguridad y guardar salida con `>` + `grep` |
| 7 | Permisos en Linux con chmod | Leí ternas `rwx` con `ls -l`, apliqué `chmod 644`, creé y ejecuté un script con `chmod +x`, y practiqué el principio de mínimo privilegio |

## Herramientas

Termux · Linux (bash) · nmap · curl · dig · Python · Git

## Regla de oro

Público o mío, va. Privado y ajeno sin autorización, no. Nunca publico contraseñas, cookies de sesión, tokens ni datos de mi red que no deban salir.

## En curso

- Seguir sumando una práctica documentada por lección
- Practicar `chmod` con más ejemplos hasta poder explicarlo en una clase o tutoría
