# Postule Intelligemment

Plateforme statique de diffusion des offres d'emploi, stages et consultances en RDC. Chaque annonce possède une fiche détaillée qui aide le candidat à comprendre le poste, vérifier les conditions et préparer son dossier avant de quitter le site pour postuler.

## Déploiement

Le dépôt est relié à Vercel. Chaque commit sur la branche `main` déclenche un déploiement de production. Aucun build ni framework n'est nécessaire.

## Mise à jour des offres

Modifier `offres.js` : ajouter les nouvelles annonces au début du tableau `OFFRES`, puis enregistrer le commit. Les offres dont la date limite est passée sont masquées automatiquement selon la date de Kinshasa.

### Champs de base

- `titre`, `organisme`, `ville`, `type` (Emploi, Stage ou Consultance), `secteur`
- `limite` au format AAAA-MM-JJ ; chaîne vide si inconnue
- `profil` ou `accroche` pour le résumé visible sur la carte
- `url` : lien de l'annonce ou du portail officiel
- `conseil` : conseil de préparation court

### Champs détaillés pour la fiche candidature

- `description` : présentation complète et fidèle du poste
- `missions` : tableau de missions et responsabilités
- `conditions` : tableau des critères et conditions obligatoires
- `profilDetail` ou `exigences` : qualifications, expérience et compétences attendues
- `documents` : tableau des pièces à joindre
- `preparation` : conseils pour adapter le CV, la lettre et le dossier
- `etapes` : tableau des étapes de candidature
- `modeCandidature` : `lien`, `email`, `telephone`, `whatsapp` ou `physique`
- `email`, `objetEmail`, `telephone`, `lienCandidature`, `adresseDepot`, `instructions`
- `urlCandidature` : URL exacte du formulaire ou de la page de candidature
- `sourceUrl` : URL de l'annonce originale pour vérification

Exemple de structure (remplacer les valeurs par les informations vérifiées de chaque annonce) :

```js
{
  titre: "Assistant administratif",
  organisme: "Organisation",
  ville: "Kinshasa",
  type: "Emploi",
  secteur: "Administration",
  limite: "2027-01-15",
  accroche: "Appui administratif et organisationnel.",
  description: "Résumé fidèle du poste tel que décrit dans l'annonce.",
  missions: ["Mission confirmée 1", "Mission confirmée 2"],
  conditions: ["Condition confirmée 1", "Condition confirmée 2"],
  profilDetail: "Diplôme, expérience et compétences réellement demandés.",
  documents: ["CV", "Lettre de motivation", "Autres pièces explicitement demandées"],
  preparation: "Conseils pratiques pour préparer un dossier conforme.",
  etapes: ["Étape 1", "Étape 2"],
  modeCandidature: "email",
  email: "recrutement@exemple.org",
  objetEmail: "Candidature – Assistant administratif",
  instructions: "Respecter le format et la date limite précisés dans l'annonce.",
  url: "https://exemple.org/offre",
  sourceUrl: "https://exemple.org/offre"
}
```

## Règles éditoriales importantes

1. Ne jamais inventer les missions, diplômes, années d'expérience, salaires, pièces exigées, coordonnées ou délais.
2. Distinguer clairement les exigences du recruteur et nos conseils de préparation.
3. Si une information manque, le site l'indique comme non précisée et renvoie vers l'annonce source ou une confirmation du recruteur.
4. Pour les candidatures par e-mail, indiquer l'adresse et l'objet si l'annonce les fournit.
5. Pour les candidatures par téléphone, WhatsApp ou dépôt physique, renseigner uniquement les coordonnées officielles.
6. Vérifier les liens et les dates avant chaque publication.
7. Ne pas enregistrer de données personnelles de candidats sur ce site.
