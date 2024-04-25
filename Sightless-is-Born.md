# <img width="3%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/ad357d24-4cc3-4f0f-ae2f-e1a39bcadf69"> Sightless is Born 

## <img width="2.5%" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/ad357d24-4cc3-4f0f-ae2f-e1a39bcadf69"> Refacture, Rebranded

### 17/04/2024 

<p>I decided to start refactoring. After spending a weekend contemplating, I realized how I might approach it. I visited several websites such as <a href="https://www.vogue.nl/">Vogue</a>, <a href="https://www.elle.com/nl/">Elle</a>, and a few others to see what they recommend and showcase in terms of fashion. What struck me the most was the sleek styling and the unique typography. This served as a solid starting point for my refactoring efforts.</p>

### Styling

<p>within the :root , I've set the values for various design elements. Each custom property begins with "--sightless-" followed by a descriptive name. These properties are used to define typography and color preferences for the document. For instance, "--sightless-logo" specifies the font family for the logo text, while "--sightless-paragraph" sets the font family for paragraph text. The "--sightless-bg-color" and "--sightless-font-color" properties determine the background and font colors respectively, contributing to the overall visual theme of the document. Additionally, "--sightless-white" defines a specific shade of whitesmoke for use within the document.<.p>

```CSS
:root {
  --sightless-logo: "Abril Fatface", serif;
  --sightless-paragraph: "Lora", serif;
  --sightless-bg-color: #ece5e7;
  --sightless-font-color: #242424;
  --sightless-white: whitesmoke;
}
```

### Figma prototype 

<p>Flow: Register clothing, create an outfit. And adding them to the localStorage.</p>
<img width="200" alt="Scherm­afbeelding 2024-04-25 om 05 11 48" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/44942aeb-97a6-415f-861d-b61090b86381">
<img width="200" alt="Scherm­afbeelding 2024-04-25 om 05 14 32" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/ac34c07a-f0ef-4895-8462-d030df05483a">
<img width="200" alt="Scherm­afbeelding 2024-04-25 om 05 12 55" src="https://github.com/AliAhmed205/HumanCenteredDesign/assets/118130116/818fa66e-cff1-461b-a469-9ccf8829a8e2">


### HTML - Form
<p>HTML form named "kledingFormulier" (clothing form) designed for registering clothing items. The form includes various dropdown menus for selecting attributes such as the type of clothing, color, fabric, season, and occasion style. Users can choose from a range of options provided in each dropdown menu. Additionally, there's a textarea field for adding extra details about the clothing item. Two buttons are included: one for submitting the form and another for canceling the operation. The form utilizes aria-label attributes for accessibility, ensuring that screen readers can interpret the form elements correctly.</p>

```HTML
<form id="kledingFormulier" action="#" method="post">
      <p></p>
      <label aria-label="Kies het soort kledingstuk dat je wilt registreren" for="kledingstuk">Kies een
        kledingstuk</label>
      <select required id="kledingstuk">
        <option value="">Kies kleding</option>
        <option value="t-shirt">T-shirt</option>
        <option value="overhemd">Overhemd</option>
        <option value="broek">Broek</option>
        <option value="jeans">Jeans</option>
        <option value="jurk">Jurk</option>
        <option value="rok">Rok</option>
        <option value="trui">Trui</option>
        <option value="vest">Vest</option>
        <option value="jas">Jas</option>
        <option value="baret">Baret</option>
        <option value="handtas">Handtas</option>
        <option value="bleezer">Bleezer</option>
        <option value="hoodie">Hoedie</option>
        <option value="short">Shorts</option>
        <option value="leggings">Legging</option>
        <option value="ondergoed">Ondergoed</option>
        <option value="sokken">Sokken</option>
        <option value="schoenen">Schoenen</option>
        <option value="sjaal">Sjaal</option>
        <option value="handschoenen">Handschoenen</option>
        <option value="hoed">Hoed</option>
        <option value="zonnebril">Zonnebril</option>
        <option value="muts">muts</option>
      </select>

      <label
        aria-label="Kies de kleur van jouw kledingstuk. Het mag ook een kleur zijn die in de buurt komt van jouw kleding stuk"
        for="kleur">Kies een kleur</label>
      <select required id="kleur">
        <option value="">Kies een kleur</option>
        <option value="#FF0000">Rood</option>
        <option value="#0000FF">Blauw</option>
        <option value="#008000">Groen</option>
        <option value="#FFFF00">Geel</option>
        <option value="#FFA500">Oranje</option>
        <option value="#800080">Paars</option>
        <option value="#FFC0CB">Roze</option>
        <option value="#000000">Zwart</option>
        <option value="#40E0D0">Turkwaas</option>
        <option value="#FFFFFF">Wit</option>
        <option value="#A52A2A">Bruin</option>
        <option value="#808080">Grijs</option>
        <option value="#F5F5DC">Beige</option>
      </select>


      <label aria-label="Kies het soort materiaal van jouw kledingstuk" for="stof">Kies een stof</label>
      <select required id="stof">
        <option value="">Kies een stof</option>
        <option value="katoen">Katoen</option>
        <option value="polyester">Polyester</option>
        <option value="wol">Wol</option>
        <option value="zijde">Zijde</option>
        <option value="linnen">Linnen</option>
        <option value="plastic">Plestik</option>
        <option value="fluweel">Fluweel</option>
        <option value="denim">Denim</option>
        <option value="leer">Leer</option>
        <option value="satijn">Satijn</option>
        <option value="kant">Kant</option>
        <option value="corduroy">Corduroy</option>
        <option value="chiffon">Chiffon</option>
      </select>


      <label aria-label="Kies het passende seizoen van jouw kledingstuk." for="seizoen">Kies het seizoen</label>
      <select id="seizoen">
        <option value="">Kies een seizoen</option>
        <option value="lente">Lente</option>
        <option value="zomer">Zomer</option>
        <option value="herfst">Herfst</option>
        <option value="winter">Winter</option>
      </select>

      <label aria-label="Kies het type gelegenheid voor jouw kledingstuk" for="type-kleding">Stel het kleding-type
        in</label>
      <select required id="typeKleding">
        <option value="">Kies een stijl</option>
        <option value="casual">Casual</option>
        <option value="feestelijk">Feestelijk</option>
        <option value="zakelijk">Zakelijk</option>
        <option value="begrafenis">begravenis</option>
        <option value="standaard">Geen-voorkeur</option>
      </select>

      <label aria-label="Voeg eventuele kenmerken toe aan jouw kledingstuk" for="extraDetails">
        Extra details
      </label>
      <textarea name="" id="extraDetails" cols="30" rows="10"></textarea>
      <div>
        <button role="button" type="submit" value="submit">&#43; Voeg toe</button>
        <button role="button" type="button" id="cancel">&#x2715; Annuleer</button>
      </div>
    </form>
```

### JS - Saving to the localStorage 

<p>This function, <b>"saveFormData"</b>, is designed to handle the submission of data from the <b>"kledingFormulier"</b> (clothing form). It begins by collecting all select dropdowns and textarea elements within the form. Then, it constructs a new object called <b>"newFormData"</b>, which includes the current date and the type of clothing selected from the dropdown menu, using the clothingTypes array. The function iterates through each input element, adding its ID and corresponding value to the "newFormData" object.

After gathering the form data, the function retrieves any previously saved data from the local storage and parses it into a JavaScript array named "savedData". If no data is retrieved or if the retrieved data is not an array, it initializes an empty array. The function then appends the new form data to the "savedData" array. Finally, it updates the local storage with the updated "savedData" array, converting it to a JSON string for storage.</p>

```JS
function saveFormData(kledingFormulier) {
    const inputs = kledingFormulier.querySelectorAll('select, textarea')
    const newFormData = {
        date: new Date(),
        type: clothingTypes[document.getElementById('kledingstuk').value]
    };
    if (inputs) {
        inputs.forEach(input => {
            newFormData[input.id] = input.value
        })
    }
    console.log(newFormData);
    let savedData = JSON.parse(localStorage.getItem('formData'));

    if (!Array.isArray(savedData)) {
        savedData = [];
    }

    savedData.push(newFormData);

    localStorage.setItem('formData', JSON.stringify(savedData));
}
```




