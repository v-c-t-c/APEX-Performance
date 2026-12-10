[README.md](https://github.com/user-attachments/files/36154341/README.md)
# README — TP Site Vitrine & Communication Digitale (M2 STAPS)

## 📌 Présentation du Projet
* **Titre du Projet :** Apex Performance — Studio de Coaching Sportif & Reconditionnement Physique (Lyon)
* **Cadre :** TP Master 2 STAPS — Module Communication Digitale & Stratégie Web
* **Objectif :** Conception et réalisation d'un site vitrine multipage adaptatif (HTML5/CSS3) combiné à une stratégie de marketing digital formalisée (persona, tunnel de conversion, KPI, RGPD) et un dispositif de collecte de prospects via Google Forms.

---

## 📁 Arborescence et Structure du Projet

```text
TP_Site_Vitrine_STAPS/
├── index.html              # Page d'accueil (Présentation, proposition de valeur, CTA)
├── informations.html       # Page Fiche Marketing (Persona, Objectifs SMART, Pipeline, KPI, RGPD)
├── formulaire.html         # Page Formulaire (Intégration Google Forms & mentions RGPD)
├── offres.html             # Page Services & Tarifs (Formules Solo, Pack, Remote)
├── apropos.html            # Page Expertise STAPS (Diplômes, physiologie, reconditionnement)
├── contact.html            # Page Contact & FAQ (Coordonnées Lyon, accès, FAQ prospects)
├── README.md               # Documentation générale du projet (ce fichier)
├── prompts.md              # Journal des prompts IA (Traçabilité & posture critique)
├── google_forms_guide.md   # Guide de création et paramétrage du Google Forms (9 questions)
└── css/
    └── style.css           # Feuille de style CSS3 externe unique (Responsive Design)
```

---

## 🚀 Guide d'Installation et d'Utilisation

### 1. Consultation du Site Web
1. Téléchargez et dézippez l'archive `TP_Site_Vitrine_STAPS_v2.zip`.
2. Ouvrez le fichier `index.html` dans n'importe quel navigateur moderne (Google Chrome, Mozilla Firefox, Safari, Microsoft Edge).
3. Naviguez à travers les 6 pages via le menu de navigation réactif.

### 2. Configuration du Formulaire Google Forms
1. Consultez le fichier `google_forms_guide.md` pour obtenir la liste exacte des 9 questions qualifiantes (objectifs, fréquence, budget, consentement RGPD).
2. Créez un nouveau formulaire sur Google Forms avec ces questions.
3. Dans l'onglet **Paramètres** de Google Forms, assurez-vous de désactiver l'option *"Restreindre aux utilisateurs de l'organisation"* afin de rendre le formulaire public.
4. Récupérez le lien de partage public et le code d'intégration `<iframe>`, puis insérez-les dans `formulaire.html`.

---

## 🎯 Synthèse de la Fiche Marketing (`informations.html`)

* **Positionnement :** Studio de coaching haut de gamme et reconditionnement physique encadré par des professionnels diplômés Master STAPS à Lyon.
* **Persona Cible (Marc, 42 ans) :** Cadre supérieur sédentaire, souffrant de maux de dos chroniques et cherchant à reprendre une activité physique sans risque de blessure.
* **Pipeline de Conversion :**
  1. *Attraction :* SEO local (Lyon 2e / Presqu'île), Instagram & Réseau Kinés.
  2. *Intérêt :* Lecture des pages `apropos.html` et `offres.html`.
  3. *Action :* Clic sur le CTA "Bilan offert (15 min)".
  4. *Qualification :* Remplissage du questionnaire sur `formulaire.html`.
  5. *Prise de contact :* Appel téléphonique d'évaluation (Lead chaud).
  6. *Conversion :* Inscription à un programme d'accompagnement 3 ou 6 mois.
* **Indicateurs de Performance (KPIs) :**
  * Traffic mensuel cible : 1 500 Visiteurs Uniques (VU)
  * Taux de conversion site -> formulaire : 4 % (soit 60 leads/mois)
  * Coût par Lead (CPL) : < 8,50 €

---

## 🛡️ Protection des Données & RGPD

Conformément à la réglementation européenne (RGPD) :
* Les données collectées via le formulaire sont strictly réservées à l'établissement du bilan personnalisé.
* Une case à cocher obligatoire garantit le consentement libre et éclairé de l'utilisateur.
* Aucune donnée n'est cédée ni revendue à des tiers.
* Un droit d'accès, de rectification et de suppression est garanti via `contact@apex-performance.fr`.

---

## 🤖 Journal des Prompts & Transparence IA (`prompts.md`)

Le projet intègre un journal détaillé documentant l'interaction avec l'IA générative :
* **Définition du cadre et du rôle :** Expert en marketing STAPS et développeur front-end.
* **Génération structurée :** Élaboration des tableaux de KPI, du pipeline et du code sémantique HTML/CSS.
* **Relecture et validation critique :** Vérification humaine de la cohérence des formules statistiques, du respect de l'accessibilité web et du droit des données.

---
*Projet réalisé dans le cadre du Master 2 STAPS — Promotion 2026-2027.*
