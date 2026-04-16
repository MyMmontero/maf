<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# maf

Este proyecto está preparado para funcionar en GitHub Pages como una aplicación estática generada por Vite.

## Run Locally

**Prerequisitos:** Node.js

1. Instala dependencias:
   `npm install`
2. Ejecuta en desarrollo:
   `npm run dev`
3. Abre `http://localhost:3000`

## Generar archivos estáticos para GitHub Pages

1. Crea los archivos estáticos en `docs/`:
   `npm run build`
2. El contenido listo se colocará en `docs/`.
3. En GitHub, configura Pages para servir desde la rama `main` y la carpeta `/docs`.

## Publicar en GitHub

1. Crea un repositorio llamado `maf` en GitHub.
2. En este proyecto local, agrega el remoto de GitHub y sube los archivos:
   ```bash
   git remote add origin https://github.com/<tu-usuario>/maf.git
   git branch -M main
   git add .
   git commit -m "Initial maf GitHub Pages setup"
   git push -u origin main
   ```
3. Luego activa GitHub Pages en la configuración del repo y usa la carpeta `docs`.
