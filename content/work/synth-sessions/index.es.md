+++
title = 'Synth Sessions'
position = 'Desarrollador Web Full Stack'
location = 'Nueva York, EE. UU.'
image = "synth-sessions.png"
date = 2019-07-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/synth-session'
tags = ['ReactJS','ToneJS','NexusUI','Rails API','JWTAuth']
practices = ['professional']
+++

Una aplicación web para improvisar con varios sintetizadores. Los usuarios crean una sesión y añaden uno o más módulos (por ahora, Mono Synth, Duo Synth y FM Synth). Pueden tocar cada uno con las teclas en pantalla o con el teclado de la computadora.

Tecnologías, paquetes y gems:

Front End

- React.js
- Tone.js
- nexusUI
- react-select

Back End

- API de Rails 5
- Autenticación con token JWT
- BCrypt
- Base de datos Postgres
- Serializador fast_jsonapi

Funciones principales

- Los usuarios no registrados pueden improvisar con sintetizadores, pero tienen que registrarse para guardar una sesión o los parámetros del sintetizador.
- La página de la sesión tiene un menú para agregar de 1 a 3 módulos distintos en cualquier momento.
- Los nombres de las sesiones y los módulos se pueden editar ahí mismo.
- Los parámetros de los módulos (ganancia, envolventes, armónicos, etc.) se pueden guardar en el backend y recuperar en otras sesiones.
