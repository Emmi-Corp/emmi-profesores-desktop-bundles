# emmi-profesores-desktop-bundles

🚫 **Este repo NO contiene código fuente.** Es solo un host de release artifacts para el sistema de hot-update del wrapper de escritorio [`emmi-profesores-desktop`](https://github.com/Emmi-Corp/emmi-profesores-desktop).

## Qué es esto

Cada vez que se hace push a `main` en [`emmi-frontend`](https://github.com/Emmi-Corp/emmi-frontend), una GitHub Action builds el static export del front, lo comprime, y lo publica acá como un release con tag `frontend-latest` (sobrescribiendo el anterior).

Las apps de escritorio instaladas (`Emmi Profesores`) consultan ese release en cada arranque a través de su módulo `frontend-updater` y, si la versión es nueva, descargan el bundle en background y lo aplican al próximo restart.

## Por qué es público

Las apps instaladas en máquinas de profesores **no tienen GitHub token**. Para que `electron-updater` y el `frontend-updater` puedan descargar los assets sin auth, el repo TIENE que ser público.

**No hay riesgo de exposición**: el contenido del bundle es JS/CSS/HTML compilado del front, exactamente lo mismo que ya viaja dentro de cualquier `.dmg`/`.exe` instalado. El código fuente vive en el repo privado de `emmi-frontend`.

## Estructura del release `frontend-latest`

Solo hay UN release, con tag `frontend-latest`, que contiene siempre 2 assets:

- **`out.tar.gz`** — el `out/` del static export de Next.js, comprimido
- **`version.json`** — manifest con el SHA del commit y el timestamp del build:
  ```json
  {
    "version": "abc1234567890def...",
    "builtAt": "2026-04-07T03:00:00Z"
  }
  ```

## ⚠️ NO commitear acá a mano

Este repo no debería tener commits manuales. Todo lo que entra acá lo escribe el workflow `publish-desktop-bundle.yml` de `emmi-frontend`. Si necesitás rollback de una versión vieja del front:

```bash
# Bajás un bundle viejo (de un commit conocido)
git clone <emmi-frontend>
cd emmi-frontend
git checkout <commit-sha>
yarn install
yarn build:desktop
tar czf out.tar.gz out/
echo '{"version":"<sha>","builtAt":"<timestamp>"}' > version.json

# Lo subís sobrescribiendo el actual
gh release upload frontend-latest out.tar.gz version.json --clobber \
  --repo Emmi-Corp/emmi-profesores-desktop-bundles
```

Próximo restart de los desktops instalados → bajan el bundle viejo y "rollback".

## Documentación completa

Para entender el sistema de hot-update entero (arquitectura, flow diagram, troubleshooting, casos de release):

👉 [`emmi-profesores-desktop` README](https://github.com/Emmi-Corp/emmi-profesores-desktop#readme)
