# TP - Utilisation d'une API (TMDB avec Postman)

Exercices sur l'API [TMDB](https://developer.themoviedb.org/docs) faits avec Postman.

## Utiliser la collection

1. Dans Postman : **Import** puis choisir `TMDB.postman_collection.json`.
2. Ouvrir la collection, onglet **Variables**, et remplacer `COLLER_LA_CLE_API_ICI` par sa clé API TMDB.
3. Lancer les requêtes dans l'ordre des exercices.

Chaque requête a une description : c'est elle qui sert de documentation quand Postman la génère.

## Requêtes utilisées

| Exercice | Requête |
|---|---|
| 1.1 Recherche par titre | `GET /search/movie?query=Inception` |
| 1.2 Filtres multiples | `GET /discover/movie?primary_release_year=2010&vote_average.gte=7.5&vote_count.gte=1000&sort_by=vote_average.desc` |
| 2 Détails d'un film | `GET /movie/27205?append_to_response=credits` |
| 3 Recherche d'un acteur | `GET /search/person?query=Leonardo DiCaprio` |
| 4 Filmographie | `GET /person/6193/movie_credits` |
| 5 Films populaires | `GET /movie/popular?page=1` et `page=2` (20 films par page, donc 2 pages pour en avoir 30) |
| 6 Notes des films d'un acteur | `/search/person`, `/person/6193/movie_credits`, puis `GET /movie/{id}` pour chaque film |

## Réponses

**Exercice 1.1** : la recherche « Inception » renvoie plusieurs résultats, le film de 2010 a l'id TMDB **27205**.

**Exercice 2** : `/movie/27205` donne le titre, la date de sortie (2010-07-15), le synopsis (`overview`), la durée, les genres, la note et, grâce à `append_to_response=credits`, la liste des acteurs.

**Exercice 3** : Leonardo DiCaprio a l'id TMDB **6193**.

**Exercice 6** : films comparés (ids récupérés dans `movie_credits`) :

| Film | id TMDB | Note TMDB (`vote_average`) | Votes (`vote_count`) |
|---|---|---|---|
| Inception | 27205 | 8.373 | 40 965 |
| Django Unchained | 68718 | 8.194 | 29 128 |
| Shutter Island | 11324 | 8.194 | 26 980 |
| Les Infiltrés | 1422 | 8.160 | 17 067 |
| Le Loup de Wall Street | 106646 | 8.027 | 27 110 |
| Arrête-moi si tu peux | 640 | 7.978 | 18 013 |
| Titanic | 597 | 7.900 | 28 229 |
| The Revenant | 281957 | 7.543 | 20 050 |

Notes relevées via `GET /movie/{id}` le 10/12/2026.

Les trois films les mieux notés sont **Inception** (8.373), puis **Django Unchained** et **Shutter Island**
(8.194 chacun, Django a plus de votes). Les Infiltrés est juste derrière (8.160) ; les notes bougent un peu avec les votes.

**Exercice 7** : la documentation se publie depuis Postman : sur la collection, **⋯ > View documentation > Publish**.
Postman donne alors une URL publique du type `https://documenter.getpostman.com/view/...`.
Pour vérifier qu'elle est bien publiée, on ouvre cette URL dans une fenêtre de navigation privée (sans être connecté à Postman) :
si la page de documentation s'affiche, elle est accessible depuis le web.

Lien de la documentation publiée : https://documenter.getpostman.com/view/60817257/2sBYPy1WPg

Vérification : ouverte sans être connecté à Postman, l'URL renvoie bien la page « TP API TMDB » (HTTP 200).
L'URL est donc publiée et accessible depuis le web.
