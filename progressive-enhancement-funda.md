Progressive Enhancement – Funda

1. Wat is Progressive Enhancement?

Progressive Enhancement (PE) is een manier om websites te ontwikkelen waarbij je begint met een werkende basis. Eerst zorg je ervoor dat de belangrijkste functionaliteiten beschikbaar zijn met HTML en serverfunctionaliteit. Daarna voeg je CSS toe voor de vormgeving en JavaScript voor extra interacties.

Het doel is dat gebruikers de belangrijkste functies van een website kunnen gebruiken, ook wanneer JavaScript is uitgeschakeld of niet beschikbaar is.

Bij mijn Funda-project heb ik onderzocht of de belangrijkste functies blijven werken zonder JavaScript. Daarna heb ik gekeken hoe JavaScript de gebruikerservaring kan verbeteren met animaties, feedbackmeldingen en een dynamische favorietenteller.

2. Waarom heb ik Progressive Enhancement toegepast?

Tijdens mijn reparatie wilde ik controleren of mijn website te afhankelijk was van JavaScript. Wanneer een website alleen via JavaScript belangrijke acties kan uitvoeren, kunnen die functies niet meer werken als JavaScript niet beschikbaar is.

Daarom heb ik onderzocht of gebruikers woningen kunnen bekijken, sorteren, opslaan en verwijderen uit hun favorieten zonder JavaScript.

Mijn doel was om de basisfunctionaliteit betrouwbaar te maken en JavaScript alleen te gebruiken voor extra interacties.

3. De basisfunctionaliteit met HTML en de server

Voor de basisfunctionaliteit gebruik ik HTML-formulieren die een POST-aanvraag naar mijn Express-server versturen.

Een voorbeeld uit mijn detail.liquid is het favorietenformulier:

<form
  method="POST"
  action="/favorites/add/{{ listing.id }}"
>
  <button type="submit" class="save-btn">
    Bewaren
  </button>
</form>

Het formulier gebruikt method="POST" om een actie naar de server te versturen. De action bepaalt welke serverroute de aanvraag ontvangt.

Doordat het formulier een normale HTML-formulieraanvraag kan versturen, is JavaScript niet noodzakelijk om de actie uit te voeren.

Wanneer een gebruiker op de knop klikt, verwerkt de server de aanvraag en wordt de gebruiker teruggestuurd naar de detailpagina. De bijgewerkte status van de woning wordt daarna opnieuw weergegeven.

4. Verbeteringen in server.js

Ik heb mijn server.js aangepast om onderscheid te maken tussen normale formulieraanvragen en aanvragen vanuit JavaScript.

In de eerdere situatie stuurde de server na het opslaan van een favoriet altijd JSON terug. Bij een normale formulieraanvraag kon de gebruiker daardoor op een pagina met JSON terechtkomen in plaats van op de website.

Om dit op te lossen, controleert de server de header X-Requested-With:

const wantsJson =
  req.get('X-Requested-With') === 'XMLHttpRequest';

Als de aanvraag vanuit JavaScript komt, stuurt de server een JSON-response terug:

if (wantsJson) {
  return res.json({
    success: true,
    isFavorite,
    count: favorites.length
  });
}

Bij een normale formulieraanvraag wordt de gebruiker doorgestuurd naar de detailpagina:

return res.redirect(`/listing/${id}`);

Hierdoor kan dezelfde favorietenfunctionaliteit op twee manieren worden gebruikt:

Zonder JavaScript wordt het formulier normaal door de server verwerkt.

Met JavaScript ontvangt de client JSON waarmee de pagina de interface kan bijwerken.

Dit is een belangrijke verbetering, omdat de basisfunctionaliteit niet afhankelijk is van JavaScript.

5. Verbeteringen in script.js

Naast de server heb ik ook mijn script.js aangepast. Deze code zorgt voor extra interacties wanneer JavaScript beschikbaar is.

Voor het versturen van het formulier gebruik ik fetch():

fetch(form.action, {
  method: "POST",
  headers: {
    Accept: "application/json",
    "X-Requested-With": "XMLHttpRequest"
  }
});

Met fetch() kan JavaScript de POST-aanvraag versturen zonder dat de browser de pagina hoeft te herladen. De header X-Requested-With zorgt ervoor dat de server de aanvraag als een JavaScript-verzoek herkent.

Mijn script verwerkt de JSON-response en gebruikt de gegevens om de interface bij te werken.

Ik heb onder andere de volgende interacties toegevoegd of verbeterd:

Een laadanimatie tijdens het verwerken van de aanvraag.

Een animatie op de favorietenknop.

Een aangepaste knoptekst wanneer een woning wordt opgeslagen of verwijderd.

Een feedbackmelding voor de gebruiker.

Een hartanimatie bij het toevoegen aan favorieten.

Het bijwerken van de favorietenteller zonder een volledige paginaherlading.

Deze interacties maken de website prettiger in gebruik, terwijl de basisfunctionaliteit ook zonder JavaScript beschikbaar blijft.

6. Hoe werkt de POST-interactie?

De POST-interactie wordt gebruikt wanneer een gebruiker een woning aan de favorieten toevoegt of eruit verwijdert.

Het proces bestaat uit de volgende stappen:

De gebruiker klikt op de knop om een woning op te slaan of te verwijderen.

Zonder JavaScript verstuurt de browser het HTML-formulier rechtstreeks naar de server.

Met JavaScript onderschept script.js het formulier en verstuurt het de aanvraag via fetch().

server.js verwerkt de aanvraag en bepaalt of de woning wordt toegevoegd of verwijderd.

Bij een JavaScript-aanvraag stuurt de server JSON terug. Bij een normale formulieraanvraag volgt een redirect.

De website toont de bijgewerkte favorietenstatus.

Hierdoor kan dezelfde actie op twee manieren worden uitgevoerd. JavaScript verandert de manier waarop de gebruiker feedback krijgt, maar is niet noodzakelijk voor de basisactie.

7. Testen met JavaScript uitgeschakeld

Om te controleren of Progressive Enhancement daadwerkelijk werkt, heb ik JavaScript uitgeschakeld via Chrome DevTools.

Vervolgens heb ik de volgende functies getest:

De homepage openen en de woningen bekijken.

Een detailpagina openen.

Een woning opslaan via de knop ‘Bewaren’.

Controleren of de woning op de favorietenpagina verschijnt.

Een woning verwijderen uit de favorieten.

De sorteerfunctie gebruiken.

Tijdens deze tests bleven de geteste functies werken zonder JavaScript. Ook heb ik gecontroleerd of een opgeslagen woning daadwerkelijk in de favorietenlijst verscheen en of ik deze weer kon verwijderen.

Ik heb screenshots gemaakt en de resultaten uitgelegd in mijn GitHub Issue.

8. Testen met JavaScript ingeschakeld

Daarna heb ik JavaScript weer ingeschakeld om de extra interacties te controleren.

Bij deze tests kijk ik onder andere naar:

De laad- en knopanimaties.

De feedbackmelding bij het opslaan en verwijderen.

De bijgewerkte tekst op de favorietenknop.

De dynamische favorietenteller.

De werking van de POST-aanvraag via fetch().

Deze tests zijn belangrijk om te controleren of de extra JavaScript-functionaliteit correct samenwerkt met de server.

9. Wat heb ik geleerd?

Door Progressive Enhancement toe te passen, heb ik geleerd dat ik niet alle functionaliteit afhankelijk moet maken van JavaScript.

Ik begrijp nu beter hoe HTML-formulieren, POST-aanvragen, Express-routes en JavaScript met elkaar samenwerken.

Ook heb ik geleerd dat fetch() niet automatisch betekent dat een aanvraag correct wordt verwerkt. De server moet weten welk type antwoord nodig is, en de client moet de response op de juiste manier verwerken.

Daarnaast heb ik ervaren waarom testen een belangrijk onderdeel is van het ontwikkelproces. Door JavaScript uit te schakelen, kon ik controleren of de basisfunctionaliteit echt bleef werken in plaats van alleen te vertrouwen op het gedrag van de website met JavaScript aan.

10. Conclusie

Met mijn Funda-project heb ik Progressive Enhancement onderzocht, toegepast en getest. Ik heb server.js verbeterd om normale formulieraanvragen en JavaScript-aanvragen verschillend af te handelen. Ook heb ik script.js verbeterd om extra interacties en feedback te bieden.

De uitgevoerde tests laten zien dat de homepage, detailpagina, sorteerfunctie en geteste favorietenacties blijven werken zonder JavaScript.

Daarmee heb ik aangetoond hoe ik de basisfunctionaliteit van een website onafhankelijk kan houden van extra JavaScript-interacties. De screenshots, testresultaten en codewijzigingen zijn vastgelegd in mijn GitHub Issue.

Een aandachtspunt is dat de favorieten in mijn huidige implementatie in een tijdelijke servervariabele worden bewaard. Deze gegevens kunnen verloren gaan wanneer de server opnieuw wordt gestart. Voor permanente opslag zou een database of andere duurzame opslag nodig zijn.