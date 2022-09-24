For the web server, ideally we want to use a Linux distribution that is:

* Stable (it should change as little as possible once we have developed the site)
  * Many users, large community + (optionally) backing by a coorporation
  * Quite old already, proven stability

* Secure, we should find an automatic way to install security updates
* Easy to install and set up
* Free

## Linux candidates

From https://w3techs.com/technologies/details/os-linux I would think there are only three candidates: Ubuntu, Debian & CentOS

### Ubuntu
* Created in 2004
* Long term support versions are supported for 5 year (+5 year of security updates if you register/pay)
* Initially created for novice users, so a little easier to use than the other two distributions
* Backed by Canonical (who are still struggling a little bit to find a stable source of earnings)

### Debian
* Created in 1994
* Versions are supported for 3 years (new features) + 2 years (only security upgrades)
* Less focus on user friendliness (see eg https://www.quora.com/Why-do-people-say-Debian-Linux-is-not-beginner-friendly)
* Backed by many large companies https://www.debian.org/partners/

### CentOS
* Created in 2004
* Dead as of 2020 ? https://en.wikipedia.org/wiki/CentOS


Additionally, we could decide to run the server software (nodejs + video encoders if we use these) in docker containers and only use the linux distribution to run these dockers. This would make it possible to also run the website under windows. We could host the docker images somewhere public, and ideally the docker software should also be quite stable.

### Docker
* Created in 2011
* Theoretically the docker containers are supported indefinitely (although of course, these are also linux distributions, so they should also receive security updates?)
* Can be run in windows
* Docker is a for-profit company, although (most/all?) of the docker software seems open source https://github.com/moby/moby