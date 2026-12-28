# Selvlærende handels-AI: design

Status: afventer godkendelse. Intet er bygget endnu.

## Formål
En assistent i skyen, der handler aktier med falske penge, lærer af kurser og
nyheder og gradvist gør sig selv bedre, uden at computer eller telefon er tændt.

## Det har du bestemt
- Den skal lære mønstre og forbedre sig selv over tid.
- Nyheder skal med i designet.
- Målet er mindst 20 % i årligt afkast.
- Hvis 10.000 kr. falder til 8.000 kr., holder den pause og sender dig en besked.
- Nordiske aktier.
- Fem agenter: én finder nyheder, én vurderer troværdighed, og tre vurderer,
  om der skal købes, ventes eller sælges.
- Et dashboard samler det hele.
- Den store simulation venter til mandag den 4. januar 2027.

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
### De fem agenter
1. **Nyhedsfinder:** samler dagens nyheder om aktierne i en liste med kilde,
   link og tidspunkt. Fjerner gengangere.
2. **Kildetjekker:** giver hver nyhed en troværdighed fra 0 til 100 ud fra
   kilden, om andre uafhængige kilder bekræfter den, og om den er ny. Selskabets
   egne børsmeddelelser vejer tungest. Under 60 sorteres fra.
3. **Kursagent (din egen AI):** flere modeller stemmer ud fra RSI, trend, udsving
   og markedsfase. Den ser ikke nyhederne.
4. **Nyhedsagent (Claude):** vurderer, hvad de godkendte nyheder betyder.
5. **Skeptiker (Claude):** leder efter grunde til ikke at handle, fx omkostninger,
   for meget i samme branche, eller at kursen allerede har flyttet sig.

Agent 3-5 svarer hver for sig med køb, vent eller sælg samt en begrundelse.
Mindst to af tre skal være enige, ellers venter den. De tre har forskellige
opgaver, fordi tre ens agenter ville begå de samme fejl.

Ingen agent har adgang til kontoen. Et almindeligt program tjekker
sikkerhedsreglerne og udfører handlen. Tekst i en artikel er kun data og må
aldrig følges som en instruktion.

### Forløb
- Nyheder og kurser gennemgås dagligt. Planlagte ændringer sker cirka én gang om
  måneden; derimellem handles kun ved alvorlige, bekræftede nyheder.
- Ca. 20 store nordiske aktier, valgt som listen så ud på testtidspunktet.
- Der handles kun, når den forventede gevinst er klart større end omkostningerne.
- Dårlig omtale alene udløser ikke et salg.
- Regnskaber, udbytter og aktiesplit håndteres særskilt.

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
Den øver sig på flere tidligere år. De 365 dage er eksamen.
Et års handel afspilles dag for dag på gamle data. Hver dag ses kun det, der var
offentliggjort dengang. Skjulte navne mindsker sprogmodellens forhåndsviden, men
fjerner den ikke. Resultater med nyheder markeres derfor som usikre.

### Sikkerhedsregler uden for modellens rækkevidde
- Pause ved 8.000 kr. ud af 10.000 kr.: ingen køb eller salg, før du svarer.
  Aktierne beholdes, så værdien kan falde yderligere under pausen.
- Beskeden viser værdi, tab, årsag, nuværende aktier og agenternes vurdering,
  med valgene: fortsæt, sælg alt eller bliv på pause. Uden svar sendes en
  påmindelse dagligt, og pausen fortsætter.
- Stopknap og alarm, hvis den fejler eller ikke har kørt.
- Højst 10 % af værdien i én aktie og højst 5 nye køb pr. dag.
- Ingen handel, hvis data mangler eller er forældede.

### Drift
- Python og et planlagt job i GitHub Actions. Nøgler ligger i GitHub Secrets.
- Dashboard: afkast mod indeks, største fald, handler med alle tre stemmer og
  begrundelser, kilder, læring, omkostninger og resultat før og efter dansk skat.
- Ugentlig rapport på dansk: resultat, sammenligning, læring og versionsskift.
- Kurs- og nyhedskilde vælges først i planen, efter kontrol af pris, vilkår og
  historik. Alpaca er første kandidat.
- Sprogmodellen koster penge pr. brug. Prisen beregnes, før den slås til, og får
  et månedligt loft, som du vælger.

## Hvad de små forsøg viste
Engangsforsøg med gamle kurser, før skat og med antagne omkostninger.
- USA 2011-2022, snit pr. år: køb og vent 17,6 %, ensemble + markedsfase 1,8 %,
  genetisk + belønning 5,6 %.
- Norden 2020-2026: køb og vent 12,8 %, ensemble + markedsfase 8,3 %, genetisk +
  belønning 2,5 %. Med nyheder om kun 2 af 20 aktier: 9,2 % og 6,5 %.
- "Sælg ved dårlig omtale, køb når den vender" tabte til køb og vent i begge
  aktier med nyheder, trods svagere kurser efter dårlig omtale.
- Ingen metode er bevist bedre end køb og vent.

## Prøvetid med falske penge
Fire versioner kører side om side: køb og vent, ensemble + nyheder, genetisk +
belønning + nyheder, og de fem agenter. Hver agent slås også fra på skift, så
man kan se, om den hjælper.

## Færdig, når
- Tests viser, at fremtidige data ikke kan slippe ind, og at pausen ved 8.000 kr. virker.
- Et simuleret år kan gentages med samme resultat.
- Den har kørt dagligt med falske penge i mindst tre måneder.

## Byggerækkefølge
1. Simulation, RSI/trend, sikkerhedsregler og indekssammenligning.
2. Nyhedsfinder og kildetjekker. 3. De tre stemmer. 4. Ugentlig selvforbedring.
5. Daglig drift, dashboard og rapport.
