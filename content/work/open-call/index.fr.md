+++
title = 'Open Call'
position = "Développeur web full stack"
location = "New York, États-Unis"
image = "open-call.jpg"
date = 2019-04-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/open-call'
tags = ['ReactJS','Rails API','JWT','AWS S3']
practices = ['professional']
+++

Une application web où des artistes soumettent des œuvres aux appels à candidatures d'institutions. Il y a deux types d'utilisateurs, les artistes et les organisations. Les artistes s'inscrivent, ajoutent leurs œuvres à des portfolios et en envoient des images à un appel. Les organisations s'inscrivent, publient des appels, examinent les candidatures et choisissent un finaliste pour chacun.

Développé à [@flatiron-school](https://github.com/flatiron-school) avec [@wrfeng](https://github.com/wrfeng).

## Technologies, paquets et gems

Front-end

- React.js

Back-end

- API Rails 5
- Authentification par jeton JWT
- BCrypt
- Base de données Postgres
- Sérialiseur fast_jsonapi
- AWS S3

## Fonctionnalités principales

- Les utilisateurs non inscrits peuvent voir tous les appels en cours sur la page d'accueil.
- Les artistes et les organisations ont chacun leur propre parcours d'inscription.
- Les artistes peuvent ajouter des images de leurs œuvres, avec des métadonnées. Elles sont classées dans des groupes appelés portfolios.
- Les organisations peuvent publier un appel à l'aide d'un formulaire, avec une date limite.
- Les artistes peuvent candidater une fois à chaque appel.
- Les artistes envoient une sélection d'images déjà présentes dans leurs portfolios.
- Les organisations choisissent le finaliste de chacun de leurs appels.
