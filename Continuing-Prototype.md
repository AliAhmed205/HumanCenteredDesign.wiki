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

<p>This segment dynamically populates a list of clothing options based on available choices. It starts by setting the text content of an element named **kledingTekst** to "Hier zijn de opties:" and clears the inner HTML of another element called **kledingLijst**.
Next, it iterates through each option in the kledingOpties array. For each option, it checks if it hasn't already been selected (!gemaakteKeuzes.includes(optie)). If the option is new, it creates a button element for it, sets the button's text content to the option value, and adds a click event listener that triggers the maakKeuze() function with the option as an argument.

Additionally, for certain options, event listeners are added to provide audio feedback when the option gains focus. For instance, when "Groen, oh sorry, bedoelde turquoise muts." is focused, it plays a wind sound effect, while "Blauwe blouse met glitters" triggers a glitter sound effect after a brief delay.</p>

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

The toonOverzichtKleding() function creates and shows an overview of the user’s clothing choices. It starts by getting the HTML element with the ID overzichtKleding and stores it in a variable. If this element isn't found, the function simply stops running.

Then, it clears out the existing content of overzichtKleding to prepare for the new clothing choices. If there are items in the gemaakteKeuzes array (meaning the user has made some choices), it adds a heading that says "Overzicht:" and puts it into the overzichtKleding element. The function then goes through each choice in the gemaakteKeuzes array.

For each choice, it creates a p element with the text of the choice. It also adds a click event listener to this paragraph so that when it’s clicked, the choice can be removed by calling the verwijderKeuze() function. These paragraphs are added to the overzichtKleding element.

After that, the function sets the display style of overzichtKleding to "block," making it visible to the user, and it calls the speakText() function to announce the user’s choices out loud.

Finally, it checks if there are any clothing choices displayed and updates the text of the kledingTekst element to say "Wat wil je nu aantrekken?" if needed. This text change also comes with an audio cue to help guide the user through the clothing selection process.
