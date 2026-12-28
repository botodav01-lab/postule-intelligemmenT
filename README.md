# Postule Intelligemment

Plateforme statique de diffusion et d'explication des offres d'emploi, stages, consultances, engagements et viviers professionnels en RDC. Chaque fiche aide le candidat à comprendre le poste, vérifier les conditions et préparer son dossier avant de quitter le site pour postuler.

## Déploiement

Le dépôt est relié à Vercel. Chaque commit sur la branche `main` déclenche un déploiement de production. Aucun build ni framework n'est nécessaire.

## Mise à jour des offres

Modifier `offres.js` : ajouter les annonces au début du tableau `OFFRES`, avec les plus urgentes en premier. Les offres dont la date limite est passée sont masquées automatiquement selon la date et l'heure de Kinshasa. Les heures de clôture explicites sont prises en compte.

### Champs de base

- `titre`, `organisme`, `ville`, `type` (`Emploi`, `Stage`, `Consultance`, `Engagement`, `Vivier`), `secteur`
- `limite` au format AAAA-MM-JJ ; chaîne vide si inconnue
- `limiteHeure` au format HH:MM si l'heure est explicitement indiquée
- `accroche` ou `profil` pour le résumé de la carte
- `contrat`, `nombrePostes`, `remuneration` si ces informations sont vérifiées
- `url` : lien de l'annonce ou du portail officiel
- `sourceUrl` : annonce originale pour vérification

### Champs détaillés pour la fiche candidature

- `description` : présentation fidèle du poste
- `missions` : tableau des missions/résponsabilités explicitement publiées
- `conditions` : tableau des critères et conditions obligatoires
- `profilDetail` ou `exigences` : qualifications, expérience et compétences
- `documents` : tableau des pièces à joindre
- `preparation` : conseils pour adapter CV, lettre et dossier
- `etapes` : étapes de candidature
- `modeCandidature` : `lien`, `email`, `telephone`, `whatsapp` ou `physique`
- `email`, `emailCc`, `objetEmail`, `telephone`, `lienCandidature`, `adresseDepot`, `instructions`
- `urlCandidature` : URL du formulaire ou de la page de candidature
- `vigilance` : alerte importante (vivier sans garantie, données personnelles, contact à vérifier, incohérence, etc.)

### Exemple

```js
{
  titre: "Assistant administratif",
  organisme: "Organisation",
  ville: "Kinshasa",
  type: "Emploi",
  secteur: "Administration",
  limite: "2027-01-15",
  limiteHeure: "12:00",
  accroche: "Appui administratif et organisationnel.",
  description: "Résumé fidèle de l'annonce.",
  missions: ["Mission confirmée"],
  conditions: ["Condition confirmée"],
  profilDetail: "Diplôme, expérience et compétences annoncés.",
  documents: ["CV", "Lettre de motivation"],
  preparation: "Conseils pratiques distincts des exigences.",
  etapes: ["Étape 1", "Étape 2"],
  modeCandidature: "email",
  email: "recrutement@exemple.org",
  emailCc: "copie@exemple.org",
  objetEmail: "Candidature – Assistant administratif",
  contrat: "CDI",
  nombrePostes: 1,
  remuneration: "Uniquement si publiée",
  vigilance: "Point à vérifier auprès du recruteur",
  url: "https://exemple.org/offre",
  sourceUrl: "https://exemple.org/offre"
}
```

## Règles éditoriales et qualité

1. Ne jamais inventer missions, diplômes, années d'expérience, salaires, pièces exigées, coordonnées ou délais.
2. Distinguer les exigences du recruteur des conseils de préparation de Postule Intelligemment.
3. Si une information manque, la signaler comme non précisée et orienter vers l'annonce source ou une confirmation du recruteur.
4. Pour les candidatures par e-mail, renseigner l'adresse, l'objet et la copie uniquement lorsqu'ils sont publiés.
5. Pour les candidatures par téléphone, WhatsApp ou dépôt physique, utiliser uniquement les coordonnées fournies par une source identifiable.
6. Vérifier les liens, les dates et les heures avant publication.
7. Les annonces de constitution de vivier ne garantissent pas une embauche ou une affectation.
8. Ne pas enregistrer de données personnelles de candidats sur ce site.
9. Signaler les demandes sensibles de documents d'identité et les coordonnées inhabituelles.
