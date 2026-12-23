---
title: Politique de confidentialité — Captain Sugar
---

# Politique de confidentialité de Captain Sugar

*Dernière mise à jour : 23 décembre 2026*

Captain Sugar est une application mobile d'aide au suivi de l'insuline pour les personnes diabétiques. Elle calcule une proposition de dose à partir de ce que vous mangez et de vos glycémies. Cette page explique quelles données l'application utilise, pourquoi, avec qui elles sont partagées, combien de temps elles sont gardées et comment exercer vos droits.

> **Version de test.** Captain Sugar est actuellement en phase de test, distribuée à un nombre restreint de testeurs (TestFlight sur iPhone, test fermé sur Android). Elle n'est pas commercialisée et n'est pas un dispositif médical certifié. Les doses proposées ne remplacent jamais l'avis de votre médecin.

## 1. Qui est responsable de vos données

Le responsable du traitement est :

- **Rida MESSAOUDENE**, entrepreneur individuel (micro-entreprise)
- SIREN : 823 057 377
- Adresse : 16 rue Martin, 34200 Sète, France
- Contact pour toute question sur vos données : **tech@saidokuesuto.fr**

## 2. Les données que nous utilisons

### 2.1 Votre compte
- Adresse e-mail, nom affiché, mot de passe (jamais stocké en clair : seule une empreinte chiffrée est conservée), date de vérification de l'adresse e-mail.
- Jetons de connexion, pour rester connecté sur votre téléphone.

### 2.2 Vos réglages
Ratio insuline/glucides, sensibilité à l'insuline (ISF), glycémie cible, unité de glycémie, déduction des fibres, activation du rappel de glycémie à 1 h.

### 2.3 Vos données de santé
- **Injections** : dose, date et heure, glycémie avant le repas, glucides nets du repas, activité déclarée (normal, sport léger, sport intense, maladie ou stress).
- **Glycémies après le repas**, saisies à 1 h et à 2 h.
- **Sensibilité à l'insuline apprise** (ISF adaptatif), calculée à partir de vos injections et de vos glycémies.

### 2.4 Vos repas
Aliments, portions, valeurs nutritionnelles, noms de plats que vous saisissez, historique des repas et favoris.

### 2.5 Les photos de repas
Quand vous utilisez l'analyse par photo, la photo est envoyée à notre serveur, puis au service d'intelligence artificielle Google Gemini pour reconnaître le plat et estimer ses valeurs nutritionnelles.
- Avant l'envoi à Google, les **métadonnées de la photo sont retirées** (position GPS, date, modèle du téléphone).
- **Nous ne conservons pas la photo.** Nous conservons seulement le résultat de l'analyse (nom du plat, portion estimée, valeurs nutritionnelles) et les corrections que vous y apportez.

### 2.6 Apple Santé et Health Connect (fonction facultative)
Si vous l'activez depuis votre profil, Captain Sugar lit certaines données de l'app Santé de votre téléphone (Apple Santé sur iPhone, Health Connect sur Android) pour vous **suggérer** un état avant un repas (activité récente, nuit courte, stress, maladie).

- **La suggestion** peut indiquer l'état qui semble correspondre à vos données (par exemple « Sport léger » ou « Maladie / Stress »). Elle peut être fausse. Elle ne coche rien : la dose proposée ne change que si vous choisissez vous-même un état. Aucun calcul de dose ne lit vos données Santé.

- **Données lues** : séances de sport, énergie active, pas, sommeil, fréquence cardiaque au repos, variabilité cardiaque, fréquence respiratoire, température pendant le sommeil, et sur iPhone l'état d'esprit que vous avez noté dans Santé. Seulement sur les 6 dernières heures, la nuit précédente et les 15 derniers jours au plus.
- **Sur votre téléphone** : ces données sont lues et résumées sur le téléphone, au moment où vous saisissez un repas. Les mesures détaillées ne quittent jamais votre téléphone et ne sont pas conservées par l'application.
- **Envoyé à notre serveur** : pour chaque repas ayant mené à une injection, un **résumé** (par exemple : minutes de sport sur les 6 dernières heures, durée de sommeil, écart de fréquence cardiaque au repos par rapport à votre moyenne, type d'appareil d'origine comme « Apple Watch »), ainsi que la version des règles de suggestion utilisées. Ce résumé sert à vérifier, dans le temps, si ces informations et les suggestions qui en découlent aident vraiment à anticiper votre glycémie.
- **Ce que nous ne faisons jamais** : écrire dans l'app Santé, lire ces données en arrière-plan, les utiliser pour de la publicité ou du marketing, les vendre, les partager avec un tiers pour une autre raison que le fonctionnement de l'application, ou les stocker dans iCloud.
- **Évolution de la fonction** : si son fonctionnement change, l'application vous demande d'accepter à nouveau avant de lire vos données. Tant que vous n'avez pas accepté, plus rien n'est lu ; les résumés déjà préparés avant le changement, qui attendent encore une connexion, sont envoyés.
- **Arrêter** : vous pouvez désactiver cette fonction à tout moment depuis votre profil, et retirer l'autorisation dans les réglages de votre téléphone. Vous pouvez aussi demander la suppression des résumés déjà envoyés, depuis l'application.

### 2.7 La glycémie de votre capteur FreeStyle Libre (fonction facultative)
Si vous l'activez depuis votre profil, Captain Sugar lit la dernière glycémie de votre capteur FreeStyle Libre depuis un **compte de suivi LibreLinkUp** que vous connectez. LibreLinkUp est un service d'Abbott. Captain Sugar n'est pas affilié à Abbott.

- **Fonctionnement** : l'application interroge LibreLinkUp directement depuis votre téléphone, seulement quand elle est ouverte (environ une fois par minute), jamais en arrière-plan.
- **Affichage et dose** : la glycémie du capteur s'affiche dans l'application. Elle n'entre dans le calcul d'une dose **que si vous touchez « Utiliser »** sur un écran de repas, et ce bouton n'est proposé que si la mesure date de 15 minutes au plus et que votre glycémie ne varie pas vite. Captain Sugar ne déclenche aucune alarme : votre app Libre reste la référence.
- **Sur votre téléphone** : seul le **jeton de connexion** à LibreLinkUp est gardé, dans le trousseau sécurisé du téléphone, avec l'identifiant technique et la région de connexion nécessaires aux appels. **Votre mot de passe LibreLinkUp n'est jamais enregistré** : il ne sert qu'au moment de la connexion. Les mesures qui n'ont pas encore été envoyées à notre serveur sont gardées chiffrées, 48 heures au plus.
- **Envoyé à notre serveur** : les mesures lues (valeur, heure de la mesure, tendance) ; et, quand vous confirmez une injection, la mesure affichée à ce moment, avec son ancienneté, liée à cette injection. Seules les mesures postérieures à votre accord, et à votre dernière suppression, sont envoyées. Les lectures hors de la plage du capteur ne sont pas envoyées. Aucun identifiant LibreLinkUp, jeton ni mot de passe n'est envoyé à notre serveur.
- **Usage au serveur** : le serveur ne se sert de ces mesures pour aucun calcul. Elles sont conservées pour vérifier, dans le temps, si la glycémie du capteur aide à anticiper votre glycémie et à améliorer l'application pour vous.
- **Ce que nous ne faisons jamais** : lire votre glycémie en arrière-plan, l'utiliser pour de la publicité ou du marketing, la vendre, la partager avec un tiers pour une autre raison que le fonctionnement de l'application.
- **Arrêter** : depuis votre profil, vous pouvez déconnecter votre compte LibreLinkUp (le jeton est effacé du téléphone et plus rien n'est lu) et **supprimer vos mesures** du serveur, définitivement. Vous pouvez aussi retirer le partage depuis votre app Libre.

### 2.8 Les rappels
Les rappels de glycémie après une injection sont des notifications programmées **sur votre téléphone**. Aucun service de notification externe n'est utilisé.

### 2.9 Les données techniques
Notre serveur garde des journaux techniques pour détecter et corriger les pannes : méthode et adresse de la requête (sans paramètres), code de réponse, identifiant de requête, type d'erreur. Ces journaux ne contiennent ni vos valeurs de santé, ni votre adresse IP, ni le contenu de vos repas.

Avant le 27 novembre 2026, certaines erreurs du serveur ont pu y inscrire des valeurs (dose, glycémie, nom d'aliment) ou une adresse IP. Ces anciens journaux sont supprimés automatiquement par notre hébergeur au plus tard 90 jours après leur écriture ; ils ne peuvent pas être supprimés plus tôt.

**Aucun outil de mesure d'audience, de publicité ou de pistage** n'est intégré à l'application.

## 3. Pourquoi nous utilisons ces données

| Finalité | Données | Base légale |
|---|---|---|
| Créer et gérer votre compte, vous connecter, réinitialiser votre mot de passe | Compte | Exécution du service que vous avez demandé |
| Calculer une proposition de dose, apprendre votre sensibilité à l'insuline, vous rappeler de mesurer votre glycémie | Réglages, données de santé, repas | Votre **consentement explicite** au traitement de vos données de santé (article 9.2.a du RGPD), recueilli à la création du compte et dans l'écran d'information de la version de test |
| Analyser une photo de repas | Photo (non conservée), résultat de l'analyse | Votre consentement explicite, à chaque analyse que vous lancez |
| Suggérer un état avant un repas et en mesurer l'utilité | Données Apple Santé ou Health Connect, résumés par repas | Votre consentement explicite, recueilli à l'activation de la fonction, et retirable à tout moment |
| Afficher la glycémie de votre capteur, la reprendre dans le calcul d'une dose quand vous le demandez, et en mesurer l'utilité | Glycémies du capteur, mesure liée à une injection | Votre consentement explicite, recueilli à l'activation de la fonction, et retirable à tout moment |
| Assurer la sécurité et le bon fonctionnement du service | Données techniques | Notre intérêt légitime à fournir un service fiable et sûr |

Vos données servent uniquement au fonctionnement de votre propre compte. Elles ne sont pas utilisées pour entraîner ou améliorer un modèle de calcul destiné à d'autres utilisateurs. Si cela devait changer, cette page serait mise à jour et votre consentement séparé vous serait demandé avant toute utilisation ; sans ce consentement, vos données ne seraient pas utilisées.

## 4. Qui reçoit vos données

Nous ne vendons ni ne louons vos données. Elles ne sont transmises qu'aux prestataires techniques nécessaires au service, qui agissent pour notre compte :

| Prestataire | Rôle | Données concernées | Localisation |
|---|---|---|---|
| Railway | Hébergement du serveur, de la base de données et des journaux techniques | Toutes les données stockées sur le serveur | Serveur et base de données : Amsterdam (Pays-Bas, Union européenne) ; journaux techniques : États-Unis |
| Google (Gemini API) | Analyse des photos de repas, en tant que sous-traitant | La photo, sans métadonnées | Pays où Google dispose d'installations. Google n'utilise pas les photos envoyées ni les réponses pour améliorer ses produits ; il les conserve pour une durée limitée afin de détecter les abus |
| Resend | Envoi des e-mails (vérification de l'adresse, réinitialisation du mot de passe) | Votre adresse e-mail | États-Unis |
| Apple, Google | Distribution de l'application de test (TestFlight, Google Play) ; Apple Santé et Health Connect restent sur votre téléphone | Selon leurs propres politiques | — |
| Open Food Facts | Base de données ouverte des produits alimentaires, interrogée directement depuis votre téléphone quand vous scannez un produit | Le code-barres ; comme tout site web, Open Food Facts reçoit aussi l'adresse IP de votre connexion | France |

**Abbott (LibreLinkUp)** n'est pas un prestataire de Captain Sugar : c'est le service auprès duquel vous avez votre compte de suivi. Si vous connectez ce compte, votre téléphone envoie à LibreLinkUp votre adresse e-mail et votre mot de passe LibreLinkUp au moment de la connexion, puis le jeton de connexion à chaque lecture ; comme tout service en ligne, LibreLinkUp reçoit aussi l'adresse IP de votre connexion. Captain Sugar ne transmet à Abbott aucune autre donnée. Abbott traite ces données selon sa propre politique de confidentialité, dans la région de votre compte LibreLinkUp.

**Transferts hors de l'Union européenne.** Vos données sont hébergées dans l'Union européenne. Certaines sont toutefois traitées aux États-Unis : les journaux techniques (Railway), votre adresse e-mail pour l'envoi des messages (Resend) et les photos analysées (Google). Ces transferts sont encadrés par les clauses contractuelles types de la Commission européenne, prévues dans le contrat de traitement de chaque prestataire, et, pour les entreprises certifiées comme Resend, par le cadre de protection des données UE–États-Unis.

## 5. Combien de temps nous gardons vos données

- **Compte et données associées** : tant que votre compte existe.
- **Suppression du compte** : depuis l'application, elle efface immédiatement et définitivement votre compte et toutes les données qui y sont liées sur notre serveur (réglages, injections, glycémies, repas, favoris, analyses de photos, résumés santé, glycémies du capteur).
- **Injection annulée** : effacée définitivement 30 jours après son annulation.
- **Résumés santé sans injection correspondante** : effacés après la même durée.
- **Glycémies du capteur** (mesures et mesures liées à une injection) : effacées automatiquement 180 jours après la mesure. Vous pouvez les supprimer plus tôt depuis votre profil. Déconnecter votre compte LibreLinkUp ne les efface pas du serveur.
- **Connexion** : un jeton de connexion expire après 14 jours sans utilisation.
- **Journaux techniques** : supprimés automatiquement par notre hébergeur au plus tard 90 jours après leur écriture.
- **Sur votre téléphone** : les données gardées pour fonctionner hors ligne sont chiffrées et exclues des sauvegardes iCloud et Android.
  - **À la déconnexion**, l'application efface de votre téléphone toutes les données de votre compte : réglages, injections, glycémies, repas, historique, favoris, envois encore en attente (ceux qui n'ont pas pu partir sont perdus, l'application vous les signale avant), jeton LibreLinkUp et mesures du capteur en attente, données d'une ancienne version de l'application, photos de repas, images en cache et rappels programmés. Il ne reste que quelques préférences de l'application, sans donnée de santé (par exemple, le fait d'avoir lu l'écran d'information ou les nouveautés, ou d'avoir accepté une fonction facultative).
  - **Les photos de repas** sont supprimées du téléphone dès la fin de leur analyse, ou, si vous les avez ajoutées à un repas, quand ce repas est vidé ou enregistré, et dans tous les cas à la déconnexion.
  - **Si votre session expire** sans que vous vous soyez déconnecté, vos données restent chiffrées sur le téléphone pendant 30 jours pour vous permettre de reprendre, puis sont effacées au lancement suivant de l'application. Elles sont effacées immédiatement si un autre compte se connecte sur le téléphone. Le jeton LibreLinkUp et les mesures du capteur en attente, eux, sont effacés dès l'expiration de la session.
  - **À la suppression de votre compte**, le téléphone est effacé comme à la déconnexion.
  - **À la désinstallation**, le système efface les données de l'application.

## 6. Comment vos données sont protégées

- Échanges entre l'application et le serveur chiffrés (HTTPS), comme ceux entre l'application et LibreLinkUp.
- Données conservées sur le téléphone chiffrées (AES-256), avec une clé stockée dans le trousseau sécurisé du téléphone.
- Jeton LibreLinkUp gardé dans le trousseau sécurisé du téléphone ; mot de passe LibreLinkUp jamais enregistré.
- Mots de passe jamais stockés en clair.
- Métadonnées retirées des photos avant leur analyse.
- Journaux techniques sans valeurs de santé ni adresse IP.

## 7. Vos droits

Vous disposez des droits suivants sur vos données :

- **Accès** : obtenir une copie de vos données.
- **Rectification** : corriger des données inexactes (la plupart se modifient directement dans l'application).
- **Effacement** : supprimer votre compte depuis l'application, ce qui efface toutes vos données sur notre serveur. Les glycémies du capteur peuvent aussi être supprimées seules, depuis votre profil.
- **Portabilité** : recevoir vos données dans un format lisible par une machine.
- **Retrait du consentement** : à tout moment, sans remettre en cause ce qui a été fait avant. Pour Apple Santé ou Health Connect, désactivez la fonction depuis votre profil. Pour la glycémie du capteur, déconnectez votre compte LibreLinkUp depuis votre profil.
- **Opposition et limitation** du traitement, dans les cas prévus par la loi.

Pour exercer ces droits, écrivez à **tech@saidokuesuto.fr**. Nous répondons dans un délai d'un mois.

Si vous estimez que vos droits ne sont pas respectés, vous pouvez adresser une réclamation à la **CNIL** (www.cnil.fr).

## 8. Âge minimum

Captain Sugar est réservée aux personnes **majeures (18 ans et plus)**. Elle ne doit pas être utilisée par un mineur, ni pour le compte d'un mineur.

## 9. Modifications de cette politique

Nous pouvons mettre à jour cette politique, notamment à l'arrivée de nouvelles fonctions. La date de dernière mise à jour figure en haut de la page. En cas de changement important, vous en serez informé dans l'application avant qu'il ne s'applique.
