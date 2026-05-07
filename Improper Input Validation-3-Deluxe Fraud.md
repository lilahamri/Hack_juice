Méthodologie

    Reconnaissance Initiale et Compréhension du Système

        Accédé à l’interface "Deluxe Membership" de l’application.

        Observé le processus de paiement proposé pour activer l’abonnement premium.

        Compris que l’action de paiement génère une requête vers une API dédiée.

        Noté que l’abonnement est validé si la requête est acceptée par le serveur.

    Analyse du Trafic Réseau

        Ouvert les outils de développement du navigateur (F12).

        Activé l’onglet Network pour capturer les appels API.

        Cliqué sur “Payer l’abonnement” pour déclencher une requête HTTP.

        Observé une requête POST contenant un JSON avec "paymentMode":"wallet".

    Capture et Analyse de la Requête

        Intercepté la requête via Burp Suite Proxy.

        Inspecté le JSON envoyé :

          "paymentMode": "wallet"


        Vérifié qu’aucune signature, aucun hash, aucune validation serveur ne protège ce champ.

        Constaté que la valeur "wallet" peut être remplacée librement.

    Identification de la Vulnérabilité

        Déduit que la sécurité dépend uniquement d’un champ contrôlé par le client.

        Noté que le serveur ne vérifie pas la validité du mode de paiement.

        Compris que toute altération du champ peut mener à une validation frauduleuse de l’abonnement.

    Exploitation de la Vulnérabilité

        Modifié "paymentMode":"wallet" → "paymentMode":"".

        Envoyé la requête altérée via Burp Repeater.

        Constaté que le serveur accepte la requête malgré la valeur incorrecte.

        Accès immédiat à un compte Deluxe sans paiement.

    Exécution et Validation

        Réception d’un statut HTTP 200/201, indiquant une validation du processus.

        Vérification dans l’application que l’abonnement prémium est actif.

        Confirmation que le paiement a été totalement bypassé.

Outils Utilisés

    Burp Suite Proxy & Repeater

    Navigateur web

    Outils Dev (Network)

    Analyse manuelle de structures JSON

Vulnérabilités Identifiées
Vulnérabilité Principale

    Nom : Improper Input Validation / Payment Logic Manipulation
    Type :

    CWE-20: Improper Input Validation

    CWE-640: Business Logic Bypass
    
    Composants Affectés :

        Endpoint API de paiement

        Système d’activation des abonnements

        Validation côté serveur du mode de paiement
Niveau de Sévérité : Critique (Critical)

    Justification :

        Contournement total du système de paiement

        Accès illimité à une fonctionnalité payante

        Impact financier réel et direct

        Exploitabilité extrêmement simple

Impacts et Risques
Impact Business

    Pertes Financières

        Utilisateurs activent un abonnement payant sans payer

        Perte directe de revenus pour la plateforme

        Possibilité de fraude massive en automatisant l’attaque

    Manipulation du Système de Paiement

    Le modèle économique de la plateforme est compromis

    Le backend ne valide pas les paiements effectués

    Risques légaux (falsification / fraude)

    Détérioration de l’Intégrité Opérationnelle

    Fausses statistiques sur les abonnements Deluxe

    Difficulté à détecter les vrais paiements

    Désynchronisation possible avec des services externes

    Atteinte à la Réputation

    Perte de confiance des clients

    Perception d’un système non sécurisé

    Risque médiatique si l’exploitation est publique

Actions Correctives
Stratégies d’Atténuation des Risques

    Validation Serveur du Mode de Paiement

        Vérifier que "paymentMode" correspond à une valeur valide

        Rejeter toute requête contenant un champ vide ou altéré

        Signature ou Chiffrement des Champs Sensibles

        Signer les objets JSON côté serveur

        Utiliser un token non modifiable par le client

    Vérification Externe

        Confirmer le paiement auprès du processeur bancaire

        Ne pas activer un abonnement sans transaction validée

        Journalisation et Détection d’Anomalies

        Détecter les tentatives répétées de paiement invalide

        Déclencher des alertes en cas de pattern suspect

        WAF et Filtrage

        Bloquer les champs altérés

        Détecter les manipulations connues des API de paiement
