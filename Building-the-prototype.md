# <img width="3%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/48c16650-8248-43c0-b055-1db0106e5234"> Prototype

### 04/04/2024 

<p>After a day’s rest, I began sketching the flow in VS Code. I had two options: use separate pages or dynamically update content. I chose the dynamic route, using data-show and data-hide—techniques I learned in my Browser Technology course—to guide the user through the process.</p>

## <img width="2.5%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/48c16650-8248-43c0-b055-1db0106e5234"> Values and Options 

Since Petra is very detail-oriented, I decided to let her choose which clothing items to register herself. To make this process logical, I organized it into categories. Currently, these categories include:

- **Casual**: Everyday clothing, low-key and unobtrusive.
- **Zakelijk**: For business or professional settings.
- **Feestelijk**: For parties and festive occasions where standing out is key.
- **Begrafenis**: For funerals—an inclusive option, even for somber events.
- **Geen voorkeur**: No specific preference; she can wear anything she likes.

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

<p>This code sets up event listeners for buttons that represent different clothing categories (casual, business, festive, funeral, and no preference). Once the DOM is loaded, each button gets a click event that calls the <b>beginMetKleding()</b> function with the selected category as an argument. Additionally, a focus event listener on the clothing list triggers the <b>speakText()</b> function, which reads the button’s text aloud, supporting users who use screen readers or other assistive tools.</p>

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

### The `BeginMetKleding(Gelegenheid)`Function 

This code initializes an array called `gemaakteKeuzes` and an initially empty variable `huidigKledingType`. The function `beginMetKleding(gelegenheid)` takes an occasion as a parameter. Inside this function, it hides the welcome message (`welkomBericht`) and shows the clothing selection interface (`kledingKeuze`). It then calls `toonKledingType()` and `toonOverzichtKleding()` to display the clothing type and an overview of available options. Finally, `speakText()` is called to prompt the user to choose from the options at the bottom of the interface.

```JS
var gemaakteKeuzes = [];
var huidigKledingType = ""; // Nieuw toegevoegd

function beginMetKleding(gelegenheid) {
  var welkomBericht = document.getElementById("welkomBericht");
  var kledingKeuze = document.getElementById("kledingKeuze");

  welkomBericht.style.display = "none";
  kledingKeuze.style.display = "block";

  toonKledingType();
  toonOverzichtKleding();
  speakText("Waar wil je mee beginnen? Kies uit een van de volgende opties onderin"); // Toegevoegd om de tekst voor te lezen
}
```
The toonOverzichtKleding() function retrieves the "overzichtKleding" element and clears its contents. If there are selections in the gemaakteKeuzes array, it creates a heading for the overview and iterates through each choice, generating a paragraph for each one. Each paragraph has a click event listener, allowing users to remove the selection by clicking on it. Once all choices are added, the overview is displayed, and the speakText() function is called to announce the selections. If there are choices present, the text content of the "kledingTekst" element is updated to prompt the user to choose their next outfit.

The speakText() function uses the Web Speech API to convert text to speech and vocalize it.

The toonKledingType() function updates the "kledingTekst" element to prompt the user to select a clothing type. It creates buttons for various categories (such as headwear, tops, bottoms, and footwear) and assigns event listeners to each button. When clicked, these buttons update the huidigKledingType variable and display the corresponding clothing options. Finally, the function calls toonGemaakteKeuzes() and toonOverzichtKleding() to present any previous choices and refresh the selections overview.

```JS
function toonOverzichtKleding() {
  var overzichtKleding = document.getElementById("overzichtKleding");
  if (!overzichtKleding) return; // Controleer of het element bestaat

  overzichtKleding.innerHTML = "";

  if (gemaakteKeuzes.length > 0) {
    var overzichtHeading = document.createElement("h2");
    overzichtHeading.textContent = "Overzicht:";
    overzichtKleding.appendChild(overzichtHeading);

    gemaakteKeuzes.forEach(function (keuze) {
      var item = document.createElement("p");
      item.textContent = keuze;
      item.addEventListener("click", function () {
        verwijderKeuze(keuze);
      });
      overzichtKleding.appendChild(item);
    });

    overzichtKleding.style.display = "block"; // Toon het overzicht
    speakText("Overzicht van gemaakte keuzes: " + gemaakteKeuzes.join(", ")); // Voorgelezen overzicht van gemaakte keuzes

    // Controleer of er al een keuze is gemaakt en deze in het overzicht staat
    // Als dat het geval is, verander dan de tekst van "Waar wil je mee beginnen?" naar "Wat wil je nu aantrekken?"
    var kledingTekst = document.getElementById("kledingTekst");
    if (kledingTekst.textContent === "Waar wil je mee beginnen?") {
      speakText("Wat wil je nu aantrekken?")
      kledingTekst.textContent = "Wat wil je nu aantrekken?";
    }
  } else {
    overzichtKleding.style.display = "none"; // Verberg het overzicht als er geen keuzes zijn
  }
}

function speakText(text) {
  var synth = window.speechSynthesis;
  var utterThis = new SpeechSynthesisUtterance(text);
  synth.speak(utterThis);
}

function toonKledingType() {
  var kledingTekst = document.getElementById("kledingTekst");
  var kledingLijst = document.getElementById("kledingLijst");

  kledingTekst.textContent = "Waar wil je mee beginnen?";
  kledingLijst.innerHTML = "";

  var kledingTypes = ["Hoofddeksels", "Bovenkleding", "Onderkleding", "Schoeisel"];
  kledingTypes.forEach(function (kledingType) {
    var item = document.createElement("button");
    item.textContent = kledingType;
    item.addEventListener("click", function () {
      huidigKledingType = kledingType;
      toonKledingOpties(kledingType);
    });
    kledingLijst.appendChild(item);
  });

  toonGemaakteKeuzes();
  toonOverzichtKleding(); // Voeg dit toe om het overzicht bij te werken
}
```




