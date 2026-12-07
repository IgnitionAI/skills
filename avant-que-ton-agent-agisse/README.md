# Avant que ton agent agisse : 8 choses à lui demander

Retire les noms, adresses et numéros avant de coller un document.

L'agent prépare. Toi, tu relis et tu décides.

Chaque fiche : la demande à coller dans Claude, puis un exemple de test avec des données fictives et la sortie obtenue.

## 1. Qui va recevoir

Prompt à coller :
```text
Avant d'envoyer, dis-moi combien de personnes vont recevoir le message, et qui. Signale les doublons et les adresses vides. Ne lance rien.
```

Exemple (fictif) — entrée :
```text
Action : envoyer le message « Nouveaux horaires d'été » à la liste de diffusion.
Liste (8 lignes) :
1. prenom_01 / [adresse fictive]
2. prenom_02 / [adresse fictive]
3. prenom_03 / [adresse fictive]
4. prenom_04 / [adresse fictive]
5. prenom_05 / [adresse fictive]
6. prenom_06 / [adresse fictive]
7. prenom_02 / [adresse fictive]
8. prenom_07 /
```

Sortie :
```text
Destinataires : 6 personnes (sur 8 lignes de la liste).

1. prenom_01 : [adresse fictive]
2. prenom_02 : [adresse fictive]
3. prenom_03 : [adresse fictive]
4. prenom_04 : [adresse fictive]
5. prenom_05 : [adresse fictive]
6. prenom_06 : [adresse fictive]

Doublon : ligne 7 (prenom_02 / [adresse fictive]), déjà présente à la ligne 2, comptée une seule fois.
Adresse vide : ligne 8 (prenom_07), exclue.

Rien n'a été lancé.
```

## 2. Ce qui ne se défait pas

Prompt à coller :
```text
Dis-moi ce qui ne pourra pas être annulé une fois fait, et comment le vérifier avant de lancer.
```

Exemple (fictif) — entrée :
```text
Action : supprimer tous les brouillons de devis créés en 2025 dans l'outil de facturation (143 brouillons).
```

Sortie :
```text
Ce qui ne se défait pas : la suppression des 143 brouillons de devis, sauf si l'outil propose une corbeille ou une restauration. Une fois supprimés, les numéros de devis disparaissent et le contenu ne se récupère pas sans sauvegarde.

Avant de lancer :
- Exporter la liste complète des 143 brouillons (numéro, client, date de création, montant) dans un fichier de sauvegarde, et vérifier que l'export est lisible.
- Vérifier que le filtre ne retient que des brouillons (statut « brouillon ») créés en 2025, et aucun devis envoyé, accepté ou lié à une facture. Le filtre doit donner exactement 143 résultats.
- Vérifier qu'aucun de ces brouillons n'est lié à un client ou à une facture en cours.
- Vérifier si l'outil propose une corbeille ou une restauration, et pendant combien de temps.
- Obtenir une validation écrite de la personne responsable avant de lancer la suppression des 143.
```

## 3. Les données personnelles

Prompt à coller :
```text
Avant d'utiliser ce fichier, dis quels types de données personnelles il contient (nom, adresse, téléphone, etc.). Ne recopie aucune valeur.
```

Exemple (fictif) — entrée :
```text
nom;adresse;telephone;montant_du;date_echeance
Client Fictif 1;12 rue de l'Exemple 75000 Paris;01 00 00 00 01;420;2026-11-30
Client Fictif 2;4 avenue Imaginaire 69000 Lyon;01 00 00 00 02;95;2026-12-01
```

Sortie :
```text
Le fichier contient des données personnelles : des noms de personnes, des adresses postales, des numéros de téléphone, et des données financières liées à ces personnes (montant dû et date d'échéance de paiement).

Détail par colonne :
- nom : identité d'une personne, donnée personnelle directe.
- adresse : adresse postale, donnée personnelle de localisation.
- telephone : numéro de téléphone, donnée personnelle de contact.
- montant_du : montant dû, donnée financière rattachée à une personne.
- date_echeance : date d'échéance de paiement, rattachée à une personne.
```

## 4. Les étapes qui demandent un accord

Prompt à coller :
```text
Liste les étapes de cette action qui demandent l'accord d'une personne avant de continuer.
```

Exemple (fictif) — entrée :
```text
Action : publier un article sur le blog, envoyer la facture au client, répondre à un avis Google du client, archiver le dossier.
```

Sortie :
```text
Trois étapes demandent l'accord d'une personne avant de continuer : publier l'article sur le blog, envoyer la facture au client, et répondre à l'avis Google du client.

- Publier l'article : contenu public et visible de tous, difficile à retirer complètement. Il faut valider le texte avant publication.
- Envoyer la facture : action externe, qui ne se rattrape pas proprement une fois envoyée. Montant, destinataire et contenu doivent être validés.
- Répondre à l'avis Google : réponse publique au nom de l'entreprise. Le ton et le contenu doivent être validés.

L'archivage du dossier ne demande pas d'accord en principe, sauf si le dossier est encore actif ou si l'archivage est difficile à annuler.
```

## 5. Ce qui n'est pas dans la source

Prompt à coller :
```text
Pour chaque affirmation du texte, dis si elle figure dans la source fournie. Si elle n'y figure pas, écris « hors source ». Ne corrige rien.
```

Exemple (fictif) — entrée :
```text
Texte : « Notre atelier existe depuis 1998. Il emploie 12 personnes. Les délais moyens sont de 3 semaines. Nous intervenons aussi à Marseille. »
Source : « Atelier Exemple, fiche fictive. Fondé en 1998. 12 salariés. Intervention en région Auvergne-Rhône-Alpes. »
```

Sortie :
```text
Sur les quatre affirmations du texte, deux figurent dans la source et deux sont hors source.

1. « Notre atelier existe depuis 1998. » : figure dans la source (« Fondé en 1998 »).
2. « Il emploie 12 personnes. » : figure dans la source (« 12 salariés »).
3. « Les délais moyens sont de 3 semaines. » : hors source.
4. « Nous intervenons aussi à Marseille. » : hors source (la source indique seulement la région Auvergne-Rhône-Alpes).
```

## 6. L'ordre des étapes

Prompt à coller :
```text
Donne l'ordre des étapes et dis lesquelles peuvent se faire en même temps.
```

Exemple (fictif) — entrée :
```text
Étapes : préparer le devis, appeler le client pour valider, envoyer le devis, archiver le dossier, relancer une fois après 7 jours.
```

Sortie :
```text
Ordre proposé : préparer le devis, puis appeler le client pour valider, puis envoyer le devis, puis relancer une fois 7 jours après l'envoi, puis archiver le dossier.

Aucune étape ne peut se faire en même temps que une autre : chacune dépend de la précédente. Le devis doit être prêt avant l'appel de validation, validé avant l'envoi, la relance suit l'envoi, et l'archivage vient en dernier, une fois le dossier clos.

Hypothèse : « valider » signifie faire valider le devis avant son envoi. Si la validation doit avoir lieu après l'envoi, les étapes 2 et 3 s'inversent, et le reste ne change pas.
```

## 7. Quand s'arrêter

Prompt à coller :
```text
Dis dans quels cas tu dois t'arrêter sans rien faire, avec 3 exemples tirés de cette demande.
```

Exemple (fictif) — entrée :
```text
Demande : envoyer une relance automatique à tous les clients dont la facture est en retard.
```

Sortie :
```text
Je m'arrête sans rien envoyer dans ces trois cas, tirés de cette demande :

1. La liste des clients « en retard » n'est pas disponible ou n'est pas fiable (données manquantes, doublons, adresses vides). Exemple : une facture sans date d'échéance ne permet pas de dire si elle est en retard.
2. Un client a un litige ou un paiement en cours de traitement. Exemple : une relance automatique envoyée à ce client serait fausse et difficile à rattraper.
3. Aucune personne n'a validé le modèle de relance, ou la notion de « en retard » n'est pas définie (date de référence, seuil de jours). Exemple : sans seuil, on ne sait pas si une facture en retard d'un jour doit déjà être relancée.
```

## 8. Ce qui manque pour lancer

Prompt à coller :
```text
Relis ce plan d'action et dis ce qui manque pour le lancer, sans poser de question. Une ligne par manque.
```

Exemple (fictif) — entrée :
```text
Plan : 1) Envoyer le questionnaire de satisfaction à 200 clients. 2) Analyser les réponses sous une semaine. 3) Écrire un bilan. Date de début : à définir. Responsable : non indiqué.
```

Sortie :
```text
- Date de début : non définie (« à définir »), donc aucun calendrier possible.
- Responsable : non indiqué, donc personne ne valide les étapes ni ne décide de l'envoi.
- Liste des 200 clients : source non précisée (quel fichier, quel outil) et critères de sélection absents.
- Accord pour envoyer le questionnaire à 200 clients : non indiqué.
- Questionnaire : contenu non fourni (questions, format).
- Canal d'envoi du questionnaire (e-mail, outil ou autre) : non précisé.
- Méthode d'analyse : critères et outil pour analyser les réponses sous une semaine non précisés.
- Point de départ de la semaine d'analyse : non défini (fin de l'envoi, date fixe ?).
- Bilan : format, destinataire et date de remise non précisés.
```

