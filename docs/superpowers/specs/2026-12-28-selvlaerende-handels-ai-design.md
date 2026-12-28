# Selvlærende handels-AI: design

Status: afventer godkendelse. Intet er bygget endnu.

## Formål
En assistent i skyen, der handler aktier med falske penge, lærer af kurser og
nyheder og gradvist gør sig selv bedre, uden at computer eller telefon er tændt.

## Det har du bestemt
- Den skal lære mønstre og forbedre sig selv over tid.
- Nyheder skal med i designet.
- Målet er mindst 20 % i årligt afkast.
- Den stopper helt, hvis 10.000 kr. falder til 8.000 kr.

## Mål
- Resultatet måles efter kurtage, valutaveksling og kursforskel, både mod 20 %
  og mod en bred indeksfond i samme periode.
- Hver handel og hver ændring af modellen kan forklares ud fra loggen.

## Ikke med i denne version
- Rigtige penge. Det kræver et nyt design og en ny godkendelse.
- Lånte penge, shorting, optioner og krypto.
- Lynhandel. Den handler højst én gang om dagen.

## Må ikke ske
- Den øger risikoen for at nå 20 %.
- Den ser fremtidige kurser eller nyheder i en test.
- Den ændrer sine egne sikkerhedsregler.

## Muligheder, vi så på
1. Faste regler: enkelt, men lærer næsten intet selv.
2. En sprogmodel bestemmer alt: forstår meget, men kan ikke testes ærligt på
   gamle nyheder, som den måske allerede kender udfaldet af.
3. **Kombination (anbefalet, ingen indvending):** sprogmodellen beskriver
   nyheden, og en separat model lærer af kurserne, hvad den fører til.

## Resten er forslag
### Dagligt forløb
1. Hent kurser og nyheder for ca. 50 store amerikanske aktier og et indeks.
2. Sprogmodellen giver hver nyhed emne, tone fra -1 til 1 og alvor. Navne skjules.
3. Beregn RSI, trend, udsving, handelsmængde og ændring i omtalen.
4. Modellen vurderer hver aktie. Sikkerhedsreglerne kan afvise handlen.
5. Handl med falske penge til næste åbningskurs. Log handel og begrundelse.

Første strategi: sælg ved kraftigt negativ omtale, og køb igen, når omtalen vender.

### Belønning
Afkast ud over indekset minus omkostninger, med ekstra straf for store fald.
Belønningen er fast og kan kun ændres af dig.

### Selvforbedring hver uge
- Træn nogle få nye versioner på ældre data, og test dem på en senere periode.
- En ny version tager kun over, hvis den slår den nuværende efter omkostninger
  i flere testperioder og ikke har større fald.
- Antallet af forsøg logges, da mange forsøg i sig selv giver heldige vindere.
- Gamle versioner gemmes, så man kan gå tilbage.
- En sidste periode holdes skjult og bruges én gang, før prøvetiden starter.

### Hurtig simulation
Et års handel afspilles dag for dag på gamle data. Hver dag ses kun det, der var
offentliggjort dengang. Skjulte navne mindsker sprogmodellens forhåndsviden, men
fjerner den ikke. Resultater med nyheder markeres derfor som usikre.

### Sikkerhedsregler uden for modellens rækkevidde
- Stop helt ved 8.000 kr. ud af 10.000 kr.: sælg alt, og send besked. Kun du kan
  starte den igen. Ved pludselige kursfald kan tabet blive større end grænsen.
- Højst 10 % af værdien i én aktie og højst 5 nye køb pr. dag.
- Ingen handel, hvis data mangler eller er forældede.

### Drift
- Python og et planlagt job i GitHub Actions. Nøgler ligger i GitHub Secrets.
- Ugentlig rapport på dansk: resultat, sammenligning, læring og versionsskift.
- Kurs- og nyhedskilde vælges først i planen, efter kontrol af pris, vilkår og
  historik. Alpaca er første kandidat.
- Sprogmodellen koster penge pr. brug. Prisen beregnes, før den slås til, og får
  et månedligt loft, som du vælger.

## Færdig, når
- Tests viser, at fremtidige data ikke kan slippe ind, og at stopgrænsen virker.
- Et simuleret år kan gentages med samme resultat.
- Den har kørt dagligt med falske penge i mindst tre måneder.

## Byggerækkefølge
1. Simulation, RSI/trend, sikkerhedsregler og indekssammenligning.
2. Nyheder. 3. Ugentlig selvforbedring. 4. Daglig drift og rapport.
