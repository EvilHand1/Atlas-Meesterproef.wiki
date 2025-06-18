# Product Biografie

Voor de meesterproef kregen wij de opdracht om voor Atlas 4045 een site te maken waarin de verhalen van Joodse gezinnen uit de Oosterparkbuurt worden verteld. De site is bedoeld om deze verhalen op een toegankelijke, respectvolle en visueel sterke manier over te brengen aan scholieren, buurtbewoners en andere geïnteresseerden, met als doel om herinnering en bewustwording levend te houden.

---

## Mijn leerdoelen

1. **Gestructureerd en professioneel werken**  
   Ik wil tijdens het project overzichtelijk en netjes te werk gaan, zodat de samenwerking met het team beter verloopt en de code begrijpelijk blijft.

2. **JavaScript beter begrijpen en bewust gebruiken**  
   Ik gebruik nu regelmatig AI voor JavaScript, maar wil daar minder afhankelijk van worden. Door zelf code te schrijven en te begrijpen wat ik doe, wil ik leren om mijn code eenvoudiger, overzichtelijker en doelgerichter te houden.

3. **Animeren met GSAP**  
   Ik wil GSAP graag leren en kijken of ik het op een goede manier kan toepassen in mijn meesterproef. Als dat niet lukt, verwerk ik het in mijn Weekly Nerd om er toch mee te oefenen.


---

## Week 1

### Opstart project
Maandag begon de week met het bekendmaken van de teams en hebben we onze opdracht beter bekeken. Alleen hadden we niet veel informatie gekregen op DLO, en die vrijdag daarvoor was de opdrachtgever er ook niet om de opdracht goed uit te leggen. Daarom hadden we direct een mail opgesteld en verstuurd om dinsdag af te spreken met een van de opdrachtgevers (Jaap), die op DLO stond aangegeven. Maar dinsdag hadden we nog steeds niks van hem gehoord, en kregen toen van iemand anders te horen dat hij er niks mee te maken had. Gelukkig kwam Joost van FDND woensdag wel langs, die er wel over ging, en kregen we meer verdieping in de opdracht, de context en wat de eisen waren.

Onze coach Declan, met wie we maandagmiddag meteen ons eerste gesprek hadden, Had ook al aangegeven dat als je geen of laat een reactie krijgt, je niet moet stilvallen. Zijn advies: begin alvast, ook zonder volledige briefing. Hierdoor hadden we wel al wat ideeën aan Joost kunnen voorleggen, en daar meteen feedback op gekregen: de focus moest vooral liggen op het verbeteren en vertellen van de verhalen.

### Voortgang  
We zijn samen gestart met een eerste debriefing en het opstellen van vragen richting de opdrachtgever. Ook hebben we een brainstormsessie gedaan in Miro, waarbij onze eerste ideeën zijn ontstaan en we hebben gekeken hoe we de data (de PDF met verhalen van gezinnen per adres) die we nu hebben, kunnen gebruiken. Verder hebben we gekeken naar de huidige website van Atlas 4045 en hoe zij daar gebruikmaken van de posters die rond mei ook in de wijk hangen. Joost gaf ook aan dat we ter inspiratie konden kijken naar de website van het [online Joods monument](https://www.joodsmonument.nl/nl/).

Op het vlak van leerdoelen heb ik deze week alvast de GitHub opgezet voor ons team. Ik stelde voor om GitHub Projects te gebruiken voor de planning in plaats van Trello, om zo meer structuur aan te brengen in onze samenwerking. Ook heb ik code conventions voorgesteld (zoals kebab-case voor CSS, camelCase voor JavaScript en Engelstalige benamingen) en deze vastgelegd in onze Google Docs-productbiografie, zodat we vanaf het begin duidelijkheid hadden over hoe we samenwerken.

(Later zijn we wel overgestapt naar een andere repository – een clone van het vak API – maar het gaf wel een goede basis om gestructureerd te starten.)

![github-projects](https://github.com/user-attachments/assets/e0b6dd08-040f-4f98-9fd5-2f5370d36eb5)

Na de GSAP-workshop had ik ook wat inspiratie opgezocht over wat je met scrollen kunt bereiken met GSAP. Ik had een aantal voorbeelden gevonden en deze ook als inspiratie gepresenteerd bij Ineke op vrijdag. [gsap scrolltrigger](https://codepen.io/isladjan/pen/abdyPBw)
![GSAP-scrol](https://github.com/user-attachments/assets/fc8cbda5-dfe0-4081-a478-3bf8f9c463f2)


### GSAP-workshop  
Deze week volgde ik ook de eerste GSAP-workshop bij Sanne, die werd gegeven bij FDND. We leerden de basisprincipes zoals .to(), .from() en het gebruik van timelines. De workshop hielp me om de basis goed te begrijpen door een paar oefeningen in een CodePen die al waren opgezet, maar ook doordat we leerden hoe je technieken kunt opzoeken in de GSAP-docs. Dit gaf mij een goede start in hoe we animaties kunnen inzetten voor scrollytelling en visueel betekenisvolle overgangen.

![Gsap-codepen](https://github.com/user-attachments/assets/e014eb27-7500-45bb-a5fe-189db7ef6d9b)

### Feedback  
**Ineke – vr 16 mei**  
- De zwart-wit stijl is passend en draagt bij aan de toon.  
- Focus liever op één verhaal goed uitgewerkt dan veel verhalen half.  
- Houd rekening met meerdere gezinnen per huis.  
- Informatie moet beknopt blijven, ook voor jonge gebruikers.  
- Denk na over koppeling met de fysieke wereld, bijvoorbeeld via QR-codes.

---

## Week 2

### Voortgang  
Deze week stond in het teken van het verbeteren van ons ontwerp en de eerste uitwerkingen in ontwerp en code. Mischa en ik begonnen maandag met het opzetten van een nieuwe repo, omdat we gebruik wilden maken van Liquid en een duidelijke structuur wilden aanbrengen in onze setup. Zo konden we daarna makkelijker samenwerken en bleef het project professioneel en overzichtelijk. We kozen ervoor om de repo van het vak API te clonen en daar aanpassingen op te doen.

Na het gesprek met Declan heb ik ook kort de Geolocation API getest in een CodePen. Dit was vrij eenvoudig, maar hebben we uiteindelijk niet toegepast in het eindresultaat, omdat er geen tijd meer voor was en deze taak rond de straatweergave bij Thijs lag.

![geolocation](https://github.com/user-attachments/assets/815fabd7-20f5-455f-9db3-5bef4daaa826)

Na de GSAP-workshop op dinsdag ben ik gestart met het bouwen van de header en de sidebar voor het filteren van straten. Hieraan werd later ook een kaart gekoppeld.

![header](https://github.com/user-attachments/assets/b27b2982-fcc3-4c86-9700-3019e48356c7)

Daarnaast heb ik de variabelen in de code opgezet, zoals font-sizes en kleuren. Helaas zijn deze niet door iedereen in het team overgenomen, maar ik heb ze zelf wel consequent gebruikt.

![var](https://github.com/user-attachments/assets/2b3ed41d-e770-4632-afbd-4744856e0acf)

### GSAP-workshop 2
De tweede GSAP-workshop van Cyd ging wat dieper in op GSAP-technieken. Het waren vooral muisgerelateerde opdrachten, zoals het veranderen van de kleur van een button op basis van waar je over de button hovert. Deze opdrachten waren wat lastiger en er kwam ook wat reguliere JavaScript bij kijken.

![GSAP-button](https://github.com/user-attachments/assets/9781e831-c95d-42c2-88dd-4d3561a2eeae)

### Feedback  
**Declan – ma 19 mei**  
- Ons idee is niet makkelijk uitbreidbaar.
- Kijken of je geolocation kan gebruik om door de straat te lopen (scrollen)

**Vasilis - do 22 mei**
- Werk een kort en een uitgebreid verhaal uit, om de uitersten te testen.

**Bert & Joost – ma 23 mei**'
- Content in de juist tijd plaatsen (passend svg gebruiken)
- Let op kleurgebruik dat het niet te vrolijk wordt.
- Denk na over de integratie met de echte locaties (bv. stolpersteine)

De belangerijkste feedback die ik hier heb meegenomen is het uiterste te nemen wat vasilis zei en heb toen 2 verhalen uitgewerkt in de docs. de week hierna hebben gekozen om eerst het lange verhaal uit te werken en hebben op het laatst het korte verhaal gebruikt voor de generiekere versie. 

---

## Week 3

### Voortgang 
Deze week was een wat kortere week door Hemelvaart, maar stond vooral in het teken van het verder uitwerken en visueel realiseren van de detailpagina met alle animaties daarop. Onze taakverdeling wees erop dat Christian en ik dit zouden oppakken, en vanaf deze week tot het einde hebben we hier samen in overleg naar gekeken.

![Ontwerp-Thijs](https://github.com/user-attachments/assets/56288ceb-e232-4618-b015-a52fdd131ed1)

Hiervoor hebben we gekeken naar het eerste ontwerp dat Thijs kort in Figma had gemaakt, en daarop voortgebouwd. Zo ben ik eerst aan de slag gegaan met hoe we via GSAP animaties kunnen gebruiken om het verhaal op een passende manier te versterken, zonder dat het te vrolijk of speels wordt. In Figma heb ik dit verduidelijkt met rode tekst en lijnen om mijn ideeën voor de animaties visueel te maken. Een van de sterkere visuele animaties die ik heb bedacht was het uitgaan van een lamp op het moment dat de familie werd opgepakt. Door het scherm op dat moment plots zwart te maken, hoopte ik de gebruiker meer in het verhaal te trekken. Hierop kreeg ik ook positieve feedback.

![animatie-figma](https://github.com/user-attachments/assets/4877fb9e-b235-4857-9d03-5fac532ffa17)

Samen met Christian heb ik gekeken naar de fonts, omdat hij als leerdoel had om beter te leren vormgeven. Ik heb hem daarin geholpen met mijn CMD-kennis. Na wat testen zijn we uitgekomen op een combinatie van twee fonts: “Noto Serif” voor de titels en interface-elementen, en “Merienda” voor de teksten in de verhalen, om de persoonlijke toon wat meer te versterken. (aan het eind van ons project hebben we deze na feedback toch nog veranderd.)

![font](https://github.com/user-attachments/assets/c4730b01-639e-46c1-bbc2-85d11dd6402f)

Daarna hebben we gekeken hoe we dit verhaal konden verdelen onder elkaar, en tegelijkertijd generieker konden maken. We zijn samen nog een keer het verhaal doorgelopen en hebben gekeken of we het begin en einde generiek konden opzetten, zodat Atlas 4045 deze structuur later ook bij andere verhalen kan hergebruiken. Dit hebben we eerst op papier gedaan, en daarna kort in Figma uitgewerkt. Vervolgens zijn we apart verder gegaan met het bouwen van de animaties: Christian werkte aan het eerste deel, ik aan het laatste.

![image](https://github.com/user-attachments/assets/7063c4d6-2299-4a6d-9373-c53db4a7c9ea)

### GSAP Code
Voor dat ik begon aan onze animatie had ik eerst nog een korte video serie op youtube bekeken over [GSAP-Scrolltrigger animaties](https://www.youtube.com/watch?v=WEky7V490Rs&list=PLMPgoZdlPumexxtvuPUB3TY7LExI1N_Xp&ab_channel=TheCodeCreative). Hierdoor begreep ik de basis veel beter en was het starten aan mijn eigen deel veel makkelijker.

```js
gsap.registerPlugin(ScrollTrigger);

gsap.to(".square", {
  x: 700,
  duration:3,
  // start when square2 is in view
  // scrollTrigger: ".square2",
  scrollTrigger: {
    trigger: ".square",
    // start: "top center", top cube, center view
    start: "top 60%",
    end: "top 40%",
    // end: () => `+=${document.querySelector(".square").offsetHeight}`,
    markers: true,
    toggleClass: "red",
  }
})
```

Hiervoor ben ik begonnen bij het deel waar de lamp uitgaat en er tekst tevoorschijn komt. Dit heb ik eerst in een CodePen uitgewerkt, voordat ik het in onze repo zette. Ten eerste was er nog geen gelinkte pagina voor het adres, en daarnaast leek het ons praktischer om het later samen met Christian het aan zijn deel toe te voegen.

![image](https://github.com/user-attachments/assets/f485c5d9-f639-490e-9033-ee8e397b784e)

```js
ScrollTrigger.create({
  trigger: ".scene-2",
  start: "top top",
  end: "bottom top",
  scrub: 4,
  pin: ".lamp-container",
  pinSpacing: false,
  markers: true,
  onUpdate: self => {
    const swingCount = 4;
    const swing = Math.sin(self.progress * Math.PI * 2 * swingCount) * 10;
    gsap.set(".lamp", { rotation: swing });
  }
});
```


### Feedback  
**Viktor – ma 26 mei**  
- Probeer de Database te faken door het in een json zelf te zetten.
- Makkelijker maken om tussen de huizen te navigeren. 

---

## Week 4

### Voortgang 
Deze week stond grotendeels in het teken van het verder uitwerken van de animaties en het visueel maken van het verhaal. Ik ben verder gegaan met het maken van de silhouetten in Illustrator en het omzetten naar SVG’s, zodat ze geschikt zijn voor gebruik in de animaties. Soms was een beeld lastig online te vinden of gewoon niet passend genoeg, dus heb ik ChatGPT gebruikt om gerichte prompts te genereren waarmee ik zelf geschikte visuals kon laten maken die het verhaal versterken. Zo was de trein te cartoonig en heb ik deze door GPT naar een passende laten omzetten.

![image](https://github.com/user-attachments/assets/69068e40-b1ba-4d05-87ea-dcdf97e49d53) 

We hebben ook deze week samen stilgestaan bij de belangrijkste punten die we richting het einde nog wilden aanpakken. Een daarvan was het generieker maken van de structuur van het verhaal, zodat deze later herbruikbaar is. Mischa heeft hiervoor de opzet aangepakt en Christian en ik hebben het begin en einde aangepast zodat die ook in andere verhalen ingezet kunnen worden.

![image](https://github.com/user-attachments/assets/02009af1-bd45-417f-acd7-bd8455f28c58)

Daarnaast heb ik me deze week verder gericht op het technisch uitwerken van de animaties. Hiervoor gebruikte ik timelines en scrub om een vloeiende animatie te maken. Ook dit weer in een codepen zodat ik snel kon experimenteren zonder conflicten met bestaande code.

```js
let tlCloud = gsap.timeline({
  scrollTrigger: {
    trigger: ".train-container",
    start: "top 80%",
    end: "top top",
    scrub: true,
    // markers: true,
  }
});

tlCloud
  .fromTo(".cloud-1", { opacity: 0, y: 80 }, { opacity: 1, y: -50, duration: 1 }, 0)
  .fromTo(".cloud-2", { opacity: 0, y: 80 }, { opacity: 1, y: -30, duration: 1 }, 0.2)
  .fromTo(".cloud-3", { opacity: 0, y: 80 }, { opacity: 1, y: -10, duration: 1 }, 0.4);

let tlTrain = gsap.timeline({
  scrollTrigger: {
    trigger: ".train-container",
    start: "top 80%",
    end: "top top",
    scrub: 3,
    // markers: true,
  }
});

tlTrain
  .to(".scene-3", { backgroundColor: "gray"}, 0)
  .to(".scene-4", { backgroundColor: "gray"}, 0)
  .fromTo(".train", { x: "100vw" }, { x: "-100vw" }, 0)


ScrollTrigger.create({
  trigger: ".train-container",
  start: "bottom 80%",
  end: "+=100% top",
  pin: ".cloud-container",
  pinSpacing: false,
  // markers: true
});
```

### Feedback  
**Joost – ma 2 juni**  
- Begin met een goede HTML/CSS basis voordat je gaat animeren.
- Content is belangrijker dan animatie.

**Vasillis**
- Zorg dat het generieker word maar behoud het gevoel door bv. sterk te spelen met zwart/wit zoals de lamp die uit gaat.

**Sanne**
- Laat zien wat wel uitgebreide verhalen zijn zodat die uitgewerkt kunnen worden, 
2e verhaal generieker.

---

## Week 5

### Eindfase & afronding  
Voor het afronden zijn Christian en ik eerst samen gaan kijken naar het samenvoegen van alle losse onderdelen van de animaties op de detailpagina tot één geheel. Daarna heb ik me gefocust op het controleren van de animaties, het oplossen van bugs, de responsiveness en het verbeteren van enkele visuele details zoals typografie en kleurgebruik, zodat alles goed op elkaar aansluit. Hiervoor heb ik verwezen naar de variabelen die we eerder hadden vastgelegd. Samen met het team hebben we de laatste punten doorgenomen en verwerkt in de eindversie. Tot slot hebben we ook nog gekeken naar wat we nog hadden kunnen doen als we meer tijd hadden gehad, en dit opgenomen in onze design rationale.

---

### Reflectie

### Reflectie Leerdoelen

