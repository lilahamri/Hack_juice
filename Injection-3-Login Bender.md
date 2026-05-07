Méthodologie

    Reconnaissance Initiale et Compréhension du Système

        Accédé au formulaire de connexion de l’application.

        Identifié deux champs principaux : email et mot de passe.

        Constaté que la validation semble se baser sur une requête API envoyant les deux champs pour vérification.

        Compris que ce type d’interface est souvent sensible aux injections si les entrées ne sont pas filtrées.

    Analyse du Trafic Réseau

        Ouvert les outils de développement (F12).

        Observé la requête envoyée lors d’un login classique.

        Noté qu’elle contient l’email et le mot de passe en JSON dans un POST.

        Réalisé que le backend ne semble pas filtrer les caractères spéciaux envoyés.

    Capture et Analyse de la Requête

        Testé une entrée malveillante dans le champ email :
        bender@juice-shop.op' --

        Vérifié que la requête part intacte vers le serveur.

        Compris que le back-end construit probablement une requête SQL comme :

        SELECT * FROM Users WHERE email = 'input' AND password = 'input';

        Constaté que l’apostrophe ' et le commentaire SQL -- permettent de fermer la requête et d’ignorer la condition du mot de passe.

    Identification de la Vulnérabilité

        Confirmé que le backend n’utilise pas de requêtes préparées.

        Validé que les caractères dangereux ( ’ et -- ) ne sont pas échappés.

        Compris qu’un attaquant peut injecter un commentaire SQL pour court-circuiter la vérification du mot de passe.

    Exploitation de la Vulnérabilité

        Entré l’email :
        bender@juice-shop.op' --

        Entré n’importe quel mot de passe (peu importe).

        Soumis le formulaire.

        Constaté que la requête SQL exécutée devient équivalente à :

        SELECT * FROM Users WHERE email = 'bender@juice-shop.op' -- ' AND password='...';


        Le serveur retourne le profil utilisateur correspondant, sans vérifier le mot de passe.

    Exécution et Validation

        L’application connecte l’attaquant au compte de Bender sans la moindre vérification.

        L’interface utilisateur du compte s’affiche correctement.

        Le challenge est validé et l’exploitation confirmée.

Outils Utilisés

    Navigateur Web

    Outils Dev (Network)

    Test manuel des payloads SQL

    Connaissance des vecteurs classiques d’injection

Vulnérabilités Identifiées
Vulnérabilité Principale

    Nom : SQL Injection – Authentication Bypass
    Type :

    CWE-89 : Improper Neutralization of Special Elements used in SQL Commands

    Injection de code SQL via champ email
    
    Composants Affectés :

        Système d’authentification

        Backend SQL

        Validation insuffisante des entrées utilisateur

    Niveau de Sévérité : Élevé (High)

    Justification :

        Permet la connexion sans mot de passe

        Accès direct au compte d’un utilisateur réel

        Peut mener à un dump complet de la base SQL

        Attaque simple à exécuter avec un seul champ compromis

Impacts et Risques
Impact Business

    Compromission de Comptes

    Prise de contrôle du compte d’un utilisateur légitime

    Risque majeur d’usurpation d’identité

    Possibilité d’accéder à des données personnelles sensibles

    Escalade de Privilèges

    Un attaquant peut viser des comptes plus sensibles

    Accès potentiel à des comptes administrateurs

    Accès à la Base de Données

    Possibilité d’étendre l’injection pour exfiltrer des données

    Risque de fuite massive d’informations

    Atteinte à la Réputation

    Vulnérabilité critique → perte de confiance des utilisateurs

    Risque légal si des données sont compromises

Actions Correctives
Stratégies d’Atténuation des Risques
    Utiliser des Requêtes Préparées

    Obligatoire pour toutes les opérations SQL

    Élimine l’injection par séparation stricte données/logique

    Échapper les Caractères Dangereux

    Interdire ', ", --, ; dans les champs critiques

    Valider strictement le format de l’email

    Implémenter une Double Authentification

    Réduit l’impact même si un compte est compromis

    Ajoute une couche de sécurité indépendante

    Journalisation et Alertes

    Détecter les tentatives d’injection SQL

    Alerter en cas d’utilisation de payloads suspects

    WAF / Filtrage Avancé

    Bloquer automatiquement les patterns SQL connus

    Analyser les requêtes et filtrer les signatures malveillantes
