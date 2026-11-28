[Nederlands](README.md)

![Version](https://img.shields.io/badge/Version-1.0.0-red)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026%2B-blue.svg)](https://www.home-assistant.io/)
[![Automation](https://img.shields.io/badge/Home%20Assistant-Automation-success.svg)](Automations.yaml)
[![Dashboard](https://img.shields.io/badge/Home%20Assistant-Dashboard-success.svg)](Dashboard.yaml)

# Afwijkend elektriciteitsverbruik monitor voor Home Assistant

<p align="center">
  <img src="Afbeelding1.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding2.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding3.png" width="500">
</p>

## Wat doet deze automatisering?

Deze automatisering bewaakt het dagelijkse elektriciteitsverbruik en vergelijkt dit met het gemiddelde van de zeven voorgaande volledige dagen.
Wanneer het dagelijkse verbruik aanzienlijk hoger ligt dan normaal, ontvang je een waarschuwing. Bij aanhoudend verhoogd verbruik volgt na drie opeenvolgende afwijkende dagen een aanvullende melding.
Het doel is niet om rechtstreeks een defect elektrisch apparaat of een storing in de elektrische installatie vast te stellen, maar om veranderingen in het elektriciteitsverbruik vroegtijdig zichtbaar te maken.

Denk bijvoorbeeld aan:

- Een apparaat dat meer elektriciteit verbruikt dan gebruikelijk.
- Apparatuur die onbedoeld ingeschakeld blijft.
- Een sluipverbruiker die ongemerkt energie blijft gebruiken.
- Extra elektriciteitsverbruik door verwarming of andere apparatuur.
- Een verandering in het dagelijkse energieverbruik.

Het systeem maakt gebruik van een HomeWizard P1-meter en houdt zowel het totale elektriciteitsverbruik als het dagelijkse en maandelijkse verbruik bij.
Daarnaast worden de verbruiksgegevens van daltarief (T1) en normaaltarief (T2) afzonderlijk uitgelezen en samengevoegd voor de bewaking.

## Hoe werkt het systeem?

### 1. Elektriciteitsverbruik uitlezen

De HomeWizard P1-meter registreert de cumulatieve hoeveelheid elektriciteit die vanuit het elektriciteitsnet wordt afgenomen.

Daarvoor worden twee telwerken gebruikt:

| Telwerk | Betekenis |
|---|---|
| T1 | Daltarief |
| T2 | Normaaltarief |

De bijbehorende sensoren zijn:

```text
sensor.p1_meter_5c2faf065e82_total_power_import_t1
sensor.p1_meter_5c2faf065e82_total_power_import_t2
```

Beide sensoren registreren het cumulatieve elektriciteitsverbruik in kWh.

Een templatesensor telt de waarden bij elkaar op:

```text
sensor.elektriciteit_totaal_verbruik
```

De berekening is:

```text
Totaal verbruik = T1 + T2
```

Voorbeeld:

```text
Daltarief (T1)       8.489,359 kWh
Normaaltarief (T2)   7.715,641 kWh
---------------------------------
Totaal              16.205,000 kWh
```

Deze templatesensor vormt de centrale energiebron voor de verdere berekeningen.
De bewaking richt zich uitsluitend op afgenomen elektriciteit. Teruggeleverde elektriciteit wordt niet bij het verbruik opgeteld, omdat dit een afzonderlijke energiestroom is.

### 2. Dag- en maandverbruik registreren

Met behulp van Utility Meters wordt het totale elektriciteitsverbruik over verschillende perioden bijgehouden.

Er worden twee Utility Meters gebruikt:

| Sensor | Functie |
|---|---|
| `sensor.elektriciteit_dagverbruik` | Verbruik van de huidige dag |
| `sensor.elektriciteit_maandverbruik` | Verbruik van de huidige maand |

De dagelijkse meter wordt iedere dag gereset. De maandelijkse meter wordt aan het begin van een nieuwe kalendermaand gereset.

De gegevens worden gebruikt voor:

- Dagelijkse afwijkingscontrole.
- Berekening van het weekgemiddelde.
- Berekening van het maandgemiddelde.
- Historische registratie.
- Analyse van het elektriciteitsverbruik.

Voor de dagelijkse afwijkingscontrole moet de automatisering de laatst afgesloten dagmeting gebruiken. Het nog onvolledige verbruik van de huidige dag mag niet in het weekgemiddelde terechtkomen.

### 3. De afgelopen zeven dagen bewaren

Om het voortschrijdende gemiddelde te kunnen berekenen, worden zeven volledige dagmetingen opgeslagen.

Hiervoor worden zeven `input_number` helpers gebruikt:

| Helper | Betekenis |
|---|---|
| `input_number.elektriciteit_1` | Gisteren |
| `input_number.elektriciteit_2` | Eergisteren |
| `input_number.elektriciteit_3` | Drie dagen geleden |
| `input_number.elektriciteit_4` | Vier dagen geleden |
| `input_number.elektriciteit_5` | Vijf dagen geleden |
| `input_number.elektriciteit_6` | Zes dagen geleden |
| `input_number.elektriciteit_7` | Zeven dagen geleden |

Bij iedere nieuwe dagmeting schuiven de waarden één positie op. De oudste meting wordt vervangen door de nieuwste.

Voorbeeld:

```text
Gisteren       9,2 kWh
Eergisteren    8,8 kWh
Dag -3         9,0 kWh
Dag -4         8,1 kWh
Dag -5         9,4 kWh
Dag -6         8,7 kWh
Dag -7         8,5 kWh
```

Daarnaast wordt met de helper `input_number.elektriciteit_geldige_dagen` bijgehouden hoeveel volledige meetdagen beschikbaar zijn.
De afwijkingscontrole wordt pas uitgevoerd wanneer zeven geldige dagmetingen aanwezig zijn. Hierdoor wordt voorkomen dat het systeem tijdens de opstartperiode een onvolledig gemiddelde gebruikt.

### 4. Het voortschrijdende weekgemiddelde berekenen

Van de zeven opgeslagen dagmetingen wordt het gemiddelde berekend.

Voorbeeld:

```text
8,5 + 9,2 + 8,8 + 9,0 + 8,1 + 9,4 + 8,7 = 61,7

61,7 / 7 = 8,81 kWh
```

Het weekgemiddelde bedraagt:

```text
8,81 kWh per dag
```

Dit gemiddelde wordt automatisch bijgewerkt zodra een nieuwe volledige dagmeting wordt opgeslagen.
Hierdoor vergelijkt het systeem het actuele dagverbruik steeds met het meest recente verbruikspatroon.

### 5. De alarmdrempel bepalen

De alarmdrempel bepaalt hoeveel hoger het dagelijkse elektriciteitsverbruik mag zijn voordat een waarschuwing wordt verstuurd.

De berekening is:

```text
Alarmdrempel = Weekgemiddelde × Factor
```

De standaardfactor is:

```text
1,25 = 125%
```

Dit betekent dat het dagelijkse verbruik meer dan 25% boven het weekgemiddelde moet liggen voordat het als afwijkend wordt aangemerkt.

Voorbeeld:

```text
Weekgemiddelde:  8,0 kWh
Factor:          1,25

8,0 × 1,25 = 10,0 kWh
```

De alarmdrempel bedraagt dus 10,0 kWh.
Wanneer het dagelijkse verbruik boven deze grens uitkomt, wordt een waarschuwing verstuurd.

#### De alarmfactor aanpassen

De factor is instelbaar en kan worden aangepast aan het normale elektriciteitsverbruik van je huishouden.

| Factor | Afwijking | Gevoeligheid |
|---|---:|---|
| 1,10 | 10% | Zeer hoog |
| 1,15 | 15% | Hoog |
| 1,25 | 25% | Normaal |
| 1,35 | 35% | Lager |
| 1,50 | 50% | Laag |

Een hogere factor betekent dat grotere afwijkingen nodig zijn voordat een melding volgt.
Een lagere factor maakt het systeem gevoeliger, waardoor ook kleinere afwijkingen worden gesignaleerd.
De standaardwaarde 1,25 is een praktisch uitgangspunt. Laat het systeem bij voorkeur eerst enkele weken draaien voordat je de factor aanpast.

### 6. Aanhoudend hoog elektriciteitsverbruik detecteren

Een eenmalige afwijking hoeft niet direct op een probleem te wijzen. Extra wasbeurten, elektrisch koken of het gebruik van andere apparaten kunnen het dagelijkse verbruik tijdelijk verhogen.
Daarom houdt het systeem ook bij hoeveel dagen achter elkaar het verbruik boven de alarmdrempel ligt.

Hiervoor wordt de volgende counter gebruikt:

```text
counter.elektriciteit_boven_alarmdrempel_dagen
```

De werking:

```text
Dag 1   Verbruik boven alarmdrempel
Dag 2   Verbruik boven alarmdrempel
Dag 3   Verbruik boven alarmdrempel
        |
        V
Aanvullende waarschuwing
```

Na drie opeenvolgende afwijkende dagen wordt een extra melding verstuurd.
Zodra het verbruik weer binnen de normale grenzen valt, wordt de teller gereset.
Hierdoor wordt onderscheid gemaakt tussen een tijdelijke verbruikspiek en een mogelijk structurele verandering in het elektriciteitsverbruik.

## Maandverbruik en maandgemiddelde

Naast de dagelijkse bewaking wordt ook het elektriciteitsverbruik van de huidige kalendermaand bijgehouden.

Hiervoor wordt gebruikgemaakt van:

```text
sensor.elektriciteit_maandverbruik
```

Het gemiddelde dagelijkse elektriciteitsverbruik van de huidige maand wordt berekend door het totale maandverbruik te delen door het verstreken aantal kalenderdagen.

De berekening:

```text
Maandgemiddelde = Maandverbruik / Dagnummer
```

Voorbeeld:

```text
Maandverbruik: 180 kWh
Dagnummer:      15 kWh
```

```text
180 / 15 = 12 kWh per dag
```

Het maandgemiddelde bedraagt dan 12 kWh per dag.

De bijbehorende sensor is:

```text
sensor.elektriciteit_maandgemiddelde
```

Het weekgemiddelde en maandgemiddelde hebben ieder een eigen functie:

- **Weekgemiddelde:** wordt gebruikt voor de dagelijkse afwijkingscontrole.
- **Maandgemiddelde:** geeft inzicht in het gemiddelde dagelijkse verbruik gedurende de huidige kalendermaand.

Hierdoor kun je zowel kortetermijnveranderingen als ontwikkelingen over een langere periode volgen.

## Benodigde helpers

Voor de opslag van historische dagmetingen en het bijhouden van de bewaking zijn de volgende helpers nodig.

### Zeven input_number helpers

Maak zeven `input_number` helpers aan:

```yaml
input_number:
  elektriciteit_1:
    name: Elektriciteit dag 1
    min: 0
    max: 100
    step: 0.01

  elektriciteit_2:
    name: Elektriciteit dag 2
    min: 0
    max: 100
    step: 0.01

  elektriciteit_3:
    name: Elektriciteit dag 3
    min: 0
    max: 100
    step: 0.01

  elektriciteit_4:
    name: Elektriciteit dag 4
    min: 0
    max: 100
    step: 0.01

  elektriciteit_5:
    name: Elektriciteit dag 5
    min: 0
    max: 100
    step: 0.01

  elektriciteit_6:
    name: Elektriciteit dag 6
    min: 0
    max: 100
    step: 0.01

  elektriciteit_7:
    name: Elektriciteit dag 7
    min: 0
    max: 100
    step: 0.01
```

De maximale waarde van 100 kWh is een voorbeeld. Pas deze zo nodig aan het verwachte dagelijkse verbruik aan.

### Overige helpers

| Entity-ID | Type | Functie |
|---|---|---|
| `input_number.elektriciteit_geldige_dagen` | Input Number | Aantal beschikbare volledige meetdagen |
| `counter.elektriciteit_boven_alarmdrempel_dagen` | Counter | Aantal opeenvolgende afwijkende dagen |
| `input_datetime.elektriciteit_laatste_sheet_registratie` | Input Datetime | Datum van de laatste succesvolle Google Sheets-registratie |

De helpers worden gebruikt door de automatiseringen om de historische gegevens, de afwijkingsteller en de registratiestatus bij te houden.

## Optionele integratie: Google Sheets

Google Sheets kan worden gebruikt om de dagelijkse meetgegevens langdurig te bewaren.

De registratie vindt plaats in het werkblad:

```text
Elektriciteitsverbruik
```

De dagelijkse registratie is ingesteld op 06:20 uur.
Wanneer de registratie mislukt, volgen twee nieuwe pogingen om 06:30 en 06:40 uur.

De datumhelper:

```text
input_datetime.elektriciteit_laatste_sheet_registratie
```

houdt bij wanneer de gegevens voor het laatst succesvol zijn opgeslagen. Hierdoor kan worden gecontroleerd of de dagelijkse registratie al heeft plaatsgevonden.

De volgende gegevens worden geregistreerd:

| Kolom | Omschrijving |
|---|---|
| Datum | Datum van de registratie |
| Dag | Dag van de week |
| Dagverbruik_kWh | Verbruik van de afgelopen volledige dag |
| Zevendaags_gemiddelde_kWh | Gemiddeld dagverbruik over zeven dagen |
| Maandgemiddelde_kWh | Gemiddeld dagelijks verbruik van de huidige maand |
| Alarmdrempel_kWh | Berekende alarmgrens |
| Opeenvolgende_afwijkende_dagen | Stand van de afwijkingsteller |
| Registratie_ID | Unieke registratie-identificatie |

Na verloop van tijd ontstaat hiermee een historische dataset waarmee je onder andere:

- Dagelijks elektriciteitsverbruik kunt vergelijken.
- Week- en maandtrends kunt analyseren.
- Seizoensgebonden veranderingen kunt ontdekken.
- Afwijkingen achteraf kunt onderzoeken.
- Het effect van energiebesparende maatregelen kunt beoordelen.

Google Sheets is niet noodzakelijk voor de werking van de bewaking. De overige functies blijven beschikbaar wanneer je de logging-automatisering uitschakelt.

## Hoe weet je of de instelling goed staat?

Laat de automatisering eerst enkele weken werken met de standaardfactor van 1,25.
Beoordeel daarna het aantal meldingen en het normale verbruikspatroon.

**Ontvang je te veel meldingen?**

Verhoog de factor bijvoorbeeld naar 1,35 of 1,40.

**Ontvang je vrijwel nooit meldingen?**

Verlaag de factor bijvoorbeeld naar 1,15.

**Worden afwijkingen op het gewenste moment gesignaleerd?**

Laat de factor ongewijzigd.
Houd er rekening mee dat een lager ingestelde factor niet automatisch betekent dat het systeem beter werkt. Het gaat om een goede balans tussen het signaleren van relevante afwijkingen en het voorkomen van onnodige meldingen.

## Veiligheidsinstructies

### Belangrijk om te weten

Deze automatisering is uitsluitend bedoeld als hulpmiddel voor het signaleren en analyseren van afwijkend elektriciteitsverbruik.

Het systeem is:

- Geen elektrische beveiliging.
- Geen kortsluitbeveiliging.
- Geen brandbeveiliging.
- Geen vervanging voor professionele controle van de elektrische installatie.
- Geen garantie dat ieder defect of iedere storing wordt ontdekt.

Een waarschuwing betekent uitsluitend dat het elektriciteitsverbruik afwijkt van het gebruikelijke patroon.

### Wat te doen bij een vermoeden van een elektrisch defect?

Let onder andere op de volgende signalen:

- Een apparaat wordt ongebruikelijk warm.
- Je ruikt een brandlucht.
- Een stopcontact of stekker vertoont verkleuring.
- Een elektrische groep schakelt regelmatig uit.
- Het elektriciteitsverbruik neemt plotseling en onverklaarbaar sterk toe.

Schakel een verdacht apparaat uit en gebruik beschadigde apparatuur of aansluitingen niet meer. Trek een stekker alleen uit het stopcontact wanneer dit veilig kan.
Open geen elektrische verdeelkasten wanneer je hiervoor niet bevoegd bent.
Schakel bij twijfel een erkende elektricien in. Bij rook, brand of direct gevaar moeten onmiddellijk de hulpdiensten worden ingeschakeld.

## Entity-ID's aanpassen

De entity-ID's in dit project zijn voorbeelden uit mijn eigen Home Assistant-installatie.
Vervang deze door de overeenkomstige entity-ID's uit jouw eigen installatie.

Controleer daarbij alle YAML-bestanden, waaronder:

- Templates.
- Automatiseringen.
- Helpers.
- Dashboard.
- Notificatieservices.

Meer informatie over het aanpassen van entity-ID's vind je in mijn aparte handleiding:

[Entities – Entity-ID's aanpassen](https://github.com/henkhoekema/Entities).

## Disclaimer

Deze automatisering wordt aangeboden als hulpmiddel voor monitoring en analyse van elektriciteitsverbruik.

De auteur aanvaardt geen aansprakelijkheid voor schade, letsel, gevolgschade of gemiste meldingen die voortvloeien uit het gebruik, de werking of het niet functioneren van deze automatisering.

Gebruik ervan geschiedt volledig op eigen risico. De automatisering vervangt nooit geschikte elektrische beveiligingen, professionele controles of de geldende veiligheidsvoorschriften.

## Licentie en gebruiksvoorwaarden

Deze automatisering mag vrij worden gebruikt en aangepast voor eigen gebruik.

Bij het publiceren, verspreiden of delen van deze automatisering, of van geheel of gedeeltelijk daarop gebaseerde aangepaste versies, is bronvermelding verplicht. Daarbij moet de oorspronkelijke auteur worden vermeld en moet, waar redelijkerwijs mogelijk, een verwijzing naar de oorspronkelijke repository worden opgenomen.

Het is niet toegestaan deze automatisering of afgeleide versies als volledig eigen oorspronkelijk werk te presenteren zonder de oorspronkelijke auteur te erkennen.

Deze automatisering wordt aangeboden zonder enige garantie. Gebruik en aanpassing geschieden op eigen risico.
