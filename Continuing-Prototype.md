# <img width="3%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/d8d77aff-14fd-4031-8463-048e97046ccb"> Continuing Prototype 

### 10/04/2024

<p>After making sure the show-hide option was fully functional, I went to the next step. Working with hardcoded options so I can understand the flow better.This code dynamically generates clothing options based on the selected clothing type. It initializes an empty array and fills it with specific clothing options depending on the type of clothing chosen (e.g., headwear, tops, bottoms, footwear). Each clothing type has a predefined set of options, ensuring a diverse selection tailored to the user's needs.</p>

```HTML
    <div id="kledingKeuze" style="display: none;">
        <h2 id="kledingTekst"></h2>
        <ul id="kledingLijst"></ul>
        <p id="keuzeTekst"></p>
    </div>
```

```JS
 // Genereer kledingopties (voorbeeld: dummy data)
  var kledingOpties = [];

  // Voeg verschillende opties toe op basis van het kledingtype
  if (kledingType === "Hoofddeksels") {
    kledingOpties = [
      "Groen, oh sorry, bedoelde turquoise muts.",
      "Zwarte hoed met brede rand",
      "Licht roze Beanie met witte pompon"
    ];
  } else if (kledingType === "Bovenkleding") {
    kledingOpties = [
      "Blauwe blouse met glitters",
      "Witte blouse met kanten details",
      "Zwarte trui met witte stippen"
    ];
  } else if (kledingType === "Onderkleding") {
    kledingOpties = [
      "Blauwe jeans",
      "Zwarte pantalon",
      "Grijze rok met plooien"
    ];
  } else if (kledingType === "Schoeisel") {
    kledingOpties = [
      "Witte sneakers",
      "Zwarte enkellaarsjes",
      "Bruine leren schoenen"
    ];
  }
```

## <img width="2.5%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/d8d77aff-14fd-4031-8463-048e97046ccb"> Adding the audio  
<img width="1507" alt="Scherm­afbeelding 2024-04-25 om 04 08 57" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/3ee7dce0-97b3-4118-9c5d-02cf42238b10">

<p>Once the user selects a clothing type, the associated items are displayed.</p>

<img width="1507" alt="Scherm­afbeelding 2024-04-25 om 04 09 49" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/031c66af-357f-4039-b793-510172e7d496">

<p>This segment dynamically populates a list of clothing options based on the available choices. It begins by setting the text content of an element named kledingTekst to "Hier zijn de opties:" and clears the inner HTML content of another element named kledingLijst.

Next, it iterates through each option in the kledingOpties array. For each option, it checks if the choice has not already been made (!gemaakteKeuzes.includes(optie)). If the option is new, it creates a button element representing the option, sets its text content to the option value, and adds a click event listener to it. When clicked, the button triggers a function called maakKeuze() with the option as an argument.

Additionally, for specific options, event listeners are added to play audio feedback when the option gains focus. For example, when the option "Groen, oh sorry, bedoelde turquoise muts." gains focus, it plays a wind sound effect, and for "Blauwe blouse met glitters", it plays a glitter sound effect after a short delay.

After adding all options to the list, the function toonGemaakteKeuzes() is called to display any previously made choices.</p>

```js

  kledingTekst.textContent = "Hier zijn de opties:";
  kledingLijst.innerHTML = "";

  kledingOpties.forEach(function (optie) {
    // Controleer of de optie al is gemaakt
    if (!gemaakteKeuzes.includes(optie)) {
      var item = document.createElement("button");
      item.textContent = optie;
      item.addEventListener("click", function () {
        maakKeuze(optie);
      });
      kledingLijst.appendChild(item);

      // Voeg event listener toe voor focus op een specifieke optie
      if (optie === "Groen, oh sorry, bedoelde turquoise muts.") {
        item.addEventListener("focus", function () {
          var audio = new Audio("./audio/wind.mp3");
          audio.play();
          audio.volume = 0.2;
        });
      }

      // Voeg event listener toe voor focus op een specifieke optie
      if (optie === "Zwarte hoed met brede rand") {
        item.addEventListener("focus", function () {
          var audio = new Audio("./audio/noir.mp3");
          audio.play();
          audio.volume = 0.2;
        });
      }

      if (optie === "Blauwe blouse met glitters") {
        item.addEventListener("focus", function () {
          setTimeout(() => {
            var audio = new Audio("./audio/glitters.mp3");
            audio.play();
            audio.volume = 0.2;
          }, 1000)
        });
      }

      if(optie === "Zwarte trui met witte stippen"){
        item.addEventListener("focus", function(){
          setTimeout(() => {
          var audio = new Audio("./audio/dots.mp3")
          audio.play()
          audio.volume = 0.2; 
        }, 1000)
        } )
      }

      if(optie === "Zwarte trui met witte stippen"){
        item.addEventListener("focus", function(){
          setTimeout(() => {
          var audio = new Audio("./audio/dots.mp3")
          audio.play()
          audio.volume = 0.2; 
        }, 1000 )
      })
      }
    }
  });

  toonGemaakteKeuzes();
}
```

## <img width="2.5%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/d8d77aff-14fd-4031-8463-048e97046ccb"> Overview 

<p>The user receives feedback on their selection to reassure them that they made the correct choice.</p>
<img width="346" alt="Scherm­afbeelding 2024-04-25 om 04 11 23" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/f5c50b2e-841c-43c2-8e4e-98892c3f1d6c">


```JS

function maakKeuze(keuze) {
  var keuzeTekst = document.getElementById("keuzeTekst");
  keuzeTekst.textContent = "Je hebt gekozen voor: " + keuze;

  // Voeg de gemaakte keuze toe aan de lijst
  gemaakteKeuzes.push(keuze);

  // Spreek de gemaakte keuze uit
  speakText("Je hebt gekozen voor: " + keuze);

  setTimeout(function () {
    keuzeTekst.textContent = "";
    toonKledingType();
  }, 5000);
}
```

<img width="1509" alt="Scherm­afbeelding 2024-04-25 om 04 13 42" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/b53f525e-b8d2-4764-aa63-c3c0f15e586a">
<p>toonOverzichtKleding() to display the overview of clothing choices.

The toonOverzichtKleding() function is responsible for generating and displaying an overview of the user's clothing choices. It begins by retrieving the HTML element with the ID "overzichtKleding" and assigning it to the variable overzichtKleding. If this element does not exist, the function returns early.

Next, the function clears the inner HTML content of the overzichtKleding element to ensure a clean slate for displaying the clothing choices.

If there are clothing choices stored in the gemaakteKeuzes array (i.e., if gemaakteKeuzes.length > 0), the function creates a heading element h2 titled "Overzicht:", appends it to the overzichtKleding element, and iterates through each choice in the gemaakteKeuzes array.

For each choice, the function creates a paragraph element p containing the text content of the choice. It adds an event listener to this paragraph element so that when clicked, the choice can be removed by invoking the verwijderKeuze() function with the choice as an argument. These paragraph elements are appended to the overzichtKleding element.

The function then sets the display style of the overzichtKleding element to "block" to make the overview visible. Additionally, it calls the speakText() function to verbally announce the overview of the user's choices.

Finally, the function checks if there is already a clothing choice displayed and changes the text content of the "kledingTekst" element to "Wat wil je nu aantrekken?" if applicable. This change in text content is accompanied by an auditory announcement to guide the user through the clothing selection process.</p>

