+++
title = 'Synth Sessions'
position = "Développeur web full stack"
location = "New York, États-Unis"
image = "synth-sessions.png"
date = 2019-07-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/synth-session'
tags = ['ReactJS','ToneJS','NexusUI','Rails API','JWTAuth']
practices = ['professional']
+++

## Application de jam multi-synthétiseurs

Une application web pour improviser avec plusieurs synthétiseurs. Les utilisateurs créent une session et ajoutent un ou plusieurs modules (pour l'instant un Mono Synth, un Duo Synth et un synthé FM). Ils peuvent jouer de chacun avec les touches à l'écran ou avec un clavier d'ordinateur.

Technologies, paquets et gems :

Front-end :

- React
- Tone.js
- nexusUI
- react-select

Back-end :

- API Rails 5
- Authentification par jeton JWT
- BCrypt
- Base de données Postgres
- Sérialiseur fast_jsonapi

Fonctionnalités principales :

- Les utilisateurs non inscrits peuvent jouer seuls avec les synthés, mais sont invités à s'inscrire pour enregistrer une session ou des paramètres.
- La page d'une session affiche un menu pour ajouter à tout moment de 1 à 3 modules de synthétiseur différents.
- Les noms des sessions et des modules se modifient directement dans la page.
- Les paramètres des modules (gain, enveloppes, harmoniques, etc.) peuvent être enregistrés un par un dans le back-end et rappelés dans une autre session.
