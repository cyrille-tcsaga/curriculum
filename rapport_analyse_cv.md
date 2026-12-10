# Rapport d'analyse du CV : Cyrille TOUMI TCHATCHOUANG

Cible : Développeur Full-Stack Java, Accenture Technology Mauritius (Ebene, Maurice), Custom Software Engineering Platform.
Date de l'analyse : 10 novembre 2026.

## 0. Sources et méthode

- **CV analysé** : il n'existe pas de fichier `~/Documents/CV/cv.pdf`. Le CV actuel est la page HTML `src/index.html` du dépôt `curriculum` (dernier commit : "Réoriente le CV vers un profil Développeur Mobile"). Pour reproduire ce qu'un recruteur reçoit, ce HTML a été imprimé en PDF avec Google Chrome (format A4, sans en-tête ni pied de page du navigateur), puis le texte a été extrait avec deux parseurs différents.
- **Description du poste** : la description n'a pas été fournie dans la demande. J'ai utilisé l'offre publique "Full - Stack Java Development", Accenture, "Ebene, Plaine Wilhems, MUS", Custom Software Engineering Platform within Accenture Technology Mauritius. Elle était publiée sur builtin.com (https://builtin.com/job/full-stack-java-development/9558785) et a été retirée le 7 juillet 2026. Niveau indiqué : Analyst. Si l'offre pour laquelle Accenture vous a recontacté est différente, il faut refaire la section 4 avec la bonne offre.
- **Autre version du CV** : une version plus ancienne existe dans `src/cv/index.html`. Elle n'est pas analysée ici, sauf quand une différence révèle une incohérence.

## 1. Extraction intégrale du contenu

Texte recopié tel quel, fautes comprises. Les mentions entre parenthèses en gris à la fin de chaque puce font partie du CV.

### En-tête
- Nom : Cyrille TOUMI TCHATCHOUANG
- Titre : Développeur Mobile (Flutter, Riverpod) | Web & Backend (Spring Boot)

### CONTACTS
- (icône téléphone) +237 6 54 49 19 41
- (icône téléphone) +237 6 89 57 09 81
- (icône email) cyrilletoumidev@gmail.com (le lien cliquable pointe vers `mailto:cyrilletoumi8@gmail.com`)
- (icône localisation) Bafoussam, Cameroun
- (icône LinkedIn) linkedin.com/in/cyrille-toumi/ (lien : https://www.linkedin.com/in/cyrille-toumi/)
- (icône GitHub) github.com/CyrilleSaga (lien : https://github.com/CyrilleSaga)
- Portfolio : absent

### LANGUES
- Français: Lu et Écris
- Anglais: Notion de base

### PROFIL
"Développeur Mobile spécialisé Flutter/Riverpod, avec plusieurs applications publiées et maintenues sur App Store et Google Play. Autonome sur l'ensemble du cycle mobile : conception d'architecture, intégrations natives iOS/Android, pipelines CI/CD (Fastlane) et gestion des comptes développeur. Complète cette expertise mobile par des compétences backend (Spring Boot) qui me permettent de concevoir des applications de bout en bout."

### FORMATIONS
1. **Licence Academie**
   Université de Dschang, Cameroun | 2018 - 2021
2. **VueJs, SQL, WordPress, Ansible, DevOps**
   Openclassroom, En ligne | 2022 - Jusqu'à present
3. **Flutter, SpringBoot, VueJs**
   Udemy & Youtube | 2022 - Jusqu'à present

Certifications : absent.

### EXPÉRIENCES PROFESSIONNELLES

**1. Développeur Mobile Flutter**
ITCloud Consulting (ITCC), Douala | 2025 - Jusqu'à present
- Développement de DeleevX, application mobile de livraison, avec Flutter et Riverpod pour la gestion d'état. (Flutter & Riverpod)
- Mise en place d'un pipeline CI/CD complet avec Fastlane : publication Android sur Google Play et iOS sur App Store, gestion des certificats via Match et l'App Store Connect API. (Fastlane, CI/CD Mobile)
- Développement de notifications push de type appel entrant pour les demandes de livraison (CallKit/PushKit sur iOS, CallStyle sur Android). (iOS & Android natif)
- Conception d'un système de rémunération des ambassadeurs avec contrôle d'accès PBAC/RBAC, CRON jobs de calcul périodique et codes de parrainage. (Flutter & SpringBoot)

**2. Développement Mobile & Backend**
Makiti SARL, Yaoundé | 2024 - Jusqu'à present
- Application mobile Flutter (Matoa) pour la réservation de tickets de voyage et la gestion locative, avec une activité de prospection terrain intégrée au produit. (Flutter)
- Système de distribution de codes promo gérant la concurrence d'accès (idempotence, verrouillage optimiste) pour éviter les doubles utilisations. (Flutter & SpringBoot)
- API REST pour la gestion des utilisateurs, rôles, réservations et paiements, avec intégration d'un agrégateur (MTN Mobile Money, Orange Money, Stripe). (SpringBoot)
- Déploiement des services sur VPS avec Docker et GitHub Actions. (Docker & Github)

**3. Développement Mobile & Web**
Future Softwares, Yaoundé | 2021 - 2025
- Deux applications mobiles Flutter en production : numérisation de factures et gestion de stock pour un magasin, suivi de régime alimentaire. (Flutter)
- Application web et mobile de transfert d'argent du Canada vers l'Afrique. (Flutter & VueJS)
- Application web de gestion de projets, sites vitrines et E-Commerce pour les clients de l'entreprise. (VueJs & WordPress)
- Automatisation de déploiements sur VPS (création d'utilisateurs, mise en ligne d'openIMIS) avec Ansible et Nginx. (Ansible & Nginx)

**4. Stage en développement Web**
Visibility CAM Sarl, Dschang | Janvier 2020 - Juin 2021
- API RESTful sécurisées avec Spring Boot et Spring Security (JWT, rôles), documentées avec Swagger/OpenAPI. (SpringBoot)
- Collaboration en équipe avec Git/GitLab/GitHub sur un projet structuré en clean code. (Git)

### COMPÉTENCES

*Mobile (Flutter / Dart / Riverpod)*
- Développement d'applications mobiles multiplateformes avec Flutter et Dart, gestion d'état avec Riverpod (providers, notifiers), respect des guidelines Material et Cupertino.
- Intégrations natives iOS/Android : notifications push de type appel entrant (CallKit/PushKit sur iOS, CallStyle sur Android).
- Mise en place de logiques métier avancées côté mobile : contrôle d'accès (PBAC/RBAC), codes de parrainage, systèmes de rémunération.

*CI/CD & Publication mobile*
- Pipelines CI/CD complets avec Fastlane pour Android (Google Play) et iOS (App Store, gestion des certificats via Match et App Store Connect API).
- Publication et maintenance de plusieurs applications sur App Store et Google Play : gestion des comptes développeur, versionning sémantique (tags), déploiement multi-app.
- Anticipation des évolutions de plateforme (conformité API level Android, exigences App Store) pour sécuriser les mises à jour en production.

*Backend / Web (support)*
- Développement d'API REST avec Spring Framework (Spring Boot, Spring Security, JWT), modélisation PostgreSQL/MongoDB.
- Développement d'interfaces web avec Vue.js et de services backend Node.js/AdonisJS.

*DevOps et Infra (support)*
- Conteneurisation avec Docker et pipelines CI/CD avec GitLab CI/CD et GitHub Actions.
- Automatisation de déploiements avec Ansible et configuration de serveurs Nginx.

### PROJETS PERSONNELS

**HomeFinder** (badge : "En production")
"Plateforme immobilière digitale (marché camerounais), projet phare utilisé comme référence pour mes candidatures et mes clients"
- Marketplace de mise en relation entre propriétaires et locataires/acheteurs, avec gestion des annonces et des profils utilisateurs.
- Système de leads qualifiés avec vérification WhatsApp OTP et détection des doublons.
- Fonctionnalités avancées : visites virtuelles 360°, intégration Mobile Money, optimisation réseau pour les conditions de connectivité camerounaises.
- Application mobile Flutter en ligne sur l'App Store et le Google Play Store. "Voir sur le Play Store" (lien : https://play.google.com/store/apps/details?id=dev.codexsoft.homefinder)
- Stack : Flutter (mobile), Vue.js (web), Spring Boot + PostgreSQL (backend), Docker + GitHub Actions CI/CD (déploiement VPS). (Full-Stack)

### CENTRE D'INTÉRÊT
- (icône) Musique
- (icône) Jeux vidéo
- (icône) Films
- (icône) Lecture

### Autres sections
- Photo : absent
- Certifications : absent
- Mobilité / disponibilité / permis de travail pour Maurice : absent
- Références, bénévolat, publications : absent

## 2. Analyse de la forme

### Langue, pages, format
- **Langue** : français (`lang="fr"`). L'offre Accenture est rédigée en anglais.
- **Nombre de pages** : 3 pages A4 une fois imprimé. La source HTML prévoit pourtant une seule page (`.a4-format`, hauteur fixe 297 mm) : le contenu déborde. Les coupures tombent mal. L'expérience ITCC est coupée entre les pages 1 et 2, les Compétences entre les pages 2 et 3, et le dernier quart de la page 3 est vide. Pour environ 5 ans d'expérience, 3 pages, c'est trop. La norme est de 1 à 2 pages.
- **Format** : page HTML. Aucun PDF n'est versionné. Le recruteur reçoit donc un PDF imprimé depuis le navigateur. Si l'impression se fait avec les réglages par défaut de Chrome, la date, le titre "Curriculum vitae" et l'URL locale (`localhost/...`) s'ajoutent en en-tête et en pied de page.

### Lisibilité ATS
- **Texte extractible** : oui. Le PDF contient du vrai texte, pas une image. Mais la qualité dépend du parseur :
  - Avec le premier parseur testé, l'extraction est propre et suit l'ordre de lecture.
  - Avec le second (PDFKit, macOS), des mots sont coupés : "TCHATCHOUA / NG" (le nom de famille), "LA NGUES", "PB AC/RB AC", "CENTRE ... D'INTÉRÊT". La grille de contacts sur 3 colonnes est aussi lue dans le désordre : la ligne "+237 6 54 49 19 41 / Bafoussam, Cameroun / LANGUES" se retrouve mélangée. Un ATS peut donc mal lire le nom et les coordonnées.
- **Icônes** : les icônes de contact et des centres d'intérêt viennent d'une police d'icônes (Material Design Icons). À l'extraction, elles deviennent des caractères illisibles (zone Unicode privée), collés aux numéros de téléphone et à l'email. De plus, aucun libellé texte ("Téléphone", "Email") n'accompagne ces icônes.
- **Colonnes et tableaux** : pas de tableau. La mise en page principale tient sur une colonne, ce qui est bon pour un ATS. Seuls les contacts (grille 3 colonnes) et les langues (2 colonnes) posent problème.
- **Images** : aucune.
- **Polices** : Nunito (Google Fonts), embarquée dans le PDF. Pas de problème.
- **Bandeau de couleur** : le nom et le titre sont dans un bandeau bleu à coins arrondis, aligné à droite. Ce n'est pas bloquant, mais c'est la zone où le nom a été mal découpé.
- **Titres de section** : CONTACTS, LANGUES, PROFIL, FORMATIONS, EXPÉRIENCES PROFESSIONNELLES, COMPÉTENCES, PROJETS PERSONNELS, CENTRE D'INTÉRÊT. Ce sont des intitulés standards, reconnus par les ATS.
- **Sous-titres de compétences** : ils sont en gris, taille 12 px, plus petits que le texte courant. Ils sont peu lisibles à l'impression.
- **Lien email incohérent** : le texte affiche `cyrilletoumidev@gmail.com`, mais le lien cliquable ouvre un email vers `cyrilletoumi8@gmail.com`. Un recruteur qui clique écrit donc à une autre adresse que celle qui est affichée.

### Cohérence des dates
- **Pas de trou** entre 2018 et aujourd'hui.
- **Mois absents** : seul le stage a des mois (Janvier 2020 - Juin 2021). Les autres postes n'ont que des années ("2021 - 2025", "2024 - Jusqu'à present", "2025 - Jusqu'à present").
- **Chevauchements non expliqués** :
  - Le stage (janvier 2020 - juin 2021) se déroule pendant la licence (2018 - 2021) et dure 18 mois, ce qui est long pour un stage. Le type de contrat n'est pas précisé (alternance, temps partiel).
  - En 2025, trois postes sont en cours en même temps : Future Softwares (jusqu'en 2025), Makiti (depuis 2024) et ITCC (depuis 2025).
  - Aujourd'hui, deux postes "Jusqu'à present" sont en cours (Makiti et ITCC).
  
  Le CV ne dit pas s'il s'agit de temps partiel, de freelance ou de mission. Un recruteur se posera la question.
- **Contradiction avec l'autre version du CV** : `src/cv/index.html` indique "2020 - 2021 : Licence en informatique", contre "Licence Academie, 2018 - 2021" dans la version actuelle.

### Fautes d'orthographe, de grammaire et d'usage
1. "Jusqu'à present" (4 fois : deux formations et deux expériences) : il manque l'accent, il faut "présent".
2. "Lu et Écris" : le participe passé est fautif et la majuscule est en trop. Il faudrait "lu et écrit". De plus, l'oral ("parlé") n'est pas mentionné.
3. "Licence Academie" : il manque l'accent ("Académie"). L'intitulé ne correspond pas non plus à un diplôme reconnaissable : la spécialité est absente.
4. "Openclassroom" : le nom officiel est "OpenClassrooms".
5. "Youtube" : le nom officiel est "YouTube".
6. "versionning" : l'orthographe correcte est "versioning".
7. "Français:" et "Anglais:" : en typographie française, il faut une espace avant les deux-points.
8. "CENTRE D'INTÉRÊT" : il en liste quatre, il faut donc le pluriel "CENTRES D'INTÉRÊT".
9. "E-Commerce" : la majuscule est en trop au milieu d'une phrase ("e-commerce").
10. "CRON jobs" : anglicisme ("tâches planifiées (cron)").
11. **Noms de technologies écrits de plusieurs façons** :
    - "VueJs", "VueJS" et "Vue.js"
    - "SpringBoot" et "Spring Boot"
    - "Github" et "GitHub"
    
    Un ATS qui cherche "Spring Boot" peut ne pas compter les occurrences de "SpringBoot".
12. "Développement Mobile & Backend" et "Développement Mobile & Web" sont donnés comme intitulés de poste, alors que ce sont des activités et non des titres.
13. Plusieurs lignes de profil et de compétences utilisent la première personne implicite ("qui me permettent", "mes candidatures et mes clients") alors que le reste du CV est impersonnel. Le style n'est pas homogène.

## 3. Analyse du fond

### Tâches ou résultats mesurables ?
Aucune puce ne contient de résultat chiffré. Le seul nombre du CV est "Deux applications". Il manque :
- le nombre d'utilisateurs, de téléchargements ou de transactions ;
- les gains de temps ou de performance ;
- la taille d'équipe, les délais, le taux de disponibilité.

La plupart des puces décrivent un livrable ("Application...", "API REST pour...") sans dire quel était le rôle exact ni ce qui a changé grâce à ce travail.

**Puces les plus vagues** :
- "Développement de DeleevX, application mobile de livraison, avec Flutter et Riverpod pour la gestion d'état." Tâche pure, sans périmètre ni résultat.
- "Application mobile Flutter (Matoa) pour la réservation de tickets de voyage et la gestion locative, avec une activité de prospection terrain intégrée au produit." Le sens de "prospection terrain intégrée au produit" n'est pas clair, et le rôle du candidat n'est pas dit.
- "Déploiement des services sur VPS avec Docker et GitHub Actions." Tâche sans contexte : combien de services, quelle fréquence de déploiement, quel gain.
- "Deux applications mobiles Flutter en production : numérisation de factures et gestion de stock pour un magasin, suivi de régime alimentaire." Aucun impact.
- "Application web et mobile de transfert d'argent du Canada vers l'Afrique." Ni rôle, ni stack backend, ni volume.
- "Application web de gestion de projets, sites vitrines et E-Commerce pour les clients de l'entreprise." Fourre-tout, sans quantité ni rôle.
- "Collaboration en équipe avec Git/GitLab/GitHub sur un projet structuré en clean code." Formule creuse qui ne décrit rien de vérifiable.
- HomeFinder, "Marketplace de mise en relation..." Aucun chiffre d'usage, alors que le projet est présenté comme "En production" et "projet phare".
- HomeFinder, "optimisation réseau pour les conditions de connectivité camerounaises." Ni technique ni résultat.

**Puces les plus solides**, qu'il reste à chiffrer :
- les codes promo (idempotence, verrouillage optimiste) ;
- l'API REST de paiements multi-agrégateurs ;
- les API Spring Security/JWT documentées Swagger ;
- le pipeline Fastlane.

### Le positionnement "Full-Stack Java" est-il clair dès le haut du CV ?
Non. C'est le principal problème du CV.
- **Titre** : "Développeur Mobile (Flutter, Riverpod) | Web & Backend (Spring Boot)". Le mobile passe en premier.
- **Profil** : "Développeur Mobile spécialisé Flutter/Riverpod". Le backend y est présenté comme un complément.
- **Compétences** : le backend est explicitement étiqueté "Backend / Web (support)" et le DevOps "DevOps et Infra (support)". Le CV dit lui-même que Java/Spring est une compétence secondaire.
- **Mot "Java"** : il n'apparaît nulle part dans le CV. Un ATS ou un recruteur qui cherche "Java" ne le trouvera pas, et seul "Spring Boot" laisse deviner du Java.
- **Ordre des puces** : la première expérience (ITCC) est titrée "Développeur Mobile Flutter" et compte 3 puces sur 4 orientées mobile.
- **Historique** : le dernier commit du dépôt s'intitule "Réoriente le CV vers un profil Développeur Mobile". La version actuelle a donc été optimisée dans la direction opposée au poste visé.

### Ce qui est sous-exploité ou absent
- **Tests** : absent. Aucune mention de tests unitaires, JUnit, Mockito, tests d'intégration ou couverture. C'est une responsabilité explicite de l'offre.
- **Persistance Java** : absent. Le CV ne mentionne ni JPA, ni Hibernate, ni Spring Data. "Modélisation PostgreSQL/MongoDB" et "verrouillage optimiste" laissent penser à une pratique de JPA, mais ce n'est pas écrit.
- **Spring MVC** : absent en toutes lettres (seuls Spring Boot et Spring Security sont cités).
- **Méthode agile** (Scrum, Kanban, sprints) : absent.
- **Revue de code** : absent.
- **Cloud** (AWS, GCP, Azure) : absent. Le déploiement est uniquement sur VPS.
- **DevOps et CI/CD** : présents mais sous-exploités. Côté mobile, ils sont détaillés (Fastlane). Côté backend, ils tiennent en une ligne ("Docker et GitHub Actions"). Jenkins est absent.
- **Architecture** : sous-exploitée. "Conception d'architecture" n'est cité que pour le mobile. Il n'y a rien sur l'architecture backend (couches, microservices ou monolithe, design patterns).
- **Outils d'IA générative** (Copilot, ChatGPT, Claude...) : absent. L'offre en parle explicitement.
- **Sécurité** : partielle. Spring Security, JWT et RBAC/PBAC sont cités, mais pas les pratiques de code sécurisé (OWASP).
- **Performance** : partielle. Le verrouillage optimiste et l'"optimisation réseau" sont cités, mais aucun travail de performance backend mesuré.
- **Documentation technique** : partielle (Swagger/OpenAPI seulement).
- **Front-end** : Vue.js est présent mais dispersé. Angular et React sont absents.
- **SQL** : n'apparaît que dans l'intitulé d'une formation en ligne.
- **Version de Java** : absent.

### Incohérences entre titre, expérience et compétences
- Le titre et le profil placent le mobile en premier, alors que le meilleur matériau pour ce poste est backend. Cela concerne :
  - l'API REST de paiements chez Makiti ;
  - les codes promo et la concurrence ;
  - le stage Spring Security ;
  - le backend Spring Boot de HomeFinder.
- "Node.js/AdonisJS" et "MongoDB" sont dans les compétences, mais n'apparaissent dans aucune expérience ni aucun projet.
- "Mise en place de logiques métier avancées côté mobile : contrôle d'accès (PBAC/RBAC)" : un recruteur technique tiquera, car le contrôle d'accès se fait normalement côté serveur. Dans l'expérience correspondante, le travail est d'ailleurs étiqueté "(Flutter & SpringBoot)".
- La formation "Flutter, SpringBoot, VueJs" date de "2022 - Jusqu'à present", alors que des applications Flutter en production sont annoncées chez Future Softwares dès 2021.
- HomeFinder est classé en "Projets Personnels", mais il est décrit comme "utilisé comme référence pour mes candidatures et mes clients". On ne sait pas s'il s'agit d'un projet personnel ou commercial.
- HomeFinder est annoncé "en ligne sur l'App Store et le Google Play Store", mais seul le lien Play Store est fourni.
- Les mêmes réalisations sont répétées entre Expériences et Compétences :
  - Fastlane, Match et App Store Connect API (2 fois) ;
  - CallKit/PushKit/CallStyle (2 fois) ;
  - PBAC/RBAC, parrainage et rémunération (2 fois).
  
  La section Compétences reprend les expériences au lieu de lister des compétences.
- "Formations" mélange un diplôme et des cours en ligne non certifiants, dont les intitulés sont des listes de technologies et pas des noms de cours ou de certificats.

## 4. Correspondance avec le poste

Offre utilisée : "Full - Stack Java Development", Accenture Technology Mauritius, Ebene (voir section 0).

| Exigence de l'offre | Présente dans le CV | Où elle apparaît |
|---|---|---|
| Développement Java avec le framework Spring | Partiel | Spring Boot (Makiti, ITCC, stage Visibility, HomeFinder, Compétences). Le mot "Java" est absent. |
| Applications robustes et évolutives ("scalable") avec Spring | Partiel | Codes promo avec concurrence (Makiti), paiements (Makiti). Rien sur la montée en charge. |
| Bonnes pratiques, qualité, performance, maintenabilité du code | Partiel | "clean code" (stage), "idempotence, verrouillage optimiste" (Makiti). |
| Spring Boot | Oui | Makiti, ITCC, stage, Compétences, HomeFinder, Profil |
| Spring MVC | Non | absent |
| Spring Data | Non | absent |
| Spring Security | Oui | Stage Visibility, Compétences |
| Design patterns, gestion des dépendances (injection) | Non | absent |
| Schémas de base de données et requêtes avec Hibernate ou JPA | Partiel | "modélisation PostgreSQL/MongoDB" (Compétences), PostgreSQL (HomeFinder). Hibernate et JPA absents. |
| API RESTful | Oui | Makiti, stage Visibility, Compétences |
| Tests unitaires avec JUnit ou équivalent | Non | absent |
| Collaboration avec la QA, correction de défauts | Non | absent |
| Revues de code, standards de code | Non | absent ("clean code" seulement) |
| Collaboration avec des équipes pluridisciplinaires (dev, QA, design, produit) | Partiel | "Collaboration en équipe avec Git/GitLab/GitHub" (stage) |
| Accompagnement de profils juniors (niveau Analyst) | Non | absent |
| Optimisation des performances Java | Non | absent (seule l'"optimisation réseau" est citée, côté mobile, pour HomeFinder) |
| Code sécurisé, standards de sécurité | Partiel | Spring Security, JWT, rôles, PBAC/RBAC |
| Documentation technique (spécifications, documentation système) | Partiel | Swagger/OpenAPI (stage) |
| Veille et amélioration continue | Partiel | Formations en ligne "2022 - Jusqu'à present" |
| Usage d'outils d'IA générative (code, debug, documentation) | Non | absent |
| Front-end (Angular, React, Vue.js), un plus | Partiel | Vue.js (Future Softwares, Compétences, HomeFinder). Angular et React absents. |
| DevOps et CI/CD (ex. Jenkins) | Partiel | Docker, GitHub Actions, GitLab CI/CD, Ansible, Nginx, Fastlane. Jenkins absent. |
| Cloud (AWS, Google Cloud Platform), un plus | Non | absent (VPS uniquement) |
| Méthodes agiles | Non | absent |
| Licence ou Bachelor en informatique, génie logiciel, SI ou équivalent | Partiel | "Licence Academie, Université de Dschang" : la spécialité n'est pas indiquée. |
| Anglais (offre rédigée en anglais, entreprise internationale) | Partiel | "Anglais: Notion de base" |
| Poste sur site à Ebene, Maurice | Non | Le CV indique "Bafoussam, Cameroun". Mobilité ou relocalisation : absent. |

### Mots-clés de l'offre absents du CV
- Langage : Java
- Écosystème Spring : Spring MVC, Spring Data, Spring framework (seul "Spring Framework" apparaît, une fois, dans Compétences)
- Persistance : Hibernate, JPA
- Tests et qualité : JUnit, unit tests / tests unitaires, QA, defects, code reviews / revues de code, coding standards
- Conception : design patterns, dependency management / injection de dépendances, scalable, maintainable
- Sécurité : secure coding
- Performance : performance optimization
- Documentation : technical documentation, design specifications
- Outils et plateformes : Jenkins, Cloud, AWS, Google Cloud Platform (GCP)
- Front-end : Angular, React
- Méthode et travail en équipe : Agile / agilité, cross-functional teams, mentoring
- IA : generative AI / IA générative
- Formation : Bachelor's degree, computer science / informatique, software engineering

## 5. Points forts et points faibles

### 5 points forts (classés par impact pour un recruteur Accenture)
1. **Expérience réelle de Spring Boot et Spring Security en contexte professionnel.** Elle couvre des API REST sécurisées JWT et rôles documentées en Swagger, et une API de gestion des utilisateurs, rôles, réservations et paiements. C'est le cœur de l'offre.
2. **Préoccupations backend matures pour le niveau visé.** Idempotence, verrouillage optimiste contre les doubles utilisations, intégration de plusieurs moyens de paiement (MTN MoMo, Orange Money, Stripe), PBAC/RBAC, tâches planifiées. Ces sujets se défendent bien en entretien technique.
3. **Capacité à livrer de bout en bout jusqu'en production**, avec Docker, GitHub Actions, GitLab CI/CD, Ansible et Nginx. Cela répond au critère "DevOps et CI/CD".
4. **Front-end Vue.js**, cité explicitement comme un plus dans l'offre, ce qui permet de défendre le "Full-Stack".
5. **Preuves vérifiables** : application HomeFinder en production avec lien Play Store, stack Spring Boot, PostgreSQL et Vue.js, et lien GitHub fourni.

### 5 points faibles (classés par impact pour un recruteur Accenture)
1. **Mauvais positionnement.** Le titre, le profil et la première expérience présentent un développeur mobile Flutter, le backend Java est qualifié de "(support)" et le mot "Java" n'apparaît jamais. Pour un poste "Java Full Stack", c'est éliminatoire à l'ATS comme à la lecture rapide.
2. **Absence des fondamentaux attendus d'un développeur Java en ESN** : JUnit et tests, JPA/Hibernate, Spring MVC/Data, revue de code, Agile. Ce sont précisément les responsabilités listées dans l'offre.
3. **Aucune réalisation chiffrée.** Il est impossible de mesurer la taille des projets, l'impact ou le niveau de responsabilité.
4. **Barrière linguistique et géographique non traitée.** L'anglais est en "Notion de base" et le CV est rédigé en français pour une offre en anglais. Le poste est sur site à Ebene, mais aucune mention de mobilité vers Maurice n'apparaît.
5. **Forme qui nuit à la crédibilité** :
   - 3 pages avec des coupures mal placées ;
   - des redondances entre Expériences et Compétences ;
   - des fautes ("present", "Lu et Écris", "Academie") ;
   - des noms de technologies incohérents ;
   - trois postes simultanés sans explication ;
   - un lien email qui pointe vers une autre adresse que celle affichée.

## 6. Recommandations priorisées

1. **Repositionner le titre et le profil sur "Développeur Full-Stack Java".**
   - *Problème* : le titre et le profil annoncent un développeur mobile.
   - *Pourquoi* : le recruteur et l'ATS décident en quelques secondes à partir du haut du CV, et c'est aussi ce qui a pu jouer lors du premier refus.
   - *Correction attendue* : titre centré sur Java / Spring Boot / Vue.js. Profil de 3 à 4 lignes qui met en avant le backend Java, l'API REST, la sécurité, la base de données et le déploiement, avec le mobile cité en dernier comme atout.
2. **Faire apparaître explicitement "Java" et l'écosystème Spring réellement utilisé.**
   - *Problème* : le mot "Java" est absent du CV.
   - *Pourquoi* : c'est le premier mot-clé filtré par l'ATS.
   - *Correction attendue* :
     - indiquer la version de Java utilisée ;
     - nommer les modules Spring effectivement maîtrisés (MVC, Data JPA, Security), ainsi que Hibernate s'il a été utilisé ;
     - harmoniser l'écriture "Spring Boot".
     
     Ne rien ajouter qui n'a pas été pratiqué.
3. **Supprimer les étiquettes "(support)" et réordonner les compétences.**
   - *Problème* : le CV présente lui-même le backend comme secondaire.
   - *Pourquoi* : cela contredit directement la candidature.
   - *Correction attendue* : section Compétences sous forme de liste de mots-clés par catégorie, dans cet ordre :
     1. Backend Java ;
     2. Base de données ;
     3. Front-end ;
     4. Tests et qualité ;
     5. DevOps/CI-CD ;
     6. Mobile.
     
     Ne pas répéter les phrases des expériences.
4. **Réécrire les expériences en plaçant le backend en tête.**
   - *Problème* : les puces mobiles (CallKit, Fastlane, Riverpod) passent avant le travail Spring Boot.
   - *Pourquoi* : le recruteur lit les 1 à 2 premières puces de chaque poste.
   - *Correction attendue* :
     - Makiti et ITCC : commencer par l'API, la concurrence, les paiements, la sécurité et le déploiement ;
     - réduire les détails natifs iOS/Android à une seule puce ;
     - pour ITCC, préciser la part backend Spring Boot si elle existe ;
     - remplacer "Développement Mobile & Backend" par un vrai intitulé de poste.
5. **Ajouter les pratiques d'ingénierie attendues, uniquement si elles sont réelles** : tests unitaires et d'intégration (JUnit, Mockito), revues de code (merge requests), méthode agile (sprints, Jira), documentation, usage d'outils d'IA générative dans le développement.
   - *Pourquoi* : ce sont des responsabilités explicites de l'offre, et leur absence fait penser à un profil "freelance seul".
   - *Correction attendue* : une mention concrète par poste concerné. Si une pratique n'a jamais été utilisée, ne pas l'inventer. Dans ce cas, envisager une formation ou un projet GitHub de démonstration (tests JUnit, JPA) avant l'envoi.
6. **Quantifier les réalisations.**
   - *Problème* : aucune donnée chiffrée.
   - *Pourquoi* : sans chiffres, les puces ne prouvent rien.
   - *Correction attendue* : pour chaque puce importante, ajouter une donnée réelle : utilisateurs, transactions, nombre d'endpoints ou de services, temps de déploiement avant et après, taille d'équipe, nombre d'apps publiées.
7. **Traiter la langue et la mobilité.**
   - *Problème* : "Anglais: Notion de base", CV en français, localisation au Cameroun pour un poste sur site à Maurice.
   - *Pourquoi* : Accenture travaille avec des clients internationaux et l'offre est en anglais. Un recruteur peut écarter le profil par crainte d'une relocalisation incertaine.
   - *Correction attendue* :
     - indiquer le niveau d'anglais réel avec une échelle standard (CECR) et toute démarche en cours ;
     - mentionner la disponibilité et la mobilité vers Maurice ;
     - demander au recruteur s'il attend une version anglaise et, si oui, la préparer.
8. **Clarifier les dates.**
   - *Problème* : mois manquants, trois postes simultanés en 2025, deux postes actuels, stage de 18 mois pendant la licence.
   - *Pourquoi* : les chevauchements non expliqués créent un doute sur la fiabilité du CV.
   - *Correction attendue* :
     - mois de début et de fin pour chaque poste ;
     - type de contrat (CDI, freelance, temps partiel, mission, alternance) ;
     - date exacte de fin chez Future Softwares.
9. **Préciser la formation.**
   - *Problème* : "Licence Academie" ne dit ni la spécialité ni le diplôme exact.
   - *Pourquoi* : l'offre demande un diplôme en informatique, génie logiciel, systèmes d'information ou équivalent.
   - *Correction attendue* :
     - indiquer l'intitulé officiel du diplôme et sa spécialité, en vérifiant la contradiction avec "Licence en informatique 2020 - 2021" de l'ancienne version ;
     - transformer les formations en ligne en certificats nommés, ou les regrouper sur une ligne "Formation continue" ;
     - ajouter une section Certifications si un certificat existe.
10. **Corriger la forme pour l'ATS.**
    - *Problèmes* :
      - 3 pages ;
      - icônes-polices illisibles à l'extraction ;
      - grille de contacts sur 3 colonnes ;
      - coupures de mots dans le nom ;
      - lien email incohérent.
    - *Pourquoi* : un nom ou un email mal lu peut empêcher l'ATS de créer la fiche candidat.
    - *Correction attendue* :
      - 2 pages maximum, sans coupure au milieu d'une expérience ;
      - contacts sur une ou deux lignes en texte simple avec libellés ;
      - icônes supprimées, ou doublées d'un libellé ;
      - lien `mailto` aligné sur l'adresse affichée ;
      - PDF généré sans en-tête ni pied de page du navigateur, avec un nom de fichier explicite.
11. **Corriger toutes les fautes et harmoniser les noms de technologies.** La liste figure en section 2.
    - *Pourquoi* : chez une ESN comme Accenture, la rigueur rédactionnelle compte, car elle sert de signal pour la qualité du travail client.
    - *Correction attendue* : relecture complète et une seule graphie par technologie (Spring Boot, Vue.js, GitHub, OpenClassrooms, YouTube).
12. **Mettre en valeur HomeFinder comme preuve full-stack.**
    - *Problème* : le projet est en fin de CV, son statut (personnel ou client) est ambigu et le lien App Store manque.
    - *Pourquoi* : c'est la meilleure démonstration Spring Boot, PostgreSQL, Vue.js et CI/CD.
    - *Correction attendue* :
      - clarifier le statut ;
      - décrire l'architecture backend en premier ;
      - ajouter un lien de dépôt public ou de démo web s'il existe ;
      - ajouter le lien App Store ou retirer la mention.
13. **Retirer ou réduire les éléments sans valeur pour ce poste.**
    - *Problèmes* : la section "Centre d'intérêt" (musique, jeux vidéo, films, lecture), les redondances mobiles, les compétences sans preuve (Node.js/AdonisJS, MongoDB) et WordPress.
    - *Pourquoi* : ces éléments diluent le message Java et prennent de la place.
    - *Correction attendue* : supprimer ces éléments, ou les garder uniquement si une expérience les appuie.

## 7. Note globale

| Critère | Note | Justification |
|---|---|---|
| Lisibilité ATS | 5/10 | Le texte est extractible et la mise en page est surtout sur une colonne, mais les icônes-polices, la grille de contacts, les mots coupés dans le nom selon le parseur et les 3 pages dégradent la lecture automatique. |
| Clarté du positionnement | 2/10 | Le CV se présente explicitement comme celui d'un développeur mobile, qualifie le backend de "(support)" et ne contient jamais le mot "Java". |
| Impact des réalisations | 3/10 | Les sujets techniques sont intéressants (concurrence, paiements, sécurité), mais aucune puce n'est chiffrée et la plupart décrivent des livrables sans rôle ni résultat. |
| Adéquation au poste | 4/10 | Spring Boot, Spring Security, REST, Vue.js, Docker et CI/CD sont présents, mais Java, JPA/Hibernate, les tests JUnit, l'Agile, la revue de code, le cloud et l'IA générative, qui sont au cœur de l'offre, sont absents. |
