# Cómo instalar el perfil de ArtuX

1. Crea un repositorio público llamado exactamente `itsartuuu27` (igual que tu usuario de GitHub).
2. Sube **todo el contenido** de esta carpeta, conservando `.github/workflows/` y `assets/`.
3. Asegúrate de que `README.md` esté en la raíz del repositorio.
4. Para las métricas automáticas, crea un token de GitHub con permisos de lectura de datos públicos y escritura de contenidos del repositorio, y guárdalo en Settings → Secrets and variables → Actions como `METRICS_TOKEN`.
5. En Actions, habilita los workflows y ejecuta `GitHub Metrics` con `Run workflow`.

Las imágenes del banner, avatar gráfico y pie son SVG locales incluidos en `assets/`. Las tarjetas de estadísticas y los iconos de tecnologías se cargan desde servicios externos.
