# Aula de Inspección Educativa · versión para GitHub Pages

Todo el contenido (la página y los 78 PDF) va cifrado con AES-256. Sin usuario y contraseña no se puede leer, aunque el repositorio sea público.

## Dos accesos en la misma página

- **Alumnos:** entran con su usuario y contraseña y ven el Aula.
- **Administrador (pepe):** al entrar elige «Entrar al Aula» o «Panel de administración». Dentro del Aula tiene además un botón «Panel de administración».

## Publicarlo en GitHub (una sola vez)

1. Crea un repositorio **público** llamado `aula-inspeccion`.
2. Sube todo el contenido de esta carpeta, incluida la subcarpeta `pdf`.
3. Ve a **Settings → Pages**, elige **Branch: main** y la carpeta **/ (root)**, y pulsa **Save**.
4. El Aula queda en `https://TU-USUARIO.github.io/aula-inspeccion/`.

## Dar de alta a un alumno

1. Entra como `pepe` y abre el **Panel de administración**.
2. La primera vez, activa la **publicación automática**: el panel explica cómo crear el token de GitHub (solo para este repositorio, con el permiso «Contents: Read and write»). Queda guardado y cifrado con tu contraseña, así que funciona desde cualquier dispositivo.
3. Escribe el nombre del alumno; el usuario se propone solo. Pulsa **Dar de alta** y envíale los datos con **Enviar al alumno** o **Copiar**. Podrá entrar en uno o dos minutos.

Desde la lista puedes darle una contraseña nueva o quitarle el acceso.

## Qué protege y qué no

- **Protege:** nadie sin usuario y contraseña puede leer el contenido ni los PDF.
- **No protege:** que un alumno comparta su contraseña o guarde los PDF que ya ha abierto.
