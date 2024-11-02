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

<p>This code sets up event listeners for buttons that represent different clothing categories (casual, business, festive, funeral, and no preference). Once the DOM is loaded, each button gets a click event that calls the beginMetKleding() function with the selected category as an argument. Additionally, a focus event listener on the clothing list triggers the speakText() function, which reads the button’s text aloud, supporting users who use screen readers or other assistive tools.</p>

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

<p>This code initializes an array named gemaakteKeuzes and a variable named huidigKledingType, which is initially empty. It defines a function named beginMetKleding() that takes a parameter gelegenheid, representing the occasion for selecting clothing. Inside this function, it retrieves references to HTML elements with IDs "welkomBericht" and "kledingKeuze". It sets the CSS display property of the "welkomBericht" element to "none" and that of the "kledingKeuze" element to "block", effectively hiding the welcome message and displaying the clothing selection interface. Two functions, toonKledingType() and toonOverzichtKleding(), are called to display the clothing type and an overview of available clothing, respectively. Lastly, the code calls the speakText() function to announce a message asking the user to choose from the options displayed at the bottom of the interface.</p>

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
<p>The <b>toonOverzichtKleding()</b> function retrieves the "overzichtKleding" element from the HTML document and clears its contents. If there are clothing choices stored in the gemaakteKeuzes array, it creates a heading for the overview, then iterates through each choice, creating a paragraph element for each one. Each paragraph includes a click event listener to allow users to remove a choice when clicked. After adding all choices to the overview, the function displays it and announces the choices using the speakText() function. Additionally, it updates the text content of the "kledingTekst" element to prompt the user to choose what to wear next if choices are present.

The <b>speakText()</b> function utilizes the Web Speech API to convert text to speech and speak it aloud.

The <b>toonKledingType()</b> function updates the text content of the "kledingTekst" element to prompt the user to choose what type of clothing to begin with. It creates buttons for different clothing types (e.g., headwear, tops, bottoms, footwear) and adds event listeners to each button to update the <b>huidigKledingType</b> variable and display clothing options for the selected type. Finally, it calls <b>toonGemaakteKeuzes()</b> and <b>toonOverzichtKleding()</b> functions to display any previously made choices and update the overview of choices.</p>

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




