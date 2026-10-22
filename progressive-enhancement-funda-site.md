**Progressive Enhancement – Funda**

**1. Wat is Progressive Enhancement?**
Progressive Enhancement (PE) is een manier van webontwikkeling waarbij je begint met een werkende basis. Daarna voeg je extra mogelijkheden toe om de gebruikerservaring te verbeteren.

Bij mijn Funda-project bestaat deze basis uit HTML-formulieren en serverfunctionaliteit. CSS zorgt voor de vormgeving en JavaScript voegt extra interacties toe, zoals animaties, feedbackmeldingen en een dynamische favorietenteller.

Het doel is dat de belangrijkste functionaliteiten blijven werken wanneer JavaScript is uitgeschakeld. JavaScript verbetert de interactie, maar is niet noodzakelijk voor de basisactie.

**2. Waarom heb ik Progressive Enhancement toegepast?**
Tijdens mijn reparatie wilde ik onderzoeken of mijn Funda-website te afhankelijk was van JavaScript. Daarom heb ik de werking van de favorietenfunctionaliteit gecontroleerd met JavaScript uitgeschakeld en ingeschakeld.

Ik heb onderzocht of gebruikers:
Woningen kunnen bekijken.
Een woningdetailpagina kunnen openen.
Een woning kunnen toevoegen aan favorieten.
Een woning weer kunnen verwijderen uit favorieten.
De sorteerfunctie kunnen gebruiken.

Daarnaast heb ik de server en JavaScript aangepast, zodat normale formulieraanvragen en aanvragen vanuit JavaScript op de juiste manier worden afgehandeld.

**3. De basisfunctionaliteit in detail.liquid**
In mijn bestand detail.liquid gebruik ik een HTML-formulier waarmee de gebruiker een woning kan toevoegen aan of verwijderen uit de favorieten.

Codefragment

````
<form
  class="favorite-form"
  method="POST"
  action="/favorites/add/{{ listing.id }}"
>
  <button
    class="save-btn"
    type="submit"
    aria-label="{% if listing.is_favorite %}Woning verwijderen uit favorieten{% else %}Woning toevoegen aan favorieten{% endif %}"
  >
    <span class="btn-text">
      {% if listing.is_favorite %}
        ❤️ Opgeslagen
      {% else %}
        🤍 Bewaren
      {% endif %}
    </span>
  </button>

  <p
    class="favorite-feedback"
    aria-live="polite"
  ></p>
</form>
````

Wat doet deze code?
method="POST" verstuurt een formulieraanvraag naar de server.
action="/favorites/add/{{ listing.id }}" bepaalt welke serverroute de aanvraag ontvangt. Het ID verwijst naar de betreffende woning.
type="submit" zorgt ervoor dat de knop het formulier verstuurt.
De Liquid-voorwaarde toont of de woning al opgeslagen is.
aria-label geeft de knop een beschrijvende toegankelijke naam.
aria-live="polite" maakt het mogelijk dat ondersteunende technologie wijzigingen in het feedbackelement aankondigt.
Waarom is dit belangrijk voor Progressive Enhancement?
Het formulier is een normale HTML-formulierstructuur. Wanneer JavaScript niet beschikbaar is, kan de browser de POST-aanvraag rechtstreeks naar de server versturen. De basisactie is daardoor niet afhankelijk van JavaScript.

**4. De server verwerkt de favorietenactie in server.js**
In server.js heb ik een POST-route gemaakt voor het toevoegen en verwijderen van favorieten. Dezelfde route kan zowel normale formulieraanvragen als aanvragen vanuit JavaScript verwerken.

Codefragment: het type aanvraag herkennen

````
const wantsJson =
  req.get('X-Requested-With') === 'XMLHttpRequest';
````

Wat doet deze code?
De server controleert of de aanvraag de header X-Requested-With met de waarde XMLHttpRequest bevat.
In mijn implementatie gebruik ik deze controle om te bepalen of de aanvraag vanuit mijn JavaScript-code komt en of de server JSON moet terugsturen.

Codefragment: de favoriet verwerken en het antwoord versturen

````
const index = favorites.findIndex(
  favorite => String(favorite.id) === String(id)
);

let isFavorite;

if (index === -1) {
  favorites.push({
    id: house.id,
    street: house.street,
    house_nr: house.house_nr,
    city: house.city,
    price: house.price,
    image: house.poster_image
  });

  isFavorite = true;
} else {
  favorites.splice(index, 1);
  isFavorite = false;
}

if (wantsJson) {
  return res.json({
    success: true,
    isFavorite,
    count: favorites.length
  });
}

return res.redirect(`/listing/${id}`);
````

Dit fragment toont de verwerking van de favoriet en de twee mogelijke antwoorden. In de volledige route worden vooraf ook de woninggegevens opgehaald en gecontroleerd.

Wat doet deze code?
De server controleert of de woning al in de favorietenlijst staat.
Als de woning nog niet is opgeslagen, wordt deze toegevoegd.
Als de woning al is opgeslagen, wordt deze verwijderd.
De variabele isFavorite geeft aan wat de nieuwe status is.
Bij een JavaScript-aanvraag stuurt de server JSON terug met de nieuwe status en het aantal favorieten.
Bij een normale formulieraanvraag stuurt de server de browser terug naar de detailpagina.

Waarom is dit belangrijk voor Progressive Enhancement?
Dezelfde serverroute ondersteunt twee manieren om de actie uit te voeren. Zonder JavaScript wordt het normale formulier verwerkt en volgt een redirect. Met JavaScript ontvangt de client JSON, zodat de interface kan worden bijgewerkt zonder een volledige paginaherlading.

**5. Extra interacties in script.js**
In script.js onderschep ik het versturen van de favorietenformulieren. Als JavaScript beschikbaar is, kan ik extra feedback geven en voorkomen dat de pagina bij iedere actie volledig opnieuw wordt geladen.
Codefragment: het formulier onderscheppen

````
const forms = document.querySelectorAll(".favorite-form");

forms.forEach((form) => {
  form.addEventListener("submit", async function (event) {
    event.preventDefault();

    const btn = this.querySelector(".save-btn");
    const feedback = this.querySelector(".favorite-feedback");

    if (btn.classList.contains("loading")) return;

    btn.classList.add("loading");
    btn.disabled = true;

    if (feedback) {
      feedback.textContent =
        "Favorieten worden bijgewerkt...";
    }

    // Hier volgt de fetch-aanvraag.
  });
});
````

Wat doet deze code?
querySelectorAll() zoekt de favorietenformulieren op de pagina.
addEventListener("submit", ...) voert JavaScript uit wanneer een formulier wordt verstuurd.
event.preventDefault() voorkomt dat de normale formulieractie wordt uitgevoerd zolang deze JavaScript-handler de aanvraag afhandelt.
De knop krijgt de status loading en wordt tijdelijk uitgeschakeld.
De gebruiker ziet een melding dat de favorieten worden bijgewerkt.

Waarom is dit belangrijk voor Progressive Enhancement?
Deze JavaScript-code voegt extra gedrag toe aan het bestaande HTML-formulier. Als JavaScript uitgeschakeld is, wordt deze eventlistener niet uitgevoerd. De browser kan dan het formulier op de normale manier versturen.

**6. De POST-aanvraag versturen met fetch()**
Wanneer JavaScript beschikbaar is, verstuurt script.js de formulieraanvraag met fetch().

Codefragment

````
const res = await fetch(form.action, {
  method: "POST",
  headers: {
    Accept: "application/json",
    "X-Requested-With": "XMLHttpRequest"
  }
});

if (!res.ok) {
  throw new Error("Server error");
}

const data = await res.json();
````

Wat doet deze code?
fetch(form.action, ...) verstuurt de aanvraag naar de URL van het formulier.
method: "POST" geeft aan dat het om een POST-aanvraag gaat.
Accept: "application/json" geeft aan dat JavaScript JSON als antwoord verwacht.
X-Requested-With maakt de aanvraag herkenbaar voor de controle in server.js.
res.ok controleert of de HTTP-statuscode op een succesvolle respons wijst.
res.json() leest het JSON-antwoord uit.
De variabele data bevat vervolgens de gegevens die de server terugstuurt, waaronder isFavorite en count.


**7. De gebruikersinterface bijwerken**
Na de fetch-aanvraag gebruikt mijn JavaScript de ontvangen gegevens om de interface bij te werken.

Codefragment: de favorietenteller

````
if (favCountEl && typeof data.count === "number") {
  favCountEl.textContent = data.count;
  favCountEl.classList.remove("pop");

  void favCountEl.offsetWidth;

  favCountEl.classList.add("pop");
}
````

Wat doet deze code?
De code controleert of de favorietenteller bestaat en of data.count een getal is.
textContent werkt het getoonde aantal favorieten bij.
De CSS-klasse pop voegt een visueel effect toe.
offsetWidth wordt gelezen om de animatie opnieuw te laten starten nadat de klasse is verwijderd.
Daarnaast heb ik in script.js feedbackmeldingen en knopanimaties toegevoegd. Bij het toevoegen of verwijderen van een woning krijgt de gebruiker daardoor direct te zien wat er is gebeurd.

Waarom is dit belangrijk?
Deze verbeteringen maken de website interactiever. Ze vormen de extra laag boven op de basisfunctionaliteit die via het HTML-formulier en de server beschikbaar is.

**8. Hoe werkt de volledige interactie?**
De favorietenfunctionaliteit werkt als volgt:
De gebruiker klikt op de knop Bewaren.
Het HTML-formulier verstuurt een POST-aanvraag naar /favorites/add/:id.
Zonder JavaScript verwerkt de server de aanvraag en volgt een redirect naar de detailpagina.
Met JavaScript onderschept script.js het formulier en verstuurt fetch() de POST-aanvraag.
De server verwerkt de favorietenactie.
Bij een JavaScript-aanvraag stuurt de server JSON terug.
JavaScript verwerkt de respons en werkt de knop, feedback en favorietenteller bij
Hierdoor kan dezelfde basisactie zowel met als zonder JavaScript worden uitgevoerd.

**9. Testen met JavaScript uitgeschakeld en ingeschakeld**
Om te controleren of mijn implementatie volgens Progressive Enhancement werkt, heb ik de website in Chrome DevTools getest met JavaScript uitgeschakeld en daarna opnieuw met JavaScript ingeschakeld.

Testen met JavaScript uitgeschakeld
Ik heb gecontroleerd of:
De homepage en woningen zichtbaar blijven.
Een detailpagina geopend kan worden.
Een woning via het formulier kan worden opgeslagen.
De opgeslagen woning op de favorietenpagina verschijnt.
Een woning weer verwijderd kan worden.
De sorteerfunctie werkt.
Bij deze tests controleerde ik of de basisfunctionaliteiten via HTML en de server blijven werken.
Testen met JavaScript ingeschakeld

Vervolgens heb ik gecontroleerd of:
De formulieraanvraag via fetch() werkt.
De server de verwachte JSON-respons terugstuurt.
De knoptekst en favorietenteller worden bijgewerkt.
De laadanimaties en feedbackmeldingen verschijnen.
Foutmeldingen worden getoond als de aanvraag niet lukt.
Ik heb de testresultaten en screenshots vastgelegd in mijn GitHub Issue.

**10. Wat heb ik geleerd?**
Door Progressive Enhancement toe te passen, heb ik geleerd dat belangrijke functionaliteit niet onnodig afhankelijk moet zijn van JavaScript.

Ik begrijp nu beter hoe HTML-formulieren, POST-aanvragen, Express-routes en JSON-responses samenwerken. Ook heb ik geleerd hoe fetch() de gebruikerservaring kan verbeteren door de pagina niet volledig opnieuw te laden.

Daarnaast heb ik ervaren waarom testen belangrijk is. Door JavaScript uit te schakelen, kon ik onderzoeken of de basisfunctionaliteit daadwerkelijk beschikbaar blijft.

**11. Aandachtspunten**
Mijn favorieten worden momenteel opgeslagen in de tijdelijke servervariabele favorites. Deze gegevens kunnen verloren gaan wanneer de server opnieuw wordt gestart. Voor permanente opslag is een database of andere duurzame opslag nodig.

Ook is de header X-Requested-With in deze implementatie een manier om het type aanvraag te herkennen. Deze header is geen beveiligingsmaatregel en mag niet worden gebruikt om zelfstandig te bepalen of een aanvraag betrouwbaar is.

**12. Conclusie**
Met mijn Funda-project heb ik Progressive Enhancement toegepast door een HTML-formulier als basis te gebruiken en de server zowel normale formulieraanvragen als JavaScript-aanvragen te laten verwerken.

In detail.liquid staat het formulier, in server.js wordt de favorietenactie verwerkt en in script.js staan de extra interacties en feedback.
Door te testen met JavaScript uitgeschakeld en ingeschakeld, heb ik onderzocht of de basisfunctionaliteit blijft werken en of JavaScript de gebruikerservaring correct verbetert.

De codefragmenten, screenshots en testresultaten vormen samen de documentatie van mijn aanpak en de verbeteringen die ik tijdens mijn reparatie heb uitgevoerd.