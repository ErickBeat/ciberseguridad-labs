# 07 — Permisos en Linux con chmod

## Qué practiqué

En Termux leí los permisos de mis archivos con `ls -l`. Cada archivo muestra tres ternas: dueño, grupo y otros. En cada terna, `r` es leer, `w` es escribir y `x` es ejecutar.

Los valores son `r=4`, `w=2` y `x=1`. Cada dígito se calcula por separado y produce tres caracteres:

- `600` = `rw- --- ---` → archivo privado: solo el dueño lee y escribe
- `644` = `rw- r-- r--` → el dueño edita; grupo y otros solo leen
- `700` = `rwx --- ---` → solo el dueño lee, escribe y ejecuta
- `755` = `rwx r-x r-x` → el dueño hace todo; los demás leen y ejecutan, pero no modifican

## Cómo lo explico yo

En `700`, el `7` es la terna completa del dueño: `rwx`. Cada `0` se representa con tres guiones, `---`, porque ese grupo no tiene ningún permiso. Por eso al final se ven seis guiones: `rwx------`.

## Qué hice

1. Cambié un archivo de práctica a `644` con `chmod 644` y verifiqué el cambio con `ls -l`.
2. Creé un script sencillo e intenté ejecutarlo sin permiso `x`: Linux respondió `Permission denied`, como debe ser.
3. Le di permiso de ejecución con `chmod +x`, quedó en `700` y el script corrió.

## Lo que aprendí

El principio de **mínimo privilegio**: cada archivo y cada persona, solo los permisos que necesita y ni uno más. Por eso `777` —todos pueden leer, modificar y ejecutar— casi nunca es la respuesta a un problema de permisos, y un archivo con datos sensibles se queda en `600`, privado.

## Regla de oro

Público o mío, va. Privado y ajeno sin autorización, no. Nunca publico contraseñas, cookies de sesión, tokens ni datos de mi red que no deban salir.
