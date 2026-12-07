---
title: "Why I set up a VPS for VomerLabs"
description: "Why I wanted my own server for VomerLabs, how I secured it, and what I learned running NetBird and Dokploy on the same VPS."
publishedAt: 2026-12-06
tags: [VPS, Self-hosting, Docker, NetBird, Dokploy]
draft: false
---

I’ve run a VPS before. This time, I wanted a place to deploy the apps and services I’m building for VomerLabs. I use [vomerlabs.com](https://vomerlabs.com) to share what I’m working on, and the VPS gives me somewhere to run those projects when they’re ready to go online.

## Security Setup

Here are the things I've done to secure my VPS. This is to prevent attackers gaining access to my server.

1. Update system and packages
2. Create a new admin user account
3. Setup and harden SSH access
4. Disabling root access
5. Configure the firewall using UFW(Uncomplicated Firewall)
6. Change the SSH port and allow only required ports that we need.
7. Disable password login
8. Install Fail2ban. This blocks malicious login attempts and ban the IP's trying to access the server.

## Netbird

To further secure my VPS I have installed Netbird, an open source and self hosted alternative for Tailscale. NetBird is a Zero Trust networking platform that builds private, peer-to-peer mesh networks using WireGuard. It connects devices, users, and services across different locations without opening firewall ports or managing complex VPN gateways.

## Dokploy

Since I didn't want to manually deploy or configure my projects in docker, nginx, or apache. I opted to use Dokploy.

Dokploy is an open-source, self-hosted Platform as a Service (PaaS) used to deploy, manage, and scale applications and databases on your own servers. It provides a dashboard similar to Vercel or Heroku.

Dokploy also comes with Traefik. Traefik is a reverse proxy and load balancer, it automatically discovers services and dynamically routes network traffic without manual restarts. It also provides SSL certificates through providers llike Let's Encrypt.

## Issues I've ran in setting up Netbird and Dokploy

It took me a while to setup Netbird. Since Netbird also uses Traefik for it's reverse proxy and other things. The port is not available because we've already used that port in the Dokploy installation. What I did was change the configuration of Netbird to use the existing network in Dokploy called dokploy-network so both can use the port 80 and 443.

Since I wanted to secure my Netbird application, I wanted to install Authentik which is a self hosted IdP or identity provider. I needed to manually install or enable the reverse proxy feature in Netbird and setup my DNS records for my domain for the proxy. Some of the installation instructions in the documentation are straightforward and some I needed to researh and find answers to my problems.

One more issue is that dokploy-traefik (docker container) doesn't have a fixed IP address, every time you do something with Dokploy it changes the IP address of the container. So the fixed was you need to create a bridge network and attach the dokploy-traefik with a static IP.

```
docker network create --driver bridge --subnet 172.xx.x.x/24 traefik-proxy
docker network connect --ip 172.xx.x.x traefik-proxy dokploy-traefik
```

And in your docker compose:

```
services:
  app:
    networks:
      - dokploy-network
      - traefik-proxy
  extra_hosts:
    - "address:172.xx.x.x"

networks:
  dokploy-network:
    external: true
  traefik-proxy:
    external: true
```

## What's next

Now that everything is working I can now deploy whatever application, services, and projects that I want. For now there are 2 projects that are scheduled for deployment.
