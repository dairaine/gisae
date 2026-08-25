# gisae

Ce dépôt est configuré pour publier un site web statique avec GitHub Pages.

## Déploiement GitHub Pages

Le workflow de déploiement est dans :

`/home/runner/work/gisae/gisae/.github/workflows/pages.yml`

À faire une seule fois dans GitHub :
- Settings → Pages
- Source: **GitHub Actions**

Ensuite, chaque push sur `main` publie le site.

## Développement local (optionnel)

```bash
python3 server.py
```