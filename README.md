# Spa local

Maquette en HTML, CSS et JavaScript, sans dépendance ni serveur de données.

- Aperçu rapide : ouvre `index.html` dans un navigateur.
- Mode PWA : sers le dossier en HTTPS ou sur localhost. Le service worker met les fichiers en cache lors de la première visite. Pour Vercel, importe depuis GitHub le dossier contenant ces fichiers comme site statique, sans commande de build.
- Les profils, les produits et le journal restent dans le stockage local du navigateur. Effacer les données du site les supprime.
- Le calculateur utilise uniquement les règles de dosage proportionnelles saisies depuis les étiquettes. Le profil initial contient seulement un nom et un volume de 1 500 L.
- L’interface est disponible en français, en anglais et en norvégien. Le choix de langue est enregistré sur cet appareil.
- Le dernier contrôle est daté d’après la dernière mesure du jacuzzi sélectionné. Dans les réglages du jacuzzi, renseigne un nombre de jours pour faire apparaître « Contrôle à faire » à l’échéance dans l’app.
- Choisis pour chaque produit l’unité figurant sur l’étiquette, notamment la cuillère à café (tsp) ou la cuillère à soupe (tbsp). La même unité est utilisée lors du calcul et dans le journal.
- Enregistre une cible basse et une cible haute dans la fiche du produit. Le calculateur préremplit ces bornes, les compare à la dernière mesure et estime une fourchette de dosage. Le plafond par ajout saisi sur la fiche peut limiter ou bloquer le résultat.
