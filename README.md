# Nissedörren 🎄

**Öppna sidan:** https://lilja85.github.io/nissedorren/

Nissedörren gör en gammal Android-mobil till en magisk nissedörr. Barnen knackar på dörren eller trycker på skärmen. Då hörs ett klockspel och nissen svarar med ljus tomteröst – med dagens hälsning, lite tjat om de knackar för ofta, kvällsprat om tänder och pyjamas och sömnigt mummel på natten.

Du behöver inte installera något. Allt sparas i mobilens webbläsare.

## Kom igång enklast

Det här är det minsta du behöver göra för ett bra resultat:

1. **Öppna sidan i Chrome** på mobilen som ska sitta vid dörren: https://lilja85.github.io/nissedorren/
2. **Läs in baspaketet.** Öppna *Exempel på nissetexter* och tryck på **⭐ 1. Baspaket – hälsningar, tjat och natt**. Då har nissen 47 texter som fungerar alla dagar.
3. **Spela in texterna med din egen röst.** Egna inspelningar blir nästan alltid bättre än talsyntesen, och det går snabbt:
   - Öppna *Nissens meddelanden* och välj **Ej inspelade** i listan *Visa*.
   - Tryck 🎙 på första raden. Texten visas stort, och du spelar in den.
   - Tryck **Nästa ›** för att gå vidare till nästa text som inte är inläst.
   - I texterna heter nissen Nimbus. Säg gärna ert eget nissenamn i stället när du läser.
   - Texter du inte hinner spela in läses upp med talsyntes, så du kan göra det i omgångar.
4. **Välj hur nissen ska väckas** under *Hur väcker man nissen?*. Börja med tryck på skärmen – det fungerar alltid.
5. **Tryck ✨ Starta nisseläge.** Ha mobilen på laddning. Avsluta genom att hålla fingret i övre vänstra hörnet i 3 sekunder.
6. **Tänk på pausen.** Efter varje meddelande vilar nissen en stund (8 sekunder från början) innan han kan väckas igen, oavsett om man trycker eller knackar. Knackar barnen direkt igen händer alltså ingenting. Pausen ställer du in under *Hur väcker man nissen?* → *Paus efter meddelande*.

### Vill du göra mer?

Läs in fler paket i den här ordningen:

1. **⭐ Baspaket – hälsningar, tjat och natt** (47 texter). Rekommenderas till alla.
2. **🌙 Kvällstexter** (15 texter). Nissen pratar om middag, tänder och pyjamas från kl. 17.30 tills nattläget börjar.
3. **🌅 Morgonhälsningar + dagstexter 1–24 december** (78 texter). De hör ihop med vår julkalender, se nedan. Hoppa över dem om ni inte kör kalendern.
4. **🎶 Nissen övar julsånger** (9 hälsningar). Extra.

### Julkalendern (valfri)

[`Nissekalender_Nimbus_A4_med_A5_brev_och_instruktioner.pptx`](Nissekalender_Nimbus_A4_med_A5_brev_och_instruktioner.pptx) är vår kalender ”Nimbus och de 24 bitarna julmagi”, med brev och instruktioner. Dagstexterna och morgonhälsningarna i paket 3 följer den. Dörren fungerar lika bra utan kalendern.

### Hur väcker man nissen?

Välj ett eller flera sätt:

- **👆 Tryck på skärmen.** Enklast och fungerar alltid. Du kan kräva dubbeltryck.
- **🔊 Ljud.** Mikrofonen hör när barnen knackar på dörren. Telefonen kan stå en bit bort.
- **📳 Rörelse.** Rörelsesensorn känner knackningen. Telefonen måste sitta fast på eller vid dörren.

För ljud och rörelse: prova in känsligheten under *Testyta* så att knackningar räknas men inte steg i hallen.

**Paus efter meddelande:** när nissen har pratat klart går det inte att väcka honom igen förrän pausen är slut. Det gäller alla tre sätten.

### Home Assistant (valfritt)

Dörren fungerar helt utan Home Assistant. Har du Home Assistant kan nissen styra hemmet: när morgonhälsningen har spelats anropar sidan en webhook, som startar en automation – till exempel att nissen ”tänder lamporna” precis när han säger det. Fyll i webhooken under *Skärm och Home Assistant* och välj hur långt efter morgonhälsningen den ska anropas. Webhooken anropas en gång per dag och aldrig under nattläget. Se [exemplet längre ner](#home-assistant-automation-exempel).

Använder du GitHub Pages-länken måste Home Assistant nås via https, eftersom webbläsaren stoppar anrop från en https-sida till http. Annars kan du lägga sidan i Home Assistant, se [Köra sidan själv](#köra-sidan-själv-avancerat).

### Tips för mobilen

- Slå på **Förbli vaken** under Utvecklaralternativ och ha mobilen på laddning.
- För svensk talsyntes: gå till telefonens Inställningar, sök på Text-till-tal, välj Googles motor och installera röstdata för Svenska.

## Funktioner

- **Väckning:** tryck eller dubbeltryck på skärmen, knackning via mikrofonen eller knackning via rörelsesensorn. Du kan välja att det krävs två knack i rad.
- **Testyta:** du kalibrerar knackandet med mätare, värden och en logg, utan att gå in i nisseläget.
- **Tomteröst:** inspelningar och talsyntes spelas upp ljusare, med inställbar hastighet. Före varje meddelande hörs ett klockspel.
- **Julkalender:** varje dag spelas först dagens texter i ordning och sedan slumpade hälsningar. Knackar barnen ofta klagar nissen ibland.
- **Tjat:** väcker barnen nissen igen inom 4 minuter klagar han ibland, från 20 % chans i början av dagen upp till 60 % efter 8 väckningar. Tidsfönster, chans och antal går att ställa in under *Tjat – när nissen klagar*, och tjatet kan stängas av.
- **Morgonhälsning:** första väckningen för dagen ger en morgontext där nissen tänder lamporna. Home Assistant-webhooken anropas en inställbar tid efter att texten är slut.
- **Återkommande dagstexter:** efter första omgången kommer dagens texter tillbaka var 3:e väckning, och efter 3 repriser var 6:e. Båda intervallen går att ställa in.
- **Kvällsläge:** från 17.30 till nattläget spelas kvällstexter i stället för dagens texter. Tiden går att ändra.
- **Nattläge:** under en vald tid spelas bara natt-texter.
- **Inspelning per rad:** texten visas stort medan du läser in den, och du stegar till nästa rad.
- **Statistik:** väckningar per dag uppdelat på morgon, dagtext, hälsning, tjat, kväll och natt.
- **Nisseläge:** helskärm, svart skärm med glöd eller en glödande stjärna att trycka på, och skärmen hålls vaken.
- **Home Assistant:** valfri webhook vid väckning, till exempel för att tända lamporna på morgonen.

## Köra sidan själv (avancerat)

Allt finns i en enda fil, `index.html`, utan beroenden eller server. Meddelanden och inspelningar sparas i webbläsarens IndexedDB.

### Kräver en säker adress

Det här gäller bara om du lägger filen någon annanstans än på GitHub Pages. Länken överst använder https och fungerar direkt.

Chrome blockerar mikrofon, inspelning, rörelsesensor och Wake Lock om sidan inte räknas som säker. Så här löser du det:

1. **GitHub Pages (egen fork):** https fungerar direkt. Webbläsaren blockerar dock anrop från en https-sida till en webhook över http (mixed content).
2. **Home Assistant:** lägg filen i `/config/www/` och öppna `<din HA-adress>/local/index.html`.
   - Når du Home Assistant via **https** behövs inget mer.
   - Når du Home Assistant via **http**, till exempel `http://<HA-IP>:8123`, räknas sidan inte som säker. Öppna då `chrome://flags/#unsafely-treat-insecure-origin-as-secure` i Chrome på mobilen, lägg in `http://<HA-IP>:8123`, välj *Enabled* och starta om Chrome.
3. **Nedladdad fil:** tryck och talsyntes fungerar, men inte knackning eller inspelning.

### Home Assistant-automation (exempel)

```yaml
alias: Nissen vaknar – tänd lamporna
mode: single
triggers:
  - trigger: webhook
    webhook_id: nisse-<lång-slumpsträng>
    allowed_methods: [POST]
    local_only: true
conditions:
  - condition: time
    after: "06:30:00"
    before: "09:30:00"
  - condition: template
    value_template: >
      {{ this.attributes.last_triggered is none
         or this.attributes.last_triggered < today_at('00:00') }}
actions:
  - delay: "00:00:02"
  - action: script.turn_on
    target:
      entity_id: script.tand_lamporna
```

Sidan anropar inte webhooken under nattläget. Låt därför nattlägets sluttid och `after:` i automationen vara samma tid.

**Webhook-adressen:** ligger sidan i Home Assistant (`/local/`) räcker det att fylla i sökvägen `/api/webhook/<id>` under *Skärm och Home Assistant*, eftersom sidan och Home Assistant har samma adress. Kör du Home Assistant med http behöver du också Chrome-flaggan från [Kräver en säker adress](#kräver-en-säker-adress). Annars blockerar Chrome mikrofon, rörelsesensor och inspelning. Ligger sidan någon annanstans, till exempel på GitHub Pages, fyller du i hela adressen, till exempel `https://<din-ha-adress>/api/webhook/<id>`.
