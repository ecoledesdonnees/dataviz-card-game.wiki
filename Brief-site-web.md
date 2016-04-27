#### Contexte

**Présupposés**

* on utilise Github comme platforme pour le site (en combinaison avec Jekyll ou autre pour le blog)  
* on utilise des Google spreadsheet pour stocker les contributions, en plus d'une autre plateforme pour ce qui est des contenus types SVG, photos, etc.  

**Avantages**

* Plateforme très légère, en HTML, CSS, JS et un peu de SQL (pour faire des requêtes sur Google spreadsheet).  
* Il est simple de générer des pages thématiques au besoin (i.e. page auteur avec toutes ses contributions) via les Google spreadsheet  
* Très simple à forker et réutiliser, tous les contenus sont sur Github directement (sauf le contenu des spreadsheet, mais l'export est simple)  
* Pas de gestion de login, ni de serveur (et le uptime de Google et Github est de plus de 99%)  
* Si on décide un jour de ne plus mettre à jour le projet, tous les contenus seront accessibles et réutilisables aussi longtemps que Github existera  
* Le seul élément payant serait le nom de domaine dédié  

**Considérations**

* J'ai privilégié des fonctionnalités relativement basiques (formulaire et tableau filtrable), qui nécessitent un minimum de temps de dev
* Une url unique par item est nécessaire pour faciliter le partage
* Les formulaires sont pensés pour structurer et faciliter la contribution sans la brider, d'où la présence systématique d'une case "commentaires" pour rajouter du texte libre

**Budget**  
  
Un budget d'environ 1500 euros est prévu pour ce projet.

#### Pour contribuer une nouvelle carte dataviz

**Interface**  
  
Formulaire simple avec :
* case à remplir (nom, email, commentaires)
* case à cocher (déjà testé?)
* menu déroulant (compatible avec toutes le règles/certaines règles seulement)
* bouton d'upload

**Fonctionnalités**  
* Écriture des réponses dans une Google spreadsheet
* Upload de fichier (.svg, .ai, .png) [lieu de stockage à déterminer]
* Envoi d'email résumé aux administrateurs lors de la complétion

#### Pour contribuer une nouvelle carte histoire

**Interface**  
  
Formulaire simple avec :  
* case à remplir (nom, email, jeu de données utilisé, commentaires)
* case à cocher (déjà testé?)
* bouton d'upload

**Fonctionnalités**  
* Écriture des réponses dans une Google spreadsheet
* Upload de fichier (.svg, .ai, .png) [lieu de stockage à déterminer]
* Envoi d'email résumé aux administrateurs lors de la complétion

#### Pour contribuer une nouvelle règle

**Interface**  
  
Formulaire simple avec :  
* case à remplir (nom, email, audience, description, déroulé, commentaires)
* case à cocher (déjà testé? variante d'une règle existante?)

**Fonctionnalités**  
* Écriture des réponses dans une Google spreadsheet
* Envoi d'email résumé aux administrateurs lors de la complétion

#### Pour visualiser les contributions de cartes et de règles

**Interface**  
Rangées de cartes

**Fonctionnalités**  
* Possibilité de filtrer et ordonner
* URL unique par item
* Bouton pour copie rapide d'url
* Bouton et interface pour impression

#### Pour contribuer un retour d'expérience

**Interface**  
  
Formulaire simple avec :  
* case à remplir (nom, email, date, public, nombre de participants, contexte, description, commentaires)
* case à cocher (retour des participants positif/négatif/mitigé)
* bouton d'upload

**Fonctionnalités**  
* Écriture des réponses dans une Google spreadsheet
* Upload de photos [lieu de stockage à déterminer]
* Envoi d'email résumé aux administrateurs lors de la complétion

#### Pour visualiser les retours d'expérience

**Interface**  
Blog du site  

**Fonctionnalités**  
Aucune en particulier, les emails résumés serviront de base pour la publication par les administrateurs.