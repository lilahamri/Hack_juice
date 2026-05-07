Méthodologie

    Reconnaissance Initiale et Compréhension du Système

        Navigué vers le module Customer Feedback de l’application.

        Observé que le formulaire contient un CAPTCHA censé empêcher les abus.

        Rempli une première fois le formulaire pour générer une requête valide.

    Analyse du Trafic Réseau

        Ouvert les outils de développement du navigateur (F12).

        Activé l’onglet Network.

        Envoyé un feedback pour capturer la requête POST associée.

        Observé que la requête passe en clair avec les données du formulaire.

    Capture et Analyse de la Requête

        Intercepté la requête via Burp Suite Proxy.

        Analyser le contenu JSON envoyé par le formulaire.

        Constaté l’absence totale du CAPTCHA dans le JSON transmis au serveur.

        Vérifié que le serveur n’a aucune étape de validation du CAPTCHA.

    Identification de la Vulnérabilité

        Compris que le CAPTCHA est uniquement vérifié côté client (JavaScript).

        Constaté qu’un attaquant peut renvoyer la même requête sans repasser par le formulaire.

        Déduit que la protection anti-robot est contournable.

    Exploitation de la Vulnérabilité

        Envoyé la requête interceptée dans Burp Repeater.

        Cliqué 10 fois sur “Send” comme dans les consignes du fichier.

        Confirmé que les 10 requêtes ont été acceptées par le serveur sans erreur.

    Exécution et Validation

        Réception d’un statut HTTP 200/201 pour chaque requête.

        Vérifié dans l’interface ou la base que 10 feedbacks identiques ont été enregistrés.

        Validation du contournement du CAPTCHA.

Outils Utilisés

    Navigateur Web + Outils Dev (Network)

    Burp Suite Proxy & Repeater

    Analyse manuelle des requêtes HTTP

Vulnérabilités Identifiées
Vulnérabilité Principale

    Nom : Broken Anti-Automation / CAPTCHA Bypass
    Type : CWE-799 : Improper Control of Interaction Frequency
    
    Composants Affectés :

        Formulaire Customer Feedback

        API de réception des messages

        Système anti-robot
        
    Niveau de Sévérité : Élevé (High)

    Justification :

        Le CAPTCHA ne protège rien → contournement total

        L’application accepte un volume illimité de requêtes

        Possibilité d’automatiser des attaques par script

        Peut conduire à un spam massif ou un DoS logique

Impacts et Risques
Impact Business
    Manipulation Non Autorisée des Soumissions

    Spam massif dans le système de feedback

    Pollution des bases de données

    Dégradation de l’expérience des modérateurs

    Perturbation Opérationnelle

    Surcharge logique des services

    Difficultés à traiter les vrais feedbacks

    Augmentation des coûts de maintenance

    Atteinte à la Confiance de la Plateforme

    Perception d’un système peu fiable

    Risque de réputation négatif

    Escalade de Privilèges Potentielle

    Les mêmes techniques peuvent être testées sur d’autres endpoints

    Exploration d’autres failles logiques possibles

Actions Correctives
Stratégies d’Atténuation des Risques

    Validation Serveur du CAPTCHA

    Ajouter une vérification côté backend

    Utiliser un système comme reCAPTCHA v3

    Rate Limiting

    Limiter le nombre de requêtes par IP

    Détecter les bursts envoyés rapidement

    CSRF Tokens

    Ajouter un token unique par formulaire

    Empêcher l’automatisation de masse

    Durcissement Backend

    Vérifier le CAPTCHA pour chaque requête

    Journaliser les envois suspects
