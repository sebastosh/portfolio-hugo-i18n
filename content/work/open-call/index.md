+++
title = 'Open Call'
position = 'Full Stack Web Developer'
location = 'New York City, USA'
image = "open-call.jpg"
date = 2019-04-01T00:00:00-07:00
repo = 'https://github.com/sebastosh/open-call'
tags = ['ReactJS','Rails API','JWT','AWS S3']
practices = ['professional']
+++

A web app where artists submit work to open calls from institutions. There are two types of users, artists and organizations. Artists sign up, upload their artworks into portfolios, and submit images from them to an open call. Organizations sign up, post open calls, review the submissions, and pick a finalist for each call.

Built at [@flatiron-school](https://github.com/flatiron-school) with [@wrfeng](https://github.com/wrfeng).


## Key Technologies, Packages, and Gems

Front End

- React.js

Back End

- Rails 5 API
- JWT token authentication
- BCrypt
- Postgres database
- fast_jsonapi serializer
- AWS S3

## Core Features

- Unregistered users can view all active open calls on the front page.
- Artists and organizations each have their own signup flow.
- Artists can upload and add metadata to images of their artwork. They are stored in groups called portfolios.
- Organizations can publish an open call with a form, including a deadline.
- Artists can apply once to each open call.
- Artists submit a selection of pre-uploaded portfolio images.
- Organizations choose the finalist for each of their open calls.
