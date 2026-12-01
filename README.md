# Nissedörren 🎄

**Prova sidan:** https://lilja85.github.io/nissedorren/

En fristående webbsida som gör en gammal Android-mobil till en magisk nissedörr. Barnen knackar på dörren eller dubbeltrycker på skärmen. Då hörs ett klockspel och nissen Nimbus svarar med ljus tomteröst.

Allt finns i en enda fil, `index.html`. Sidan har inga beroenden och ingen server. Meddelanden och inspelningar sparas i webbläsarens IndexedDB på mobilen.

## Funktioner

- **Väckning:** dubbeltryck eller tryck på skärmen, knackning via rörelsesensorn eller knackning via mikrofonen. Du kan välja att det krävs två knack i rad.
- **Testyta:** du kalibrerar knackandet med mätare, värden och en logg, utan att gå in i nisseläget.
- **Tomteröst:** inspelningar och talsyntes spelas upp ljusare, med inställbar uppspelningshastighet. Före varje meddelande hörs ett klockspel som sidan skapar själv.
- **Julkalender:** varje dag spelas först dagens texter i ordning och sedan slumpade hälsningar. Knackar barnen ofta klagar nissen ibland.
- **Morgonhälsning:** första väckningen för dagen ger en morgontext där nissen tänder lamporna. Webhooken anropas en inställbar tid efter att texten är slut.
- **Återkommande dagstexter:** efter första omgången kommer dagens texter tillbaka var 3:e väckning, och efter 3 repriser var 6:e. Båda intervallen går att ställa in.
- **Statistik:** väckningar per dag uppdelat på morgon, dagtext, hälsning, tjat och natt.
- **Nimbus-paket:** 72 dagstexter (3 per dag, 1–24 december), 27 hälsningar, 9 sånghälsningar, 15 tjat-texter, 5 natt-texter och 6 morgonhälsningar. De följer kalendern ”Nimbus och de 24 bitarna julmagi”.
- **Inspelning per rad:** texten visas i stort format medan du läser in den, och du stegar till nästa rad.
- **Kvällsläge:** från 18.00 till nattläget spelas kvällstexter om middag, tänder och pyjamas i stället för dagens texter.
- **Nattläge:** under en vald tid spelas bara natt-texter.
- **Nisseläge:** helskärm, svart skärm med glöd eller en glödande stjärna att trycka på, och skärmen hålls vaken.
- **Home Assistant:** valfri webhook som anropas vid varje väckning i nisseläget, till exempel för att tända lampor på morgonen.

## Kräver en säker adress

Chrome blockerar mikrofon, inspelning, rörelsesensor och Wake Lock om sidan inte räknas som säker. Tre sätt att lösa det:

1. **GitHub Pages:** https fungerar direkt. Webbläsaren blockerar dock anrop från en https-sida till en webhook över http (mixed content).
2. **Home Assistant:** lägg filen i `/config/www/` och öppna `http://<HA-IP>:8123/local/index.html`. Sätt sedan Chrome-flaggan `chrome://flags/#unsafely-treat-insecure-origin-as-secure` till `http://<HA-IP>:8123`. Då räcker det med sökvägen `/api/webhook/<id>` som webhook.
3. **Nedladdad fil:** tryck och talsyntes fungerar, men inte knackning eller inspelning.

## Home Assistant-automation (exempel)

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

## Tips för mobilen

- Slå på **Förbli vaken** under Utvecklaralternativ och ha mobilen på laddning.
- För svensk talsyntes: gå till telefonens Inställningar, sök på Text-till-tal, välj Googles motor och installera röstdata för Svenska.
- Avsluta nisseläget genom att hålla fingret i övre vänstra hörnet i 3 sekunder.
