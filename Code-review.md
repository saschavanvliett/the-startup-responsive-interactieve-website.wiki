## Uitleg code review
Ik heb op 10 januari en op 19 januari een code review gedaan. Ik zal ingaan op de code review van 19 januari, omdat er voor deze iets meer uitleg nodig is. Ik heb namelijk voor drie medestudenten een code review gedaan. Zij hebben dit ook voor mij teruggedaan. Navigeer naar deze pagina: https://github.com/saschavanvliet/the-startup-responsive-interactieve-website/issues?q=is%3Aissue+is%3Aclosed als je wil zien welke exacte issues ik heb opgelost. 

Ik heb allereerst per persoon een validator gebruikt om de html te testen. Met een validator kan je misschien dingen vinden die je handmatig niet zo snel zou herkennen. Ik ben echter ook wel dingen in de uitslag tegengekomen die voor mijn gevoel niet volledig klopten.. Ik heb dus uiteindelijk alles bekeken en ik heb issues ingeschoten. 

### Akiko
> Validator

https://validator.w3.org/nu/?doc=https%3A%2F%2Fakikosophia.github.io%2Fthe-startup-responsive-interactieve-website%2F

Ik heb voor Akiko een paar issues ingeschoten en voornamelijk over de benaming van dingen. Soms heeft ze bijvoorbeeld een spatie te veel, maar na het bespreken hiervan bleek het dat dit kwam doordat de foto's foutief waren doorgestuurd vanuit de opdrachtgever. Daarnaast heb stonden sommige attributen soms ook niet in het goede element dus dit heb ik ook aangegeven in de issues.

### Lisa

> Validator

https://validator.w3.org/nu/?doc=https%3A%2F%2Fgithub.com%2Flisavanmansom%2Fthe-startup-website-bnr

Bij Lisa heb ik een beetje gelijksoortige issues als Akiko ingeschoten. Ook heb ik bij haar een css issue gemaakt waarin ik zei dat ze op alle buttons gebruik zou moeten maken van feedforward. Dit is erg prettig voor de eindgebruiker. Ik vond ook dat Lisa erg mooie Javascript code had en ik zag code die ikzelf nog nooit had gebruikt. 

Ik vond dit mooie code, omdat ze meerdere dingen achter elkaar in de haakjes had gezet. Dit zorgt voor een meer semantische code.

```js
  playradio.addEventListener("mouseover", hovered, false);
  playradio.addEventListener("mouseout", hoveredOut, false);
```

### Ruben

> Validator

https://validator.w3.org/nu/?doc=https%3A%2F%2Fgithub.com%2FRubenErhardt%2Fthe-startup-responsive-interactieve-website

Voor Ruben had ik al eerder issues ingeschoten in de eerste code review, maar ik had er toch aan de hand van de validator nog een paar gevonden. Bij hem was er namelijk ook een probleempje met een attribuut dat niet in een element hoorde en ik had ook nog even een designgerichte issue gemaakt. Voor de rest vond ik zijn code er mooi en semantisch uitzien.