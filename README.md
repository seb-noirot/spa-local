# Spa local

**Le carnet d’entretien de ton jacuzzi, sur ton téléphone.** Relève les mesures de l’eau, calcule des doses à partir des étiquettes de tes produits et retrouve ce qui est à faire pour chaque bassin.

[**Ouvrir l’application**](https://spa-local.vercel.app/) · [Voir la présentation](https://spa-local.vercel.app/presentation.html)

Spa local est une PWA sans compte. Les réglages et le journal restent dans le navigateur. L’app est disponible en français, anglais et norvégien et fonctionne hors ligne après mise en cache.

## Utilisation

| Pour | Où aller |
| --- | --- |
| Enregistrer le volume et la fréquence de contrôle de chaque bassin | **Jacuzzis** |
| Relever le pH, l’alcalinité et le chlore libre | **Aujourd’hui → Nouvelle mesure** |
| Configurer un correcteur avec une plage cible, une dose et un plafond par ajout | **Produits → Selon une mesure** |
| Configurer un traitement à dose fixe ou selon le nombre de baigneurs | **Produits → Règle de dosage** |
| Déclarer une baignade ou retrouver un traitement à faire | **Aujourd’hui → Traitements et baignades** |
| Relire les mesures, les baignades et les quantités ajoutées par bassin | **Journal** |
| Changer de langue ou transférer une sauvegarde JSON | **Paramètres**, via la roue dentée |

Les formules reprennent les règles que tu saisis depuis l’étiquette du produit. Une cible peut produire une fourchette de dose, et le plafond renseigné peut la limiter ou bloquer le résultat. Pour un traitement après baignade, le carnet peut combiner la fréquence après usage avec un délai maximal depuis le dernier ajout déclaré. Ces rappels s’affichent dans l’app.

## Sauvegardes

Dans **Paramètres**, exporte un fichier JSON avec ou sans historique. À l’import, l’app affiche un résumé du fichier avant de l’appliquer.

- **Ajouter** préserve tes réglages pour les éléments déjà présents et évite de réimporter les mêmes entrées du journal.
- **Remplacer** reprend les réglages du fichier après confirmation. Avec l’historique coché, il reprend aussi le journal du fichier. Sans historique importé, il conserve le journal local des jacuzzis présents dans le fichier.

Le format porte l’identifiant `spa-local-backup` et un numéro de version. Effacer les données du site efface la copie locale, alors garde le fichier de sauvegarde séparément.

## Développement

Le site utilise HTML, CSS et JavaScript natif. Il n’y a ni dépendances à installer ni commande de build.

```bash
git clone https://github.com/seb-noirot/spa-local.git
cd spa-local
python3 -m http.server 8000
```

Ouvre [localhost:8000](http://localhost:8000) pour utiliser l’app et [la présentation](http://localhost:8000/presentation.html) pour voir la page publique. Le service worker fonctionne sur localhost et sur un hébergement HTTPS.

| Fichier | Rôle |
| --- | --- |
| `index.html` | Carnet, calcul des doses, historique, traductions et sauvegardes |
| `presentation.html` | Page publique et aperçu illustratif du carnet |
| `manifest.webmanifest` | Installation de la PWA |
| `sw.js` | Précache et ouverture hors ligne |
| `AGENTS.md` | Règles de maintenance et vérifications pour les mises à jour assistées par IA |

Le déploiement Vercel sert ces fichiers statiques. La production est aujourd’hui publiée directement sur Vercel après le commit GitHub.
