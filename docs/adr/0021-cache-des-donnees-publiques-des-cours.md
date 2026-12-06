# 0021. Cache serveur des données publiques des cours

- Status: accepted
- Date: 2026-12-06

## Context

Ouvrir un cours, une notion ou lancer une partie paraissait lent. Chaque page de `/c/[shareCode]` relisait la base à chaque requête, en série : le cours par son code, puis ses notions, ses questions et la session. Chaque aller-retour vers Supabase coûte environ 50 ms, et la page du cours en enchaînait trois. Lancer une partie en enchaînait quatre (joueur, cours, questions, enregistrement). Ces données changent rarement, seulement quand le propriétaire modifie son cours, et elles sont les mêmes pour tous les élèves.

Next.js 16.5 avec Cache Components (`cacheComponents`, `partialPrefetching`, déjà activés) fournit `"use cache"`, `cacheLife`, `cacheTag` et `revalidateTag`. Une donnée en cache peut aussi partir avec le préchargement d'un lien (`<Link prefetch>`), ce qui rend le clic immédiat.

## Decision

- **Ce qui est en cache** : les lectures publiques d'un cours, regroupées dans `src/lib/courses/public.ts` : le cours par code de partage ou par identifiant (synthèse comprise), ses questions, chaque question par identifiant, ses notions, et la page de bibliothèque d'un visiteur (`listPublicCourses` sans compte). Ce sont des fonctions `"use cache"`, gardées dans le cache mémoire du serveur.
- **Ce qui n'y est jamais** : ce qui dépend du joueur ou du compte (session, favoris, erreurs à revoir, parties, réponses, scores), et les lectures des pages de gestion (`listLessons`, `listQuestions`), lues fraîches pour le professeur.
- **Étiquettes** (`src/lib/config/cache.ts`) : `course:<id>` sur toute lecture d'un cours, `share-code:<code>` sur la recherche par code (y compris « aucun cours »), `library` sur la bibliothèque.
- **Invalidation** : chaque service qui écrit appelle, juste après une écriture réussie, `invalidateCourse(id)` ou, à la création et à la duplication, `invalidateShareCode(code)` (`src/lib/cache/invalidate.ts`). Ils appellent `revalidateTag(tag, { expire: 0 })` : la lecture suivante attend la donnée fraîche. L'appel est dans le service et non dans chaque action, pour qu'aucun appelant ne l'oublie (questions, notions, synthèse, publication, jeux masqués, vitesse, réglages de bibliothèque, couverture, génération, suppression). `revalidateTag` plutôt que `updateTag`, car la génération et la couverture passent par des routes, où `updateTag` est interdit.
- **Durées** (`cacheLife`, profils déclarés dans `next.config.ts`) : `course` (stale 5 min, revalidate 10 min, expire 1 jour) et `library` (stale, revalidate 1 min, expire 1 h, car les compteurs de joueurs bougent sans écriture sur le cours). Elles ne bornent que les modifications faites hors de l'application (tableau de bord Supabase).
- **Préchargement** : les liens vers des pages lisant seulement le cache passent en `<Link prefetch>` : « Jouer » des cartes de la bibliothèque et des favoris, cartes de jeu et liens d'étude de la page du cours, notions et notion précédente ou suivante. L'étoile de favori, qui lit la session, est sortie dans sa propre frontière `<Suspense>` pour ne pas bloquer le reste.
- **Moins d'allers-retours sans cache** : la session et son compte sont lus en une requête, le compte joint par la clé étrangère `sessions.account_id` (`findAccountBySessionToken`), au lieu de deux en série. Toute page vue par un compte en profite (menu de compte, Mes cours, bibliothèque, étoile). De même, les favoris et leurs cours en une requête (`listFavoriteCourses`). Ces données personnelles restent hors du cache.
- **Chemin des réponses** : la question est lue dans le cache en même temps que le joueur et la partie, et la fiche de la notion vient du cache. Le lancement d'une partie lit le cours et ses questions dans le cache, et les erreurs du joueur, fraîches, en parallèle.

## Alternatives considered

- `use cache: remote` (cache partagé de la plateforme) : un aller-retour réseau par lecture, et un service de plus. Le cache mémoire suffit pour une salle de classe ; à reconsidérer si le cache par instance se montre insuffisant sur Vercel.
- `unstable_cache` ou mise en cache maison dans une `Map` : ancien mécanisme, ou invalidation à écrire soi-même et inconnue du routeur.
- Mettre en cache aussi les données de gestion : la page du professeur doit montrer ce qu'il vient d'écrire, et elle n'est ouverte que par lui.

## Consequences

- Mesures sur un build de production local (`next start`), médiane de 7 requêtes, cache chaud :

  | Route | Avant | Après |
  | --- | --- | --- |
  | `/c/[shareCode]` | 163 ms | 21 ms |
  | `/c/[shareCode]/cours` | 115 ms | 17 ms |
  | `/c/[shareCode]/cours/[lessonId]` | 113 ms | 14 ms |
  | `/c/[shareCode]/cours/[lessonId]/fiche` | 106 ms | 18 ms |
  | `/c/[shareCode]/jouer/[gameId]` | 58 ms | 10 ms |
  | `/c/[shareCode]/classement` | 103 ms | 12 ms |
  | `/bibliotheque` (visiteur) | 56 ms | 12 ms |
  | `POST /api/play/runs` | 278 ms | 110 ms |
  | `POST /api/play/answer` (choix ou temps écoulé) | 55 ms | 57 ms |
  | `POST /api/play/attempt` (essai faux) | 65 ms | 67 ms |

  Côté compte, mesuré directement contre Supabase (médiane de 9) : session et compte 112 → 55 ms, favoris 103 → 50 ms. « Mes cours » passe ainsi de quatre allers-retours en série à deux, la bibliothèque d'un compte de trois à deux.

  Une réponse reste à un aller-retour : vérifier le joueur et la partie avant de répondre ne peut pas se mettre en cache. Un essai juste en fait toujours deux (vérification, puis enregistrement), mais ne relit plus la notion en base. Depuis la bibliothèque, le clic sur une carte s'affiche sans nouvelle requête : la page est déjà préchargée.
- Un navigateur qui a déjà affiché une page de cours peut la remontrer jusqu'à 5 minutes après une modification (durée `stale` du routeur, qu'il faut à 5 minutes au moins pour que le préchargement emporte la page). Les parties, elles, tirent toujours les questions à jour, et le professeur voit sa modification aussitôt.
- Région : le projet Supabase est en Irlande (`eu-west-1`), mais les fonctions Vercel tournaient à Washington (`iad1`, valeur par défaut), si bien que chaque requête à la base traversait l'Atlantique. Mesuré sur le site déployé avant ce changement (médiane) : page du cours 612 ms, réponse 293 ms, lancement d'une partie 651 ms. `vercel.json` fixe désormais `regions: ["dub1"]` (Dublin), à côté de la base. Si le projet Supabase change de région, cette valeur doit suivre.
- Le cache est en mémoire, par instance de serveur. Sur Vercel, ce qui est gardé entre deux requêtes dépend du gestionnaire de cache de la plateforme ; le préchargement des liens et la parallélisation restent acquis.
- Toute nouvelle écriture sur un cours doit appeler `invalidateCourse` dans son service ; `src/lib/cache/invalidate.test.ts` le vérifie pour les écritures des questions, des notions et du cours.
- Les questions en cache gardent leur bonne réponse : ce cache ne quitte jamais le serveur, et l'invariant « pas de bonne réponse avant la réponse de l'élève » reste tenu par `toPublicQuestion` et le verdict.
