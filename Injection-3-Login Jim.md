Méthodologie

    Reconnaissance Initiale et Compréhension du Système

        Accédé au formulaire de connexion de l’application.

        Identifié deux champs principaux : email et mot de passe.

        Observé que la validation repose sur l’envoi d’une requête API contenant les deux valeurs.

        Compris que ce type d’interface est sensible aux injections si aucune validation n’est appliquée.

        Noté que la structure est similaire au challenge Login Bender, laissant penser à une même vulnérabilité.

    Analyse du Trafic Réseau

        Ouvert les outils de développement du navigateur (F12).

        Observé la requête envoyée lors d’une tentative de connexion normale.

        Noté que les données sont envoyées en JSON via une requête POST.

        Constaté que le backend ne filtre pas les caractères spéciaux dans les entrées utilisateur.

    Capture et Analyse de la Requête

        Saisi le payload malveillant dans le champ email :
        bender@juice-shop.op' --

        Observé que la requête JSON part vers le serveur sans modification.

        Déduit que le backend construit probablement une requête similaire à :

        SELECT * FROM Users WHERE email = 'input' AND password = 'input';


        Constaté que l’apostrophe ' permet de fermer la chaîne, et -- de commenter le reste.

        Compris que cela annule totalement la vérification du mot de passe.

    Identification de la Vulnérabilité

        Confirmé que le backend n’utilise pas de requêtes préparées.

        Validé que les caractères dangereux ( ' et -- ) ne sont pas échappés.

        Déduit qu’un attaquant peut injecter du code SQL pour contourner la sécurité.

    Exploitation de la Vulnérabilité

        Entré dans le champ email :
        bender@juice-shop.op' --

        Rentré n’importe quel mot de passe (peu importe lequel).

        Soumis le formulaire de connexion.

        Déduit que la requête SQL exécutée devient :

        SELECT * FROM Users 
        WHERE email = 'bender@juice-shop.op' -- ' 
        AND password = 'peuimporte';


        La partie après -- étant commentée, la condition sur le mot de passe est ignorée.

    Exécution et Validation

        L’application connecte l’attaquant sans vérifier le mot de passe.

        L’interface du compte cible s’affiche correctement.

        Le challenge est validé.

        L’exploitation est confirmée comme identique à Login Bender, mais appliquée ici au compte Jim.

Outils Utilisés

    Navigateur Web

    Outils Dev (Network)

    Tests manuels de payloads SQL

    Connaissance des vecteurs classiques d’injection

    Payload fourni dans le challenge 

Vulnérabilités Identifiées
Vulnérabilité Principale

    Nom : SQL Injection – Authentication Bypass
    Type :

    CWE-89 : Improper Neutralization of Special Elements Used in SQL Commands

    Injection SQL via le champ email

    Composants Affectés :

        Système d’authentification

        Backend SQL

        Validation côté serveur insuffisante des entrées utilisateur

        Niveau de Sévérité : Élevé (High)

        Justification :

        Permet la connexion sans mot de passe

        Accès direct au compte d’un utilisateur légitime

        Peut permettre un dump complet de la base SQL

        Exploitable avec un seul champ non filtré

Impacts et Risques
Impact Business

    Compromission de Comptes

        Prise de contrôle d’un compte utilisateur

        Risque majeur d’usurpation d’identité

        Exposition des données personnelles

        Escalade de Privilèges

        Possibilité de viser des comptes administrateurs

        Potentiel d’obtenir un contrôle total du système

    Accès à la Base de Données

        Injection exploitable pour extraire des données

        Risque de fuite massive (emails, mots de passe hashés, commandes…)

        Atteinte à la Réputation

        Vulnérabilité critique exposée

        Perte de confiance des utilisateurs

        Risques légaux en cas de fuite de données

Actions Correctives
Stratégies d’Atténuation des Risques

    Utiliser des Requêtes Préparées

        Obligatoire pour toutes les opérations SQL

        Sépare totalement données et logique → élimine l’injection

    Échapper les Caractères Dangereux

        Interdire ', ", --, ; dans les champs sensibles

        Valider strictement le format de l’email via regex

        Implémenter une Double Authentification

        Réduit l’impact d’une compromission

        Empêche la connexion même avec un bypass SQL

        Journalisation et Alertes

    Détecter les tentatives d’injection

        Alerter en cas de payloads suspects (' --, OR 1=1, etc.)

        WAF / Filtrage Avancé

    Bloquer les patterns SQL connus

    Analyser les requêtes pour signatures malveillantes
