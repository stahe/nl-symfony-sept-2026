# Stapsgewijze inleiding tot het webframework [Symfony]

**De cursus is hier online beschikbaar: [https://stahe.github.io/nl-symfony-sept-2026/](https://stahe.github.io/nl-symfony-sept-2026/)**

## Auteur

De cursus en alle bijbehorende code zijn geschreven door **Claude**, de AI van Anthropic, de **enige auteur**, in opdracht van Serge Tahé (september 2026).

## Overzicht

Deze cursus is een stapsgewijze gids voor het bouwen van een MVC-webapplicatie met het framework **Symfony 8.1** en de taal **PHP 8.4**. De HTML-pagina's worden door de server gegenereerd met **Twig**-views, zonder JavaScript-framework aan de clientzijde. Gegevenstoegang verloopt via de ORM **Doctrine**.

Ze is een bewerking van de cursus [Stapsgewijze inleiding tot het webframework [Laravel](https://stahe.github.io/nl-laravel-sept-2026/)]—die zelf is gebaseerd op de cursussen over [Flask](https://stahe.github.io/nl-flask-sept-2026/), [Spring MVC](https://stahe.github.io/nl-springmvc-sept-2026/), [ASP.NET Core MVC](https://stahe.github.io/nl-aspnetcoremvc-sept-2026/) en [NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/). De voorbeelden hebben dezelfde nummers en behandelen dezelfde onderwerpen: u kunt de frameworks voorbeeld voor voorbeeld met elkaar vergelijken.

## Inhoud

| Hoofdstuk | Onderwerpen | Voorbeelden |
|---|---|---|
| Acties, routing, antwoorden | routes (`#[Route]`), controllers, antwoorden, redirects, servicecontainer | 01 tot 06 |
| Het model van de actie | verzoekparameters, argument resolvers, validatieconstraints, POST-verzoeken | 07–12 |
| De view en zijn model | Twig, templates, macro's, extensies, Form-component, validatie, Post/Redirect/Get, CSRF-bescherming | 13–21 |
| Internationalisering | een applicatie in het Frans en het Engels (YAML-woordenboeken, ICU-berichten) | 22 |
| Gegevensbereiken | request, sessie, cache, cookies | 23 |
| De levenscyclus van een verzoek | kernel-gebeurtenissen, listeners, argument resolvers, foutpagina's | 24 |
| Authenticatie en autorisatie | firewall, JWT-authenticator in een cookie, rollen, CAPTCHA, rate limiting | 25–27 |
| Gelaagde architectuur | web / bedrijfslogica / DAO met Doctrine en MySQL | 28 |
| Casus | **RdvMedecins**, een applicatie voor het plannen van medische afspraken, bestand voor bestand toegelicht | - |

De casus `rdvmedecins2-symfony` beheert drie rollen (beheerder, artsen, patiënten): agenda's, boekingen, beheer van artsen en cliënten, het aanmaken van accounts met CAPTCHA-bescherming en een Franstalige/Engelstalige interface. Ze gebruikt dezelfde database `dbrdvmedecins2` als de andere versies van de applicatie.

## Vereisten

- PHP 8.4 of nieuwer (extensies `intl`, `mbstring`, `openssl`, `pdo_mysql`);
- Composer 2;
- MySQL 8 of MariaDB (Laragon onder Windows);
- Visual Studio Code met de extensies PHP Intelephense, Twig Language 2 en YAML;
- curl.

De broncode kan van de website van de cursus worden gedownload. De mappen `vendor` zijn daar niet bijgevoegd: `composer install` maakt ze aan—één in de map `exemples` en één in de map `rdvmedecins2-symfony`.
