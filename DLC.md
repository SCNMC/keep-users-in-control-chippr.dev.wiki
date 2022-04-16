## 🔬 Analyseren 

Onze opdrachtgever voor deze sprint was Chippr. Omdat met een API werken de kern van deze sprint was dit wederom de bedoeling. Alleen nu in combinatie met een detailpage die we voor Chippr gaan realiseren. 
Om een goed beeld te krijgen wat de opdrachtgever van ons verwacht hebben wij een briefing in gepland. Hiervoor hebben wij vragen opgesteld die we evt willen vragen. Tijdens de briefing werd ons uitgelegd dat Chippr nog een detailpagina nodig heeft voor de klanten waarmee ze werken (Beyco, Fullcharge en Orbisk). De informatie die op deze pagina getoond zal worden komt uit een API. Het is de bedoeling dat alle informatie hierop komt te staan die we hebben gekregen van Sterre. De info bestaat uit:

- Logo
- Beschrijving bedrijf
- Korte beschrijving bedrijf
- Naam 
- Afbeeldingen bedrijf 

Met deze gekregen informatie hebben wij een debriefing opgesteld en naar de opdrachtgever gestuurd voor goedkeuring. De debriefing is hier te vinden:



## ✏️ Ontwerpen

In de ontwerpfase hebben wij inspiratie gezocht voor het ontwerp. We hebben op verschillende site gekeken. Daarna zijn wij gaan schetsen op papier. dit hebben wij individueel gedaan. Vervolgens hebben wij een digitale schets gemaakt op figma, hiervoor hebben wij ook een online meeting ingepland om dit te gaan tonen aan de opdrachtgever. Wij hebben hier uiteindeljk feedback op gekregen:

- Alleen afbeeldingen gebruiken die afkomstig zijn van het bedrijf zelf.
- Wat meer witruimte tussen de sections.

Hierop hebben wij de schets aangepast en zijn wij vervolgens begonnen met bouwen.

### Schets ontwerpen:
https://github.com/SCNMC/keep-users-in-control-chippr.dev/wiki/Schetsen

### Digitale schets & aangepaste schets na feedback:

https://www.figma.com/file/lDp1U4hF0wTiwfrh1NKXul/Untitled?node-id=0%3A1

### Schets loading state crud

### Schets empty state crud 


## ⚒️ Bouwen 

Wij hebben onderling de taken verdeelt. Boudewijn heeft zich gefocust op het bouwen van de API en de Crud form. Emona en ik hebben ons bezig gehouden met de detailpage en het inladen van de data uit de API. Mijn taak bestond uit:
- Nav 
- Hero section 
- Begin gedeelte van de main

Emona had de taak om de rest van de main section te maken met de footer erbij. Wij hebben een project board aangemaakt om onze vooruitgang te kunnen volgen en om te zien wat er nog gedaan moest worden. Wanneer er een gedeelde van de site af was werd dit verwerkt.

Na het af hebben van de detailpage hebben wij gezamenlijk de data hiervan ingeladen met gebruik van Javascript. Voorbeeld hiervan:
```
const query = window.location.search;
const projectId = new URLSearchParams(query).get("id");
const projectText = document.querySelector(".general-paragraph");
const projectImage = document.querySelector(".general img");
const projectTitle = document.querySelector(".description_title p")
const projectDescription = document.querySelector(".short_description")

renderGeneral();
render();

async function getProjectById() {
  const req = await fetch("https://chipr.api.fdnd.nl/v1/project");
  const res = await req.json();
  
  return res.data.find((project) => project.id == projectId);
}

//welcome to section//

async function renderGeneral() {
  const project = await getProjectById();

  projectTitle.innerText = `${project.name}`;
  projectDescription.innerText = `${project.short_description}`;
}

async function render() {
  const project = await getProjectById();
  
  projectText.insertAdjacentHTML("afterbegin", 
    `
    <img src="${project.logo}" />
    <p>${project.description}<p>
    `
  )
}
```



 
 

## 🖥️ Integreren 
Wij hebben gebruik gemaakt van githubpages om dit te integreren.

## ✅ Testen  

Wij hebben vrijwel geen issues gehad tijdens het testen. De enige issue was dat de css niet werd ingeladen op Githubpages. Dit was een minor issue die we gelijk hadden opgelost. 

