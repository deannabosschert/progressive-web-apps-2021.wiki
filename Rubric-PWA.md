# [Rubric Functional Programming](https://github.com/cmda-minor-web/course-20-21/blob/master/pages/progressive-web-apps-2021/assessment.md)
![screenshot of functional programming rubric](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/src/assets/img/documentation/rubric.png)

<details>
  <summary><strong>Table of Contents</strong></summary>

<!-- toc -->
- #### [〽️ Application of subject matter](#---application-of-subject-matter)
    + [1-2 ✅](#1-2)
    + [3-4 ✅](#3-4)
    + [5-6 ✅](#5-6--)
    + [7-8 ✅❓](#7-8)
    + [9-10 ❓](#9-10)
- #### [✅ Understanding](#--understanding)
    + [1-2 ✅](#1-2--)
    + [3-4 ✅](#3-4--)
    + [5-6 ✅](#5-6---1)
    + [7-8 ✅❓](#7-8---)
    + [9-10 ❓](#9-10--)
- #### [✅ Quality](#--quality)
    + [1-2 ✅](#1-2---1)
    + [3-4 ✅](#3-4---1)
    + [5-6  ✅](#5-6---)
    + [7-8 ✅](#7-8---)
    + [9-10 ❓](#9-10---1)

<!-- tocstop -->

</details>

<details>
  <summary><strong>Legenda</strong></summary>

- ✅: voldoende

- 〽️: aanvulling

- ❓: geen idee

- ❌: nog niet voldoende

</details>


# ✅ CSR vs SSR
Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API

### ✅ De applicatie kan zonder dat JavaScript in de browser aanstaat minimaal een overzichtspagina en detailpagina's tonen
Uiteraard.

### 〽️ Er zijn extra functionaliteiten server-side uitgewerkt; code wordt gedeeld op de client en de server; met client side JavaScript is de applicatie progressively enhanced
Ik heb eigenlijk geen client-side JS toegevoegd; een daadwerkelijk nuttige toevoeging kon ik niet echt op komen.

***

# ✅ Service Worker
Je begrijpt hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren.


### ✅ Er is een Service Worker geïmplementeerd; Enkele statische bestanden worden gecached en geserveerd door de Service Worker. Er wordt een Offline pagina geserveerd
Is implemented, bestanden worden gecached en geserved door de SW, offline pagina wordt geserveerd.

### ✅ De applicatie werkt (gedeeltelijk) offline en geeft hiermee een 'instant' gevoel aan de gebruiker; het is voor de gebruiker steeds duidelijk of de applicatie een offline of online state heeft
De applicatie werkt offline, maar er wordt geen duidelijke state getoond.

***


# 〽️ Critical Render Path
Je begrijpt hoe de critical render path werkt, en hoe je deze kan optimaliseren

### ✅ Er zijn enkele voor de hand liggende optimalisaties doorgevoerd om de critical render path te optimaliseren en hiermee de runtime en/of perceived performance. Je begrijpt wat de termen; First view, Repeat view, Perceived performance, Runtime performance, Time To Interaction, en Time to first byte betekenen en kan ze op jouw werk toepassen.
Ik heb de voor de hand liggende optimalisaties doorgevoerd; server side rendering, font display swap, caching, layout shift voorkomen etc.

- First view is de allereerste load van een pagina; wanneer de gebruiker voor het eerst de website opent       
- Repeat view is de viewsnelheid wanneer de gebruiker terugkeert.            
- Perceived performance is hoe de laadtijd aanvoelt voor de gebruiker (al zou het 20 sec runtime zijn, kan nog steeds <1 sec perceived zijn bij wijze van spreken).     
- Runtime performance is de full laadtijd van de website.      
- Time to interaction is de tijd dat het duurt voordat de gebruiker kan interacten met je website in full.  (Time to interactive is the amount of time it takes for the page to become fully interactive)   
- Time to first byte is de tijd dat het duurt voordat de eerste byte binnenkomt.    

### ✅ Er is dusdanig veel moeite in het optimaliseren van de critical render path gestopt dat de applicatie perfecte scores haalt in de audit tools; Er is voorbij gegaan aan de opdracht
De applicatie haalt perfecte scores in zowel de desktop- als de mobile edit. 

# ✅ Docs
Zoals je ziet is er wat extra tijd gestoken in het schrijven van de wiki-pagina's ter ondersteuning, de enige issue is misschien de crossover van Nederlandse taal en Engelse taal maar ik ga ervanuit dat de meeste Nederlandse developers bilingual zijn :)

Ik had het liefste nog een actor diagram oid getoond maar dat red ik niet qua tijd 💔 


***


![groenebal](https://media.tenor.com/images/0654487856adee7ac9d5650ee9596f06/tenor.gif)
