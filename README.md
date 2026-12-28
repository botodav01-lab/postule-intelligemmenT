# Postule Intelligemment
Site statique, sans dépendance ni base de données. Les neuf stages Enabel sont un premier lot tiré des annonces partagées ; vérifier les annonces et dates avant diffusion. Les offres expirées sont masquées automatiquement selon la date de Kinshasa.

## Déploiement
1. Créer un dépôt GitHub et y téléverser index.html, offres.js et README.md à la racine.
2. Dans Vercel, Add New > Project, importer le dépôt GitHub, choisir Other (site statique), puis Deploy. Aucun build requis.
3. Utiliser l’adresse fournie par Vercel.

## Mise à jour quotidienne
Modifier offres.js dans GitHub : ajouter un objet au début du tableau OFFRES, puis enregistrer le commit. Vercel redéploie automatiquement si le dépôt est connecté. Les champs sont titre, organisme, ville, type (Emploi, Stage ou Consultance), secteur, limite (AAAA-MM-JJ ou chaîne vide si inconnue), profil, conseil, url. Ne pas mettre de données personnelles de candidats. Une date vide signifie « à vérifier ». Vérifier les liens et conditions avant publication. Aucun espace d’administration ni publication automatique depuis ChatGPT dans cette version.
