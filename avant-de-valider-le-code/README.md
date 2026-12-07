# 8 demandes à faire à un agent avant de valider son code

Retire les clés, mots de passe et données de clients avant de coller du code ou un log.

L'agent prépare. Toi, tu relis et tu décides.

Chaque fiche : la demande à coller dans Claude, puis un exemple de test avec des données fictives et la sortie obtenue.

## 1. Ce qui peut casser la production

Prompt à coller :
```text
Relis le diff ci-dessous. Liste uniquement les problèmes qui peuvent casser la production ou perdre des données. Pour chaque problème : fichier, ligne, risque en une phrase. S'il n'y en a aucun, écris « aucun problème bloquant ». Ne réécris pas le code.
```

Exemple (fictif) — entrée :
```text
--- a/src/nettoyage.ts
+++ b/src/nettoyage.ts
@@ -4,6 +4,9 @@
+export function viderCache() {
+  const dossier = process.env.CACHE_DIR ?? './';
+  fs.rmSync(dossier, { recursive: true, force: true });
+}
```

Sortie :
```text
src/nettoyage.ts, ligne 6 : si CACHE_DIR n'est pas défini, dossier vaut './' et fs.rmSync(dossier, { recursive: true, force: true }) supprime le répertoire courant et tout son contenu, donc perte de données.
```

## 2. Les tests qui manquent

Prompt à coller :
```text
Voici une fonction et ses tests actuels. Donne au plus 5 cas non testés, du plus risqué au moins risqué. Une ligne par cas. N'écris aucun test.
```

Exemple (fictif) — entrée :
```text
Fonction :
export function prixTTC(ht: number, tva: number): number {
  return Math.round(ht * (1 + tva) * 100) / 100;
}

Tests actuels :
test('calcule le TTC', () => {
  expect(prixTTC(100, 0.2)).toBe(120);
});
```

Sortie :
```text
1. prixTTC(100, 20) : la TVA passée en pourcentage au lieu de 0.2 donne 2100 sans erreur.
2. prixTTC(1.005, 0) : l'arrondi sur un demi-centime peut donner 1 au lieu de 1.01 (1.005 * 100 vaut 100.49999... en flottant).
3. prixTTC(-100, 0.2) : un montant négatif (avoir ou remise) est accepté et donne -120 sans contrôle.
4. prixTTC(NaN, 0.2) ou prixTTC(undefined, 0.2) : une entrée non numérique renvoie NaN sans erreur.
```

## 3. Un message de commit qui dit vrai

Prompt à coller :
```text
À partir du diff ci-dessous, écris un message de commit : une ligne de titre de 72 caractères au plus, une ligne vide, puis 3 lignes au plus sur le pourquoi. Ne décris que ce que le diff montre. N'invente aucune raison.
```

Exemple (fictif) — entrée :
```text
--- a/src/client.ts
+++ b/src/client.ts
-const DELAI = 5000;
+const DELAI = 15000;
+if (reponse.status === 503) { await attendre(2000); return appeler(url); }
```

Sortie :
```text
client: délai à 15000 ms et nouvel essai sur 503

Le délai DELAI passe de 5000 à 15000 ms dans src/client.ts.
Une réponse HTTP 503 déclenche une attente de 2000 ms puis un nouvel appel de appeler(url).
Le diff ne dit pas pourquoi ces changements sont faits.
```

## 4. Un commentaire de revue poli

Prompt à coller :
```text
Écris un commentaire de revue de code poli, 3 phrases au plus : ce qui manque dans cette demande de fusion, pourquoi c'est un problème, ce que tu demandes. Pas de compliment générique.
```

Exemple (fictif) — entrée :
```text
Description de la demande de fusion : « Ajout du rôle admin sur la route /export. Le contrôle des droits est simplifié. Pas de tests ajoutés, ils passent en local. »
```

Sortie :
```text
Cette demande ajoute le rôle admin sur la route /export et simplifie le contrôle des droits sans tests ajoutés, et la description ne précise pas comment ce contrôle a changé. C'est un problème, car une erreur sur cette route peut ouvrir les exports à des comptes non autorisés, et des tests qui passent seulement en local ne protègent pas contre une régression future. Pourrais-tu ajouter des tests couvrant l'accès admin et le refus pour un compte sans ce rôle, et décrire le nouveau contrôle des droits dans la description ?
```

## 5. Vérifier un « tout passe »

Prompt à coller :
```text
L'agent qui a fait ce travail affirme que tous les tests passent. Ne le crois pas sur parole. Écris la commande à lancer pour le vérifier, la sortie attendue, et ce que tu regarderais si elle échoue. Ne dis pas que les tests passent.
```

Exemple (fictif) — entrée :
```text
Résumé de l'agent : « Tous les tests passent. 14 fichiers modifiés. Tâche terminée. »
```

Sortie :
```text
Commande : depuis la racine du dépôt, lancer la commande de test du projet (par exemple `npm test` si package.json définit ce script).
Sortie attendue : code de retour 0 et un résumé sans échec (par exemple « 0 failed ») avec un nombre de tests exécutés cohérent avec le projet.
Commande complémentaire : `git status --short | wc -l` doit donner 14, et `git diff --stat` liste les fichiers concernés.
Si ça échoue : regarder le code de retour, le premier test en échec et son message, le nombre de tests réellement exécutés (zéro test, ou des tests marqués skip ou todo, ne valent pas validation), et si la commande lancée est bien celle du projet et pas un sous-ensemble.
```

À savoir : `git status` donne 14 seulement si rien n'a été commité.

## 6. Les ruptures d'une mise à jour

Prompt à coller :
```text
Liste les ruptures entre la version [version actuelle] et la version [version visée] d'après le changelog ci-dessous. Une ligne par rupture, avec la version. Si le changelog ne le dit pas clairement, écris « non indiqué ». N'ajoute rien.
```

Exemple (fictif) — entrée :
```text
Version actuelle : 2.3. Version visée : 3.0.

Changelog fakelib
3.0.0 : la fonction connecter() prend maintenant un objet de configuration au lieu de deux paramètres.
3.0.0 : suppression de l'option lent dans lire().
3.0.0 : amélioration des performances du cache.
2.4.0 : ajout de la fonction vider().
```

Sortie :
```text
- 3.0.0 : la fonction connecter() prend maintenant un objet de configuration au lieu de deux paramètres.
- 3.0.0 : suppression de l'option lent dans lire().
```

## 7. Regrouper les erreurs d'un log

Prompt à coller :
```text
Regroupe les lignes d'erreur identiques de ce log. Pour chaque groupe : le nombre d'occurrences et la première ligne. Ne propose aucune correction.
```

Exemple (fictif) — entrée :
```text
2026-12-07 10:01:02 ERROR timeout API paiement après 5000 ms
2026-12-07 10:01:09 ERROR champ email manquant dans la requête 88
2026-12-07 10:02:11 ERROR timeout API paiement après 5000 ms
2026-12-07 10:03:40 WARN cache plein, purge lancée
2026-12-07 10:04:05 ERROR timeout API paiement après 5000 ms
2026-12-07 10:05:19 ERROR champ email manquant dans la requête 91
2026-12-07 10:06:55 ERROR connexion base de données refusée
2026-12-07 10:07:01 ERROR timeout API paiement après 5000 ms
2026-12-07 10:08:30 INFO requête 92 traitée
2026-12-07 10:09:12 ERROR connexion base de données refusée
```

Sortie :
```text
Groupe 1, « timeout API paiement après 5000 ms » : 4 occurrences ; première ligne : 2026-12-07 10:01:02 ERROR timeout API paiement après 5000 ms
Groupe 2, « champ email manquant dans la requête » (numéros 88 et 91 ignorés pour le regroupement) : 2 occurrences ; première ligne : 2026-12-07 10:01:09 ERROR champ email manquant dans la requête 88
Groupe 3, « connexion base de données refusée » : 2 occurrences ; première ligne : 2026-12-07 10:06:55 ERROR connexion base de données refusée
Hors regroupement : la ligne WARN (cache plein) et la ligne INFO (requête 92 traitée), qui ne sont pas des erreurs.
```

## 8. Documenter une fonction

Prompt à coller :
```text
Écris la documentation de cette fonction en 5 lignes au plus : ce qu'elle fait, ses entrées, ce qu'elle renvoie, ce qu'elle ne gère pas. Ne décris que ce que le code montre.
```

Exemple (fictif) — entrée :
```text
export async function chercherClient(email: string) {
  const ligne = await db.query('SELECT * FROM clients WHERE email = $1', [email.toLowerCase()]);
  return ligne.rows[0] ?? null;
}
```

Sortie :
```text
Recherche un client par adresse e-mail dans la table clients (fonction asynchrone).
Entrée : email (string), converti en minuscules avant la requête SQL.
Retour : la première ligne trouvée (objet), ou null si aucune ligne ne correspond.
Ne gère pas : les erreurs de base de données (elles remontent à l'appelant), la validation ou le nettoyage de l'email (espaces, format), ni plusieurs résultats (seule la première ligne est renvoyée).
```

