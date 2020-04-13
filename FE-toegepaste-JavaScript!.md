# Toegepaste JavaScript in mijn webapp

## Preview profile picture

<img width="355" alt="Schermafbeelding 2020-04-12 om 18 23 33" src="https://user-images.githubusercontent.com/59669604/79116170-08824200-7d88-11ea-86a3-54123746c111.png">

``` javascript
// bron: https://www.webtrickshome.com/faq/how-to-display-uploaded-image-in-html-using-javascript
var loadFile = function(event) {                          // functie die de profielfoto previewd wanneer de gebruiker een foto upload.
	var image = document.getElementById('output');          // de img tag waar de geuploade afbeelding in gepreviewd wordt.
	image.src = URL.createObjectURL(event.target.files[0]);
};
```

## Click button

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79116283-539c5500-7d88-11ea-976d-29dc0a64403a.png">

``` javascript
console.log('Test, JavaScript werkt!');

const myButton = document.getElementById("loveButton");
const myText = document.getElementById("clickText");

let clicked = 0;

if(myButton){
        myButton.addEventListener('click', function handleClick() {
		clicked++;
		myText.innerText = `Je hebt ${clicked} keer op mij geklikt!`;
	});
}
```

## Alert box, voordat profiel wordt aangemaakt

<img width="450" alt="Schermafbeelding 2020-04-12 om 18 44 49" src="https://user-images.githubusercontent.com/59669604/79116385-a5dd7600-7d88-11ea-8799-479579cd7ca4.png">

``` javascript
function alertBox(){
  alert('Weet u zeker dat u alles goed heeft ingevuld? Dan word je profiel nu aangemaakt!')
}
```

## Reset button in formulier

<img width="361" alt="Schermafbeelding 2020-04-12 om 18 38 26" src="https://user-images.githubusercontent.com/59669604/79116437-c4437180-7d88-11ea-823f-abe2f38d43e0.png">

``` javascript
function resetForm(id_resetForm){
  document.getElementById(id_resetForm).reset();
}
```

## Calculate the age

<img width="360" alt="Schermafbeelding 2020-04-12 om 18 21 41" src="https://user-images.githubusercontent.com/59669604/79116489-e89f4e00-7d88-11ea-80ac-cf45a46904d7.png">

``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js
function submitBday(){
  let stringDate = "Jouw verjaardag is op: ";
  const bdateInput = document.getElementById('bday').value;
  const bday = +new Date(bdateInput);
  stringDate += bdateInput + ", jij bent " + ~~ ((Date.now() - bday) / (31557600000)) + ".";
  const theBday = document.getElementById('resultBday');
  theBday.innerHTML = stringDate;
}
```


