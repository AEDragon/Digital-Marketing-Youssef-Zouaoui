# Digital Marketing · ESSECT 2026

Youssef Zouaoui · 2e année Informatique de Gestion · ESSECT, Tunis

## 1. Projet d'examen : Idarati (إدارتي)

**Un seul déplacement, dossier complet.** Idarati est un assistant IA qui explique les démarches administratives tunisiennes. On pose sa question en derja, en arabizi, en arabe ou en français (même à la voix), et l'application indique **les papiers à apporter, les frais et le lieu**, avec la source officielle et une checklist à cocher.

| | |
|---|---|
| 📱 **Application en ligne** | https://idarati-alpha.vercel.app |
| 🖥️ **Présentation du projet** | https://idarati-projet.vercel.app · code : [`idarati-presentation/`](idarati-presentation/) |
| 📄 **Les 7 étapes du chapitre 2** | [PDF complet](projet/Idarati_7_etapes.pdf) · [PDF court (2 pages)](projet/Idarati_7_etapes_court.pdf) · [version Markdown](projet/Idarati_7_etapes.md) |

Approche IA : **RAG** (fiches officielles sourcées et datées) **+ agents** (Compréhension, Vérificateur, Préparation).

## 2. CC : Portfolio personnel

| | |
|---|---|
| 🌐 **Site en ligne** | https://youssef-zouaoui.vercel.app |
| 💻 **Code** | [`portfolio/`](portfolio/) (HTML, CSS, JavaScript, déployé sur Vercel) |

## Lancer en local

Les sites sont statiques : ouvrez `index.html`, ou bien :

```bash
python -m http.server 8000
# puis http://localhost:8000/portfolio/ et http://localhost:8000/idarati-presentation/
```
