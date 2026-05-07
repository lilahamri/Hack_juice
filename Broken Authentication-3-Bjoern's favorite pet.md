Méthodologie

    Reconnaissance Initiale et Compréhension du Système

        Identifié que le challenge demande de répondre à une question de sécurité liée à un   utilisateur.

        Compris que la réponse correcte permet de bypasser un mécanisme d’authentification.

        Observé que le système repose sur une information personnelle publique.

    Analyse du Trafic Réseau

        Navigué dans l’interface de récupération de mot de passe.

        Identifié le point où une réponse à la question secrète doit être soumise.

        Observé que le serveur ne valide que la valeur exacte d’une réponse textuelle prédéfinie.

    Capture et Analyse de la Requête

        Analyser la requête envoyée lors de la soumission de la réponse.

        Noté que la sécurité dépend uniquement d’un champ texte, sans expiration ni token sécurisé.

        Compris que la validité repose exclusivement sur la connaissance d’un fait personnel concernant “Bjoern”.

    Identification de la Vulnérabilité

        Constaté que la question de sécurité repose sur une information publiquement disponible en ligne.

        Compris que les réponses aux questions secrètes peuvent être trouvées par simple OSINT.

        Validé que n’importe qui peut accéder au compte simplement en trouvant la bonne réponse.

    Exploitation de la Vulnérabilité

        Utilisé Google et réseaux sociaux pour rechercher “Bjoern Juice Shop Cat”.

        Trouvé le nom de son chat (information accessible publiquement).

        Soumis la réponse dans le formulaire de récupération.

        Réussi à passer l’étape d’authentification.

        Exécution et Validation

        Le serveur accepte immédiatement la réponse correcte.

        Le challenge est validé.

        Risque confirmé : l’accès repose sur des données personnelles non sécurisées.

Outils Utilisés

    Moteur de recherche (Google)

    OSINT manuel (blogs, GitHub, réseaux sociaux)

    Navigateur Web

    Analyse manuelle de la requête HTTP

Vulnérabilités Identifiées
Vulnérabilité Principale

    Nom : Broken Authentication – Secret Question Weakness (OSINT Bypass)
    Type : CWE-640 / CWE-200 – Exposure of Sensitive Information
    
    Composants Affectés :

        Système de récupération de mot de passe

        Mécanisme de question secrète

        Validation d’identité basée sur une donnée publique
Niveau de Sévérité : Moyen (Medium)

    Justification :

        Les questions secrètes sont facilement devinables

        Les informations sont publiques en ligne

        Peut permettre un accès illégal à un compte

        Vulnérabilité non technique mais fortement exploitable

Impacts et Risques
Impact Business
    Compromission de Comptes Utilisateurs

        Accès non autorisé via simple recherche Google

        Faiblesse du système de récupération de mot de passe

        Risque majeur d’usurpation d’identité

    Atteinte à la Confidentialité

        Accès possible aux données personnelles du compte

        Violation de la vie privée des utilisateurs

        Fraude et Abus

        Possibilité de récupérer un compte pour effectuer des achats

        Modification potentielle de données sensibles

    Escalade possible vers des attaques plus profondes

        Perte de Confiance

        Les utilisateurs ne peuvent plus faire confiance au système de récupération

        Impact sur la réputation de la plateforme

Actions Correctives
Stratégies d’Atténuation des Risques

    Supprimer les Questions Secrètes

    Mécanisme obsolète et vulnérable

    À remplacer systématiquement

    Utiliser une Authentification Forte

    Ajout de 2FA (email ou SMS)

    Envoi de codes temporaires plutôt que de questions fixes

    Génération de Tokens Sécurisés

    Tokens à usage unique

    Expiration courte (5-10 minutes)

    Validation côté serveur uniquement

    Ne Jamais Dépendre de Données OSINT

    Bannir les questions personnelles

    Vérification via des liens sécurisés et non via des réponses textuelles
