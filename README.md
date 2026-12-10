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

| Film | id TMDB | Note TMDB (`vote_average`) |
|---|---|---|
| Inception | 27205 | ≈ 8.4 |
| Django Unchained | 68718 | ≈ 8.2 |
| Shutter Island | 11324 | ≈ 8.2 |
| Les Infiltrés | 1422 | ≈ 8.2 |
| Arrête-moi si tu peux | 640 | ≈ 8.0 |
| Le Loup de Wall Street | 106646 | ≈ 8.0 |
| Titanic | 597 | ≈ 7.9 |
| The Revenant | 281957 | ≈ 7.5 |

Les trois films les mieux notés sont **Inception**, puis **Django Unchained** et **Shutter Island**
(Les Infiltrés est juste derrière, les notes bougent un peu avec les votes).

**Exercice 7** : la documentation se publie depuis Postman : sur la collection, **⋯ > View documentation > Publish**.
Postman donne alors une URL publique du type `https://documenter.getpostman.com/view/...`.
Pour vérifier qu'elle est bien publiée, on ouvre cette URL dans une fenêtre de navigation privée (sans être connecté à Postman) :
si la page de documentation s'affiche, elle est accessible depuis le web.

Lien de la documentation publiée : _à ajouter après la publication_
