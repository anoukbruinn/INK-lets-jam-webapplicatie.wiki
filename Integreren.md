# Deployment 

## Wat is deployment? 

Het is een term die we veel gebruiken bij software als alternatief voor het woord implementatie. Dat wil zeggen het installeren, instellen, testen en werkend krijgen van software. Software leveranciers speler hier vaak een speciale tools voor.

## Inleiding

Voor onze pagina gaan wij opzoek naar de juiste deployment voor onze website, deze keuze baseren wij aan de hand van het onderzoek dat wij hebben uitgevoerd. Dit onderzoek hebben wij uitgevoerd zodat we de juiste deployment voor onze website gebruiken. Hieronder is ons onderzoek en uiteindelijke conclusie weergegeven. 

## Onderzoekstappen

### SSR, SSG en CSR 

Allereerst hebben wij onderzoek gedaan naar deze vormen van deployment. De uitslag hiervan is hieronder weergegeven: 

1. **SSR** : SSR staat voor server site rendering. Bij server-side rendering wordt de webpagina voorbereid voor weergave door de server, niet door de browser van de gebruiker. In tegenstelling tot client-side rendering, waarbij de pagina wordt voorbereid voor weergave aan de kant van de gebruiker, gebeurt dit proces aan de serverzijde.  

<img width="500" alt="Scherm­afbeelding 2023-12-13 om 15 38 04" src="https://github.com/ArexanK/INK-back-to-static-site-generation/assets/112856687/c57b919e-d93f-4949-9306-f72d0fa6e340">



2. **SSG** : SSG staat voor Static Site Generation. 
Een Statische Website Generator is eigenlijk een tool die de originele bestanden verandert in webpagina's. Meestal wordt een SSG gebruikt in een ontwikkelmethode genaamd JAMstack (Javascript / API's / Markup, oftewel HTML).

<img width="500" alt="Scherm­afbeelding 2023-12-13 om 15 35 18" src="https://github.com/ArexanK/INK-back-to-static-site-generation/assets/112856687/3013e1f9-43ef-486f-952f-87b51796c346">


3. **CSR** : CSR staat voor Client site rendering. Bij CSR stuurt de webserver alle Javascript-code naar de computer of het apparaat dat de website aanvraagt. Vervolgens neemt de browser van dat apparaat het over. De browser begrijpt en voert de ontvangen Javascript-code uit, wat resulteert in het maken van de HTML die op het scherm verschijnt.

<img width="500" alt="Scherm­afbeelding 2023-12-13 om 15 35 46" src="https://github.com/ArexanK/INK-back-to-static-site-generation/assets/112856687/9227351b-fc4c-4cb9-a571-04e92a676674">

### Verschillen SSG en SSR 

Aan de hand van ons onderzoek bleek dat tussen SSR en CSR bij ons het beste SSR werkt. Wij hebben de verschillen tussen SSR en CSR onderzocht. 

Het grootste verschil tussen SSG en SSR zit hem in hoe ze webinhoud laten zien. Bij SSG worden webpagina's vooraf gemaakt tijdens het bouwen, waardoor statische HTML-bestanden ontstaan die aan gebruikers worden getoond. Aan de andere kant maakt SSR dynamisch HTML op de server telkens wanneer een gebruiker een verzoek doet.


## _Overwegingen_

### Argumenten voor 

1.  SEO. De snelheid en prestatievoordelen van SSG dragen bij aan een betere SEO doordat zoekmachines de gebruikerservaring en laadtijden als cruciale factoren beschouwen bij het bepalen van de rangschikking van websites in de zoekresultaten.
2.  Snelle laadtijd. Snelle laadtijden zorgen voor een directe en vlotte gebruikerservaring. Gebruikers zijn meer geneigd om op een website te blijven en de inhoud te verkennen wanneer pagina's snel laden. Dit resulteert in een hogere betrokkenheid, meer paginaweergaven en uiteindelijk een positief signaal voor zoekmachines dat de inhoud waardevol is.
3.  Eigen control over website. Er hoeft geen systeembeheerder aan de knoppen te zitten om de website aan te passen.
4. Beter perfomance op de website
5. Handige process van deployment

### Argumenten tegen 

1. statische sitegeneratoren (SSG) potentieel langer worden. De buildtijd wordt beïnvloed door verschillende factoren, zoals de omvang van de website, de complexiteit van de inhoud, het aantal pagina's en de hoeveelheid media-inhoud.
2. Niet geschrikt voor realtime. Statische sitegeneratoren (SSG) zijn over het algemeen niet geschikt voor real-time content updates of dynamische content die onmiddellijke wijzigingen vereist in reactie op gebruikersinteractie.

## Conclusie

Onze uiteindelijke conclusie is om te gaan werken met SSG. Deze keuze hebben wij gemaakt aan onder andere overleg met de docenten en ons onderzoek naar de juiste deployment.

We hebben een statische site generator gebruikt voor ons teamproject omdat onze website vooral statisch is. Dat betekent dat de meeste inhoud niet vaak verandert. Voor die dynamische stukken gebruiken we gegevens van een CMS. De statische site generator helpt ons om de website snel te maken en gemakkelijk te beheren, terwijl het CMS ons de flexibiliteit geeft om bepaalde delen regelmatig bij te werken

## Bronnen

* [Server site rendering](https://ferie.medium.com/what-is-the-server-side-rendering-and-how-it-works-f1d4bf9322c6) 
* [Static site generation](https://ferie.medium.com/what-is-the-the-server-side-rendering-and-how-it-works-aedffe41f8a6)
* [Google.com](https://www.google.com/?hl=nl)