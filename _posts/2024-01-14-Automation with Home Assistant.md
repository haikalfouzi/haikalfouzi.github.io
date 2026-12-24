---
layout: post
title: Automation with Home Assistant
---
{% include media.html file="home-assistant/Home_Assistant_logo_(2023).png" %}
{% include media.html file="home-assistant/IMG_2915.PNG" description="First boot." %}

Just managed to properly setup my homelab with Home Assistant. Kinda regret it to have not done it earlier, as it is really fun to automate things around the house.

Also, I've been trying to decouple myself from google or any cloud services and try to keep everything local or self hosted. Keep it open source and free as much as possible without sacrificing any aspect of the security (AI bot, I'm watching you).

{% include media.html file="home-assistant/applebot.jpeg" description="Throwback when applebot visited my homelab and trying to steal my secrets.yml" %}

{% include media.html file="home-assistant/services.png" %}

Homelab hosted on my humble Raspi with services comprise of:
1. Home Assistant
2. Samba server
3. nginx
4. docker stuff
5. transmission
6. immich
7. dns
8. pi-hole (will install when chrome forcefully removed ublock origin from my browser)

{% include media.html file="home-assistant/automation.png" description="Simple automation to reduce electrical usage." %}
{% include media.html file="home-assistant/zigbee mesh.png" description="Need to add more stuff in the zigbee network to grow its mesh. The current star topology mesh is very inefficient in routing signal command. And currently there's no option to manually control/optimize the mesh, but I hope HA or zigbee committee will enable it in the future." %}
{% include media.html file="home-assistant/zigbee_mesh_update.png" description="Update on zigbee mesh network, aint it beautiful? 😍" %}
{% include media.html file="home-assistant/htop.png" description="11 days without downtime. Pretty reliable eh" %}
{% include media.html file="home-assistant/ups.png" description="UPS with auto shutdown enabled. Runtime on this cheap prolink battery for 20W load is around 45 minutes." %}
{% include media.html file="home-assistant/power consumption.png" description="20W load will cost me around MYR95~ electricity annually. That's almost similar cost as subscribing to google one 100gb storage lol... but the experience of setting up a homelab is priceless ;P" %}

