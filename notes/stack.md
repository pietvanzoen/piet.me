---
title: My IndieWeb tech stack
unsplashImageId: yxZSAjyToP4
heroStyle: ribbon
date: 2022-11-21
slug: stack
featured: true
tags: dev
syndication:
 - https://indieweb.social/@pietvanzoen/109388597820862422

---

I run a single server for most of my projects. Here's the rundown of the stack and apps.

<!-- excerpt -->

## Server - "BMO"

* Linode VPS based in Frankfurt, DE (shameless [referral link](https://www.linode.com/lp/refer/?r=95348fe3c161d21c9b2508cd6bedda68b9580d9a) for free credit).
* Debian.
* Docker compose.
* [Caddy](https://caddyserver.com) via [caddy-docker-proxy](https://github.com/lucaslorentz/caddy-docker-proxy) for web server and auto-cert renewals.
* Healthchecks.io for cronjob monitoring.
* [rclone](https://rclone.org) backups to Dropbox.

## Apps

**Piet.me** ([source](https://github.com/pietvanzoen/piet.me))

* My own digital garden.
* [Eleventy](https://11ty.dev) static website.
* Build via GitHub actions and committed to `dist` branch.
* Cronjob on server pulls updates periodically.
* [Caddy file_server](https://caddyserver.com/docs/caddyfile/directives/file_server#file-server) mostly handles the rest.

**Updates**

* Short posts for piet.me/updates are Markdown files in the site repo.
* They used to come from [Dolphin](https://github.com/jeffkreeftmeijer/dolphin), a microblogger tool for cross posting to Twitter, Mastodon and GitHub. It's retired now.

**[Plausible](https://plausible.io)**

* Privacy friendly analytics.
* Self hosted ([docs](https://plausible.io/docs/self-hosting)) via docker compose.
* Sendgrid via [smtp relay](https://hub.docker.com/r/bytemark/smtp/).

**[Miniflux](https://miniflux.app)**

* Feed reader.
* Self hosted via docker compose (example [docker-compose.yml](https://github.com/miniflux/v2/blob/main/contrib/docker-compose/basic.yml)).
