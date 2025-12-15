# Semana 3 - Ejercicio HTML5 Semántico

Este repositorio contiene un ejemplo de página web para la actividad de la Semana 3.

Estructura recomendada:

```
Semana 3/
├── index.html
├── styles.css
├── assets/
│   ├── img/
│   │   └── imagen1.svg
│   └── video/
│       └── video1.mp4
```

Instrucciones rápidas para probar localmente (Windows PowerShell):

```powershell
# Abrir la carpeta en VS Code
code "c:\Users\USER\Desktop\DESARROLLO WEB S3\Semana 3"
# Luego en VS Code instala la extensión Live Server y haz clic en "Go Live" (o botón derecho -> Open with Live Server)
```

Para preparar el repositorio y subir a GitHub (comandos en PowerShell):

```powershell
cd "c:\Users\USER\Desktop\DESARROLLO WEB S3\Semana 3"
git init
git add .
git commit -m "Semana 3 - sitio base"
# Crea un repo público en GitHub (desde la web) y copia la URL, luego:
# Reemplaza <YOUR_REPO_URL> por la URL que GitHub te dé, por ejemplo: https://github.com/usuario/semana-3.git
git remote add origin <YOUR_REPO_URL>
git branch -M main
git push -u origin main
```

Notas para GitHub Pages:
- Sube todos los archivos (incluyendo `assets/img/imagen1.svg` y `assets/video/video1.mp4`).
- En GitHub, ve a `Settings > Pages` y selecciona `Deploy from branch`, elige `main` y la carpeta `/root`.
- Espera unos minutos y tu sitio estará disponible en `https://<tu-usuario>.github.io/<tu-repo>/`.

Importante: Reemplaza `assets/video/video1.mp4` por un archivo .mp4 válido antes de publicar si quieres que el video se reproduzca correctamente. Actualmente el archivo `video1.mp4` es un marcador de posición.

Si quieres, puedo ayudarte a:
- Crear el repositorio en GitHub desde aquí (necesitaría autorización/token),
- O guiarte paso a paso para subir los archivos y habilitar GitHub Pages.
