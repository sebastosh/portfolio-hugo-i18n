+++
title = 'Synth Sessions'
position = 'Full Stack Web Developer'
location = 'New York City, USA'
image = "synth-sessions.png"
date = 2019-07-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/synth-session'
tags = ['ReactJS','ToneJS','NexusUI','Rails API','JWTAuth']
practices = ['professional']
+++

## Multi-synthesizer jamming sessions app

A web app for jamming with several synthesizers. Users create a session and add one or more synth modules (currently a Mono Synth, a Duo Synth, and an FM synth). They can play each one with the on-screen keys or with a computer keyboard.

Key Technologies, Packages, and Gems:

Frontend:

- React
- Tone.js
- nexusUI
- react-select

Backend:

- Rails 5 API
- JWT token authentication
- BCrypt
- Postgres database
- fast_jsonapi serializer
  
Core Features:

- Unregistered users can jam solo with synths but are asked to sign up when saving a session or synth parameters.
- A session show page displays a menu to add 1 to 3 different synthesizer modules at any time.
- Session and module names can be edited inline.
- Module parameters (gain, envelopes, harmonics, etc.) can each be saved to the backend and restored in later sessions.