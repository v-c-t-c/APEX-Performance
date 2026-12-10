[prompts.md](https://github.com/user-attachments/files/36154677/prompts.md)
# Journal de Traçabilité des Prompts (TP Site Vitrine M2 STAPS)

**Étudiants :** Binôme Master 2 STAPS - Communication Digitale  
**Assistant IA utilisé :** Gemini Notebook / ChatGPT (LLM)  
**Projet :** Apex Performance - Site Vitrine & Fiche Marketing  

---

## Étape 1 : Conception de la Stratégie Marketing & Définition du Persona

* **Prompt 1.1 (Contexte & Persona) :**  
  > *"Agis comme un expert en marketing sportif et communication digitale. Propose un persona détaillé (âge, profession, objectifs, freins, habitudes numériques) et une proposition de valeur pour un studio de coaching sportif privé basé à Lyon visant les cadres supérieurs sédentaires."*
  * **Analyse de la réponse et corrections apportées :** L'IA a proposé un profil très pertinent ("Marc, 42 ans, directeur financier"). J'ai ajusté ses freins en ajoutant une peur explicite des blessures au dos (hernie discale), ce qui renforce l'argument des diplômés STAPS.

* **Prompt 1.2 (Pipeline de Conversion) :**  
  > *"Crée un tableau HTML de pipeline de conversion en 6 étapes (Visiteur, Lead, Lead qualifié, Opportunité, Client, Ambassadeur) pour un site de coaching sportif avec l'action du visiteur, notre action, l'indicateur et des taux de passage réalistes."*
  * **Analyse de la réponse et corrections apportées :** Les taux initiaux de l'IA étaient trop optimistes (10% de conversion visiteur-lead). Je les ai corrigés à 4% pour coller aux standards du web et au modèle donné dans le TP STAPS.

---

## Étape 2 : Structure du Site & Génération HTML5

* **Prompt 2.1 (Architecture & Navigation) :**  
  > *"Génère la structure HTML5 propre et sémantique pour 6 pages d'un site vitrine sportif (index, informations, formulaire, offres, apropos, contact) partageant toutes le même menu de navigation fonctionnel."*
  * **Analyse de la réponse et corrections apportées :** Le code généré était conforme avec l'utilisation des balises `<header>`, `<nav>`, `<main>` et `<footer>`. J'ai vérifié la présence de l'attribut `alt` sur toutes les images et des liens relatifs entre pages.

* **Prompt 2.2 (Page Formulaire & RGPD) :**  
  > *"Rédige le code de la page formulaire.html intégrant le lien vers un Google Forms en target='_blank', un bloc d'incitation (bilan 15 min offert) et un paragraphe strict sur la conformité RGPD."*
  * **Analyse de la réponse et corrections apportées :** Ajout manuel d'une simulation d'iframe et des mentions légales sur le consentement préalable à la collecte des données personnelles.

---

## Étape 3 : Feuille de Style CSS Externe Adaptative

* **Prompt 3.1 (CSS Responsive & Charte graphique) :**  
  > *"Écris la feuille de style externe style.css pour le site Apex Performance. Utilise une palette bleu athlétique (#1e3a8a) et vert performance (#10b981), une typographie moderne, des cartes d'offres et des media queries pour smartphone."*
  * **Analyse de la réponse et corrections apportées :** La version initiale écrasait le menu sur mobile. J'ai ajouté un `flex-direction: column` et un espacement adapté dans les `@media (max-width: 768px)`.

---

## Étape 4 : Validation Critique & Recette Technique

* **Vérification de l'esprit critique :** Le LLM a proposé au départ des KPI uniquement centrés sur la notoriété. J'ai réorienté la demande pour inclure des KPI financiers et de conversion indispensables à l'évaluation (Coût Par Lead, Taux de Qualification).
* **Crédits des images :** Images d'illustration générées via Gemini Image Generator & Unsplash (Licence libre de droits).
