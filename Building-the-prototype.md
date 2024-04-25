# <img width="3%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/48c16650-8248-43c0-b055-1db0106e5234"> Prototype

### 04/04/2024 

<p>After a day's rest, I immediately started sketching out the flow using VS Code. I had two options: either work with individual pages or dynamically change everything. I opted for the latter and decided to see how far I could go with data-show and data-hide, which I had used during the Browser Technology course, in order to convey the process effectively to the user.</p>

## <img width="2.5%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/48c16650-8248-43c0-b055-1db0106e5234"> Values and Options 

<p>Because Petra is detail-oriented, I decided to give her the option to determine which clothing item she registers herself. That's right, I decided to implement a functionality that allows the user to add their own clothing. Of course, I want to make the registration process as logical as possible through categories and values. I'm still determining what the form will consist of, but for now; these following categories should do:</p>

<ul>
<li><b>Casual</b>(Standard clothing. Something you can wear without standing out too much.)</li> 
<li><b>Zakelijk</b>(For business-related occasions.)</li> 
<li><b>Feestelijk</b>(For parties and other kind of festivities. Where it's all ABOUT standing out.)</li> 
<li><b>Begrafenis</b>(For funerals, as dark as that sound! If we're being inclusive, we've got to include the unordinary.)</li> 
<li><b>Geen voorkeur</b>(No preference. She can wear whatever she wants.)</li> 
</ul>

### HTML

```HTML
<body id="choosing">
    <div id="overzichtKleding"></div>

    <div id="welkomBericht">
        <p role="text" aria-live="assertive">Welkom, Petra. Ik help je graag met het opstellen van je outfit. Je kunt navigeren door naar links te vegen
            om omhoog te gaan en naar rechts om omlaag te gaan.</p>
        <h2 role="text">Waar is de gelegenheid voor? Navigeer onderin naar de volgende items</h2>
        <ul role="list" id="gelegenheid">
            <li role="listitem"><button id="casualButton" data-value="casual" aria-label="Casual. Iets allerdaags maar nog wel stijlvol"
                    type="button">Casual</button></li>
            <li role="listitem"><button id="zakelijkButton" data-value="zakelijk"
                    aria-label="Zakelijk. Voor functionele gesprekken of beroepszaken" type="button">Zakelijk</button>
            </li>
            <li role="listitem"><button id="feestelijkButton" data-value="feestelijk"
                    aria-label="Feestelijk. Kleding voor vieringen en feesten" type="button">Feestelijk</button></li>
            <li role="listitem"><button id="begrafenisButton" data-value="begrafenis"
                    aria-label="begrafenis. Kleding voor uitvaarten of dergelijke ceremonies"
                    type="button">Begrafenis</button></li>
            <li role="listitem"><button id="nietRelevantButton" data-value="niet-relevant"
                    aria-label="Geen-voorkeur. Alle kledingstijlen beschikbaar" type="button">Niet relevant</button>
            </li>
        </ul>
    </div>

    <div id="kledingKeuze" style="display: none;">
        <h2 id="kledingTekst"></h2>
        <ul id="kledingLijst"></ul>
        <p id="keuzeTekst"></p>
    </div>

    <script src="script.js"></script>
</body>
```

### What it looks like live:

<img width="847" alt="Scherm­afbeelding 2024-04-25 om 03 41 06" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/e2a1b793-ab8a-44c9-9633-e0527e9740cd">


### Script 

```JS
document.addEventListener("DOMContentLoaded", function () {
  var casualButton = document.getElementById("casualButton");
  var zakelijkButton = document.getElementById("zakelijkButton");
  var feestelijkButton = document.getElementById("feestelijkButton");
  var begrafenisButton = document.getElementById("begrafenisButton");
  var nietRelevantButton = document.getElementById("nietRelevantButton");

  casualButton.addEventListener("click", function () {
    beginMetKleding("casual");
  });

  zakelijkButton.addEventListener("click", function () {
    beginMetKleding("zakelijk");
  });

  feestelijkButton.addEventListener("click", function () {
    beginMetKleding("feestelijk");
  });

  begrafenisButton.addEventListener("click", function () {
    beginMetKleding("begrafenis");
  });

  nietRelevantButton.addEventListener("click", function () {
    beginMetKleding("niet-relevant");
  });

  // Voeg event listeners toe om focus te detecteren voor kledingopties
  var kledingLijst = document.getElementById("kledingLijst");
  kledingLijst.addEventListener("focusin", function (event) {
    var target = event.target;
    if (target.tagName === "BUTTON") {
      speakText(target.textContent);
    }
  });
});
```







