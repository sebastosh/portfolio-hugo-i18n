+++
title = 'Open Call'
position = 'Desarrollador Web Full Stack'
location = 'Nueva York, EE. UU.'
image = "open-call.jpg"
date = 2019-04-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/open-call'
tags = ['ReactJS','Rails API','JWT','AWS S3']
practices = ['professional']
+++

Una aplicación web donde los artistas envían obra a convocatorias de instituciones. Hay dos tipos de usuarios: artistas y organizaciones. Los artistas se registran, suben sus obras a portafolios y envían imágenes de ellos a una convocatoria. Las organizaciones se registran, publican convocatorias, revisan los envíos y eligen un finalista para cada una.

Desarrollado en [@flatiron-school](https://github.com/flatiron-school) con [@wrfeng](https://github.com/wrfeng).

## Tecnologías, paquetes y gems

Front End

- React.js

Back End

- API de Rails 5
- Autenticación con token JWT
- BCrypt
- Base de datos Postgres
- Serializador fast_jsonapi
- AWS S3

## Funciones principales

- Los usuarios no registrados pueden ver todas las convocatorias activas en la página principal.
- Artistas y organizaciones tienen cada uno su propio proceso de registro.
- Los artistas pueden subir imágenes de sus obras y añadirles metadatos. Se guardan en grupos llamados portafolios.
- Las organizaciones pueden publicar una convocatoria con un formulario, con fecha límite.
- Los artistas pueden postularse una vez a cada convocatoria.
- Los artistas envían una selección de imágenes que ya están en su portafolio.
- Las organizaciones eligen al finalista de cada una de sus convocatorias.
