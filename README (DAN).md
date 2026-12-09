![](images/label-mdr-dan.png)

# Muntra Practice Management System (“MPMS”) Brugsanvisning (Instructions For Use)

| Doc. No. | Date of First Issue | Last Issue No. | Last Issue Date |
| -------- | ------------------- | -------------- | --------------- |
| 15-01    | 23 Oct 2019         | Rev9           | 9 Dec 2026      |

En fysisk kopi af dette dokument skal betragtes som en "ukontrolleret kopi". Indehaveren af en ukontrolleret kopi er ansvarlig for at kontrollere, at dokumentet er korrekt. Muntras interne håndtering og gennemgang af dokumenter sker kun i den elektroniske version.

Hvis du ønsker en trykt udgave af brugsanvisningen (IFU), bedes du kontakte Muntra på e-mail support@muntra.se. Trykte eksemplarer leveres gratis på anmodning og afsendes inden for 7 kalenderdage efter modtagelsen af anmodningen.

Hvis du har brug for dette dokument på et andet sprog, bedes du kontakte os på support@muntra.se. Vi leverer en oversat version hurtigst muligt i overensstemmelse med lokale krav.

**Her finder du brugsanvisningen:** Denne brugsanvisning er udgivet elektronisk og er tilgængelig følgende steder:

- Muntras supportside: https://support.muntra.com/what-are-muntras-instructions-for-use/q/155
- GitHub-repository: https://github.com/muntra-dev/ifu
- I MPMS-applikationen, via supportafsnittet i applikationen
- Via link fra Muntras hjemmeside: https://www.muntra.se/

## 1. Mærkning og symboler

**Udgivelsesdato:** 2026-12-09

**Revisionsnummer:** Rev9

**Basis-UDI-DI:** 735016855mpms01EC

**UDI-DI (GTIN):** 07350168550002

UDI vises også på softwarens mærkat i applikationen (skærmbilledet Om/Mærkat) i GS1-format: (01)07350168550002(8012) efterfulgt af softwareversionen.

Den aktuelle softwareversion vises på applikationens Om-skærm.

|                              |                                                                                                                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![](images/CE.png)           | MPMS er CE-mærket som medicinsk udstyr i klasse IIa i henhold til forordning (EU) 2017/745 (MDR), EU-kvalitetsstyringssystemcertifikat 28620262910 udstedt af det bemyndigede organ Intertek Medical Notified Body AB (NB 2862). |
| ![](images/Manufacturer.png) | **Fabrikant:**<br>Muntra AB<br>Narvavägen 12<br>115 22 Stockholm<br>Sverige<br><br>Telefon: +46 (0)8-40 90 68 90<br>E-mail: support@muntra.se<br>Hjemmeside: https://muntra.se<br><br>**Fremstillingsdatoen** vises i softwaren. |
| ![](images/IFU.png)          | **Læs alle instruktioner før brug!**                                                                                                                                                                                                             |
| ![](images/REF.png)          | Katalognummeret er MPMS.<br><br>Den aktuelle produktversion vises i softwaren (Version x.y.z).                                                                                                                                         |
| ![](images/Warning.png)      | A D V A R S E L !<br>Dette symbol gør brugeren opmærksom på risikoen for mulig personskade, død eller andre alvorlige uønskede reaktioner.                                                                                                                          |
| ![](images/Warning.png)      | F O R S I G T I G !<br>Dette symbol gør brugeren opmærksom på risikoen for mulig personskade, død eller andre alvorlige uønskede reaktioner.                                                                                                                          |

## 2. Vigtige sikkerhedsforanstaltninger

![](images/clinical-warning.png) 

- Produktet skal installeres korrekt, før det tages i klinisk brug.
- Produktet må kun anvendes af autoriseret personale.
- Produktet må kun anvendes i overensstemmelse med dets erklærede formål.
- Læs brugsanvisningen, før produktet tages i brug, og følg alle sikkerhedsforanstaltninger.
- Enhver hændelse eller skade på en patient eller operatør, som kan være forårsaget af produktet, skal
  indberettes til fabrikanten eller distributøren.

> ⚠ **Advarsel:** Brugeren er indforstået med, at diagnosen stilles på grundlag af et røntgenbillede i PNG-format og ikke et DICOM-billede.

**Forholdsregler:**

- Hver brugerkonto er personlig og må ikke deles.
- Behandleren er ansvarlig for at kontrollere patientens identitet før behandling.
- Det påhviler klinikken at indhente patientens samtykke til opbevaring af patientdata i overensstemmelse med GDPR.

### 2.1 Begrænsninger ved 2D-røntgenbilleddannelse

Billedhåndteringsmodulet i MPMS behandler og viser kun todimensionelle (2D) røntgenbilleder. Brugerne skal forstå de iboende begrænsninger ved 2D-røntgenbilleddannelse, før de anvender MPMS til diagnostik eller behandlingsplanlægning.

> ⚠ **Advarsel:** MPMS understøtter 2D-røntgenbilleder i PNG-format. Det understøtter **ikke** tredimensionelle (3D) billedmodaliteter såsom cone-beam computertomografi (CBCT). Billeder, der kræver 3D-rekonstruktion eller volumetrisk analyse, kan ikke gennemgås i MPMS.

> ⚠ **Advarsel:** Målinger foretaget på 2D-røntgenbilleder er tilnærmelser. Afstande og vinkler kan være påvirket af fejl i projektionsgeometrien, herunder forstørrelse, geometrisk forvrængning og overlejring af overliggende anatomiske strukturer. Målte værdier må ikke anvendes som eneste grundlag for kirurgisk planlægning eller implantatplacering.

> ⚠ **Advarsel:** 2D-røntgenbilleder kan ikke vise alle patologiske tilstande. Visse fund — herunder, men ikke begrænset til, tidlig approksimal caries, fine rodfrakturer, små periapikale læsioner og læsioner, der er overlejret af tilstødende anatomi — er muligvis ikke synlige på et 2D-billede. Fravær af et fund på et 2D-røntgenbillede udelukker ikke, at der er sygdom.

> ℹ **Bemærk:** Ved kirurgiske indgreb eller behandlingsplanlægning, der kræver præcis rumlig information (for eksempel implantatplacering, vurdering af retinerede tænder eller vurdering af nervus alveolaris inferior), bør klinikeren overveje supplerende billedmodaliteter såsom CBCT i overensstemmelse med ALARA-princippet (As Low As Reasonably Achievable).

> ℹ **Bemærk:** Den diagnostiske værdi af et røntgenbillede afhænger af korrekt eksponeringsteknik, korrekt patientpositionering og klinikerens faglige kompetence. MPMS kompenserer ikke for mangler ved billedoptagelsen; det er klinikerens ansvar at tage billeder med utilstrækkelig diagnostisk kvalitet om.

## 3. Produktbeskrivelse

### 3.1 Produktvarianter

MPMS findes i to varianter.

- Version 1 er tilgængelig via browseren.
- Version 2 er en såkaldt desktopapplikation.

Desktopapplikationen er udviklet med samme kodebase som version 1.

Formålet med desktopapplikationen er at gøre det muligt for MPMS at kommunikere med røntgensensorer og/eller billedhåndteringssoftware på brugerens computer.

## 4. Regulatoriske oplysninger

MPMS er CE-mærket som medicinsk udstyr i klasse IIa (regel 11) i henhold til forordning (EU) 2017/745 (MDR) på grundlag af EU-kvalitetsstyringssystemcertifikat 28620262910 (bilag IX, kapitel I og III), udstedt den 20. november 2026 af det bemyndigede organ Intertek Medical Notified Body AB (NB 2862). Produktet er i overensstemmelse med europæiske standarder i henhold til tabel 2.

Den del af MPMS, der er medicinsk udstyr, er billedhåndteringsmodulet (Image Handling, klasse IIa, regel 11). Modulet til integration af tredjeparts røntgensoftware og de administrative moduler er ikke medicinsk udstyr og falder uden for anvendelsesområdet for forordning (EU) 2017/745. Se klassificeringsbegrundelsen (Doc 012) for den fuldstændige modulklassificering.

**Tabel 2. Overensstemmelse med europæiske standarder**

| Standard                | Navn/beskrivelse                                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| IEC 62304:2015-06       | Software til medicinsk udstyr – Livscyklusprocesser for software                                                              |
| IEC 62366-1:2015        | Medicinsk udstyr – Del 1: Anvendelse af brugervenlighedsteknik (usability engineering) på medicinsk udstyr                    |
| ISO 13485:2016          | Kvalitetsledelsessystemer – Krav til lovmæssige formål                                                                        |
| ISO 14971:2019          | Medicinsk udstyr – Anvendelse af risikoledelse i forbindelse med medicinsk udstyr                                             |
| IEC 80001-1:2010-10     | Anvendelse af risikostyring for it-netværk, der omfatter medicinsk udstyr – Del 1: Roller, ansvar og aktiviteter              |
| ISO 27001:2013          | Informationsteknologi — Sikkerhedsteknikker — Ledelsessystemer for informationssikkerhed — Krav                               |
| MEDDEV 2.12/2 rev2      | Kliniske opfølgningsundersøgelser efter markedsføring (Post-market Clinical Follow-up Studies)                                |
| MEDDEV 2.7/1 revision 4 | Klinisk evaluering: Vejledning for fabrikanter og bemyndigede organer                                                         |
| Forordning (EU) 2017/745 (MDR) | Forordningen om medicinsk udstyr — grundlag for CE-mærkningen |

### 4.1 Omfang af medicinsk udstyr

MPMS er en softwareplatform med flere moduler. CE-mærkningen med det bemyndigede organs nummer 2862 gælder udelukkende for billedhåndteringsmodulet (Image Handling), der er anført nedenfor. De øvrige moduler distribueres som en del af den kommercielle MPMS-platform, men falder uden for CE-mærkningens omfang.

| Klassificering | Moduler | CE-mærkningens omfang |
|---|---|---|
| Klasse IIa (regel 11) | Image Handling | CE-mærket i henhold til forordning (EU) 2017/745 (MDR) — NB 2862, certifikat 28620262910 |
| Klasse I (SaMD) | E-Prescription | Medicinsk udstyr; reguleret af den svenske E-hälsomyndigheten. Ikke omfattet af NB 2862's overensstemmelsesvurdering. |
| Uden for MDR's anvendelsesområde | Third-Party X-Ray Software Integration; Electronic Health Records; Medical History; Periodontal Registration; Treatment Plans; Patient Risk Evaluation; Patient Analysis; Documents; Government Audits; Pre-Assessment Claims; Patient Data Management; Appointments Management; Scheduling and Booking; Financials; Referrals; Quality Management – Incidents | Ikke medicinsk udstyr — uden for MDR's anvendelsesområde |

## 5. Erklæret formål

MPMS er beregnet til at være et værktøj til støtte for beslutningstagning og håndtering af patientoplysninger ved tandbehandling og til at indeholde en dental billedsoftware beregnet til optagelse, lagring, bearbejdning og diagnosticering af dentale billeder.

> ℹ **Bemærk:** MPMS er et diagnostisk støtteværktøj. Det erstatter ikke en selvstændig klinisk undersøgelse eller faglig vurdering. Den behandlende kliniker har det fulde ansvar for alle diagnostiske og behandlingsmæssige beslutninger.

### 5.1 Tilsigtet bruger

MPMS er beregnet til at blive anvendt af autoriserede tandlæger, autoriserede tandplejere, tandbehandlere og andet personale, der assisterer behandleren.

### 5.2 Tilsigtet patientpopulation

MPMS kan anvendes til alle typer tandplejepatienter. Produktets erklærede formål gælder uanset alder, køn, vægt og helbredstilstand. Muntra anvender ingen begrænsninger for patientmålgruppen.

### 5.3 Indikationer

Ved diagnostisk anvendelse bruges udstyret til at diagnosticere og dokumentere sygdomme og tilstande såsom caries, parodontal sygdom, tand- og kæbeskader, ved ortodontisk behandling og andre tilstande, som almenpraktiserende tandlæger og specialister inden for tandplejen møder.

> ⚠ **Advarsel:** Brugeren er indforstået med, at diagnosen stilles på grundlag af et røntgenbillede i PNG-format og ikke et DICOM-billede.

> ⚠ **Advarsel:** Ved gennemgang af diagnostiske billeder skal alle billeder i serien undersøges systematisk. Vær opmærksom på bekræftelsesbias — undgå at fokusere udelukkende på områder med mistanke om patologi.

### 5.4 Kontraindikationer

Der er ingen kendte kontraindikationer.

### 5.5 Bivirkninger

Den primære uønskede bivirkning er en fejlagtig diagnose, der fører til forkert behandling og/eller medicinering. Der er ikke registreret tilfælde af disse mulige bivirkninger under den kliniske afprøvning eller under den kliniske opfølgning efter markedsføring til dato. De uønskede bivirkninger anses for acceptable.

### 5.6 Opbevaring

MPMS er ikke forbrugsudstyr og har derfor ingen holdbarhedstid. Udstyrets levetid løber, så længe teknologien er anvendelig til det kliniske behov. MPMS har en garanteret levetid på 5 år pr. licensaftale, som kan fornys gennem softwareopdateringer og supportaftaler.

## 5.7 Sikkerhedsegenskaber

MPMS-softwaren er klinisk evalueret for at verificere, at den ikke påvirker patientsikkerheden negativt, når den anvendes som tilsigtet af autoriseret tandplejepersonale. Systemet styrer eller påvirker ikke medicinsk behandling direkte, men understøtter kliniske beslutninger ved at vise patientoplysninger og diagnostiske billeder. De primære risici ved MPMS vedrører derfor **præsentation af ufuldstændige, ændrede eller manglende oplysninger**.

For at mindske disse risici er MPMS udviklet og valideret efter følgende centrale sikkerhedsprincipper:

- **Tilgængelighed**: Sikrer, at relevante patientdata og billeder altid er tilgængelige, når der er brug for dem under behandlingen.
- **Sporbarhed**: Gør det muligt entydigt at henføre alle handlinger og ændringer i systemet til bestemte brugere, så lovkrav til dokumentation opfyldes.
- **Korrekthed**: Beskytter mod beskadigelse eller tab af data ved hjælp af automatiske sikkerhedskopier, sikker adgangskontrol og redundant hostinginfrastruktur.
- **Fortrolighed**: Begrænser adgangen til følsomme patientdata efter brugerrolle og sikrer overholdelse af GDPR og cybersikkerhedsstandarder.

Den tilsigtede bruger af MPMS er en kvalificeret sundhedsperson med klinisk uddannelse. Derfor **kræves der ingen særlig oplæring for at betjene softwaren sikkert**, men der tilbydes brugersupport og dokumentation til opstart og løbende brug.

> ⚠ **Advarsel:** Brugeren er indforstået med, at diagnosen stilles på grundlag af et røntgenbillede i PNG-format og ikke et DICOM-billede.

## 5.8 Ydeevneegenskaber

MPMS er beregnet til at understøtte diagnostisk beslutningstagning i tandplejen ved at give behandleren mulighed for at:

- Tilgå og registrere strukturerede kliniske notater,
- Optage, vise og bearbejde dentale billeder,
- Dokumentere diagnoser og behandlingsbeslutninger.

Systemet indeholder et fuldt integreret dentalt billedmodul, der kan:

- Optage billeder via kompatibelt røntgenudstyr,
- Lagre og organisere billedfiler (PNG- og JPEG-format),
- Udføre billedbearbejdning såsom **zoom, beskæring, rotation, spejlvending og lineær måling**.

> ℹ **Bemærk:** MPMS understøtter billedformaterne PNG og JPEG. Billeder i formater, der ikke understøttes, afvises automatisk af systemet og er ikke tilgængelige til diagnostisk brug.

## 5.9 Forventede kliniske fordele

MPMS støtter tandplejepersonale i diagnosticering og håndtering af tilstande såsom caries, parodontal sygdom og kæbeskader ved at give samlet adgang til patientdata og diagnostiske billeder.

De vigtigste kliniske fordele er:
- Bedre diagnostisk støtte gennem billedoptagelse af høj kvalitet og værktøjer til billedbearbejdning (zoom, rotation, måling).
- Mere præcis behandlingsplanlægning og opfølgning med strukturerede journaler og sammenligninger over tid.
- Mindre risiko for fejl ved at begrænse manuel datahåndtering og opdeling på flere systemer.
- Hurtigere adgang til patientoplysninger, også i akutte situationer, via en sikker, cloudbaseret platform.
- Bedre resultater for patienterne, herunder mindre smerte, færre komplikationer og øget livskvalitet.

## 6. Installation

![](images/installation-warn.png)
Før produktet må tages i klinisk brug, skal det installeres korrekt i henhold til <a href="https://support.muntra.se/installation/t/7">installationsvejledningen</a>.

Installationen udføres på en eller flere computere i et netværk. Computerne kan være tilsluttet en fælles server, der lagrer røntgensoftwarens database med patientoplysninger og billeder. Hver computer i et behandlingsrum er en arbejdsstation med tilsluttet udstyr såsom sensorer og kameraer samt tredjepartssoftware såsom drivere. I Muntra gemmes indstillinger centralt. Hver arbejdsstation kan have yderligere indstillinger, som kan være forskellige fra computer til computer.

Ved installation af en arbejdsstation vælges de plugins, der er nødvendige for det tilsluttede udstyr. Udstyrets drivere og pluginet kan indeholde yderligere indstillinger, f.eks. til billedforbedring. Justering af disse indstillinger, kalibrering af røntgenbilledsystemet og kalibrering af skærmen skal udføres i henhold til <a href="https://support.muntra.se/installation/t/7">installationsvejledningen</a>, før klinisk brug finder sted.

Se vejledningerne om <a href="https://support.muntra.se/installation/t/7">installation</a>, <a href="https://support.muntra.se/clinic-settings/t/9">klinikindstillinger</a> og <a href="https://support.muntra.se/user-settings/t/8">brugerindstillinger</a> for yderligere oplysninger.

> ℹ **Bemærk:** En liste over understøttet billedhardware (sensorer, kameraer) vedligeholdes i <a href="https://support.muntra.se/installation/t/7">installationsdokumentationen</a>. Brug kun billedudstyr, der er bekræftet som kompatibelt med MPMS. For udstyr, der ikke står på listen, skal Muntra AB kontaktes, før klinisk brug forsøges.

![](images/internet-warning.png)


### 6.1 It- og informationssikkerhed 

![](images/security-warning.png)

Muntra prioriterer informationssikkerhed højest og følger branchens bedste praksis for beskyttelse af patientdata og kliniske arbejdsgange. Brugerne opfordres altid til at opretholde god sikkerhedspraksis lokalt, men Muntra-systemet er designet til at beskytte mod uautoriseret adgang, også ved lokale sårbarheder.

Adgang til Muntra kræver sikker multifaktorgodkendelse (MFA) med en identitet, der ikke er gemt lokalt på enheden. Hver login-session verificeres mod Muntras centrale godkendelsesservere. Al kommunikation mellem klientenheder og Muntras servere er krypteret.

Der gemmes ingen følsomme patientdata lokalt på klientcomputere. Alle oplysninger i systemet behandles og lagres sikkert i Muntras cloudinfrastruktur, som drives af certificerede leverandører, der overholder gældende standarder for sikkerhed og tilgængelighed.

Rettigheder og adgangsniveauer administreres centralt af hver kliniks administrator. Det giver streng kontrol med adgangen til både patientoplysninger og forretningskritiske oplysninger i overensstemmelse med GDPR og anden gældende lovgivning.

### 6.2 Systemkrav

For at sikre sikker og effektiv brug af MPMS gælder følgende minimumskrav til systemet:

**Skærmkrav ved diagnostisk billedgennemgang:**

- Mindste skærmopløsning: 1920 × 1080 pixel (Full HD)
- Anbefalet skærmstørrelse ved diagnostisk billedgennemgang: 23–24 tommer (mindst 23 tommer)
- Placer arbejdsstationen, så direkte lys og genskin på skærmen begrænses under diagnostisk billedgennemgang
- Lad skærmen varme op i mindst 5 minutter, før der foretages diagnostisk billedgennemgang
- Et IPS- eller PVA-panel anbefales frem for TN-paneler for optimal diagnostisk billedkvalitet.

> ⚠ **Advarsel:** Brug af en skærm, der ikke opfylder mindsteopløsningen på 1920 × 1080 pixel og en mindstestørrelse på 23 tommer, kan forringe den diagnostiske fortolkning af røntgenbilleder og øge risikoen for fejldiagnose. Diagnostisk billedgennemgang må ikke foretages på skærme under disse specifikationer.

**Browser og forbindelse:**

- En understøttet, opdateret webbrowser (se https://support.muntra.se for den aktuelle liste over understøttede browsere)
- En stabil internetforbindelse er påkrævet (MPMS er en cloudbaseret applikation)

**Billedoptagelse (CaptureBackend):**

- Windows-arbejdsstation med .NET Framework 4.7.2 eller nyere
- Kompatibel billedhardware (se afsnit 6 for understøttet udstyr)

## 7. Brugsanvisning

![](images/ifu-warning.png)

### FORSIGTIG

Sikkerhedskopiering sker i øjeblikket ikke i realtid, men hver nat.

Nedenfor præsenteres softwarens grundlæggende funktioner. Bemærk, at udseende og funktioner kan variere afhængigt af aktuelle indstillinger og tilsluttet udstyr. Alle patientoplysninger i eksemplerne nedenfor er fiktive.

### 7.1 Håndtering af patientdata

MPMS understøtter håndtering af patientjournaler og personoplysninger. Brugeren kan blandt andet oprette en ny patient, finde patienter og redigere personoplysninger.

#### 7.1.1 Patientsøgning

Patientsøgningen i Muntra er altid tilgængelig, uanset hvor du befinder dig i systemet. Du kan søge efter en patient ved hjælp af følgende oplysninger: navn, personnummer (CPR-nummer), adresse, postnummer, by, telefonnummer eller patient-id.

Indtast mindst to tegn for at starte en søgning. Klik på den ønskede række for at vælge en patient fra listen.

Som indlogget bruger kan du også få vist en liste over de 8 patienter, du senest har søgt efter, ved at klikke på rullepilen i søgefeltet. Det giver hurtigere navigation og kontinuitet i patientarbejdet.

### 7.2 Tidsstyring

MPMS' tidsstyringsfunktioner omfatter taktisk planlægning, planlægning af patientbehandlinger, aftalestyring og påmindelser om aftaler. Det omfatter f.eks.

<ul>
- at oprette påmindelser til patienten om aftaler efter behandling
- at oprette, redigere og slette patientaftaler
- at oprette og planlægge e-mails, sms'er og breve for at øge sandsynligheden for, at patienten møder op til aftalen
</ul>
Se vejledningen om <a href="https://support.muntra.se/time-management/t/6">tidsstyring</a> for yderligere oplysninger.

### 7.3 Behandling

MPMS' behandlingsfunktioner omfatter en lang række behandlingsrelaterede processer, der dækker planlægning, udførelse og opfølgning.

#### 7.3.1 Behandlingsplanlægning

MPMS' funktioner til behandlingsplanlægning har til formål at gøre det muligt at udarbejde en plan for forbedring af patientens helbredstilstand. Det omfatter et letforståeligt patientdokument, der beskriver det foreslåede behandlingsforløb. Det omfatter planlægning og hænger derfor også sammen med håndtering af tilskudsanmodninger.

Se vejledningen om <a href="https://support.muntra.se/treatment-planning/t/16">behandlingsplanlægning</a> for yderligere oplysninger.

#### 7.3.2 Journalføring

![](images/medical-records-mgmt-warning.png)
MPMS giver behandlere støtte til at oprette, gemme, redigere og fjerne journaloplysninger i overensstemmelse med gældende love og regler.

Se vejledningen om <a href="https://support.muntra.se/medical-records-management/t/14">journalføring</a> for yderligere oplysninger.

#### 7.3.3 Recepter

MPMS' e-receptmodul gør det muligt for behandleren at oprette og sende en elektronisk recept, der straks kan ekspederes på et lokalt apotek (gælder udvalgte markeder).

Se vejledningen om <a href="https://support.muntra.se/medical-prescription/t/10">recepter</a> for yderligere oplysninger.

#### 7.3.4 Henvisninger

MPMS' henvisningsmodul gør det muligt for behandleren straks at dele henvisninger med enhver behandler, der er registreret i MPMS. Det omfatter sikre, gensidige konsultationssvar mellem f.eks. almenpraktiserende behandlere og specialister.

Se vejledningen om <a href="https://support.muntra.se/referral/t/19">henvisninger</a> for yderligere oplysninger.

#### 7.3.5 Røntgen

![](images/xray-warning.png)
MPMS kan integreres med relevante røntgensoftwareløsninger. MPMS har desuden sin egen funktion til billedoptagelse og billedhåndtering.

> ⚠ **Advarsel:** Brugeren er indforstået med, at diagnosen stilles på grundlag af et røntgenbillede i PNG-format og ikke et DICOM-billede.

> ⚠ **Advarsel:** Hvis et optaget billede har utilstrækkelig diagnostisk kvalitet (f.eks. på grund af bevægelsesartefakter, forkert eksponering eller positioneringsfejl), skal billedet tages om, før det anvendes til kliniske beslutninger.

> ⚠ **Advarsel:** Ved en netværksafbrydelse gemmes optagne billeder midlertidigt lokalt på arbejdsstationen. Kontrollér, at alle billeder er uploadet til serveren, før sessionen lukkes.

##### 7.3.5.1 Brugergrænseflade for røntgen

![](images/UI.png)

Klik på billedikonet øverst til højre i MPMS for at åbne Muntras røntgengrænseflade. Det åbner billedvisningen for den aktuelt valgte patient.

I denne visning vises alle patientens tidligere optagne røntgenbilleder og øvrige billeder. Grænsefladen er opdelt i to kolonner:
- Venstre kolonne viser strukturerede billedopsætninger (mounts), der gør sammenligning og diagnosticering lettere.
- Højre kolonne viser enkeltbilleder (“løse” billeder), der ikke indgår i en opsætning.

Dette layout gør det let at gennemgå tidligere billeder sammen med nye optagelser.

Dobbeltklik på et billede for at åbne det. 

##### 7.3.5.2 Bearbejdning af billeder

![](images/Manipulate.png)

I MPMS kan du let bearbejde dentale billeder til støtte for diagnostik og behandling. Når et billede er åbnet, vises en værktøjslinje over billedet og en ekstra værktøjsmenu til venstre.

Menuerne indeholder en række funktioner såsom zoom, rotation, spejlvending, beskæring og måleværktøjer. Hvert ikon repræsenterer en funktion, der hjælper dig med at justere og fortolke billedet.

> ⚠ **Advarsel:** Kontrollér altid billedets orientering (venstre/højre, over-/underkæbe), før billedet anvendes til diagnostik eller behandlingsplanlægning. Brug værktøjerne til rotation og spejlvending til at rette orienteringen, hvis det er nødvendigt.

I den øverste menu finder du:

![](images/rotate.png) Klik på rotationsikonet i værktøjslinjen over billedet for at rotere et billede i MPMS. Hvert klik roterer billedet 90 grader med uret. Gentag efter behov for at opnå den ønskede orientering.

![](images/flipp.png) Klik på spejlvendingsikonet i værktøjslinjen over eller ved siden af billedet for at spejlvende et billede i MPMS. Brug ikonet for vandret spejlvending til at spejle billedet fra venstre mod højre. Brug ikonet for lodret spejlvending til at vende billedet på hovedet.

![](images/zoom.png) Du kan zoome ind eller ud på et billede i MPMS på følgende måder: Klik på zoomikonet i værktøjslinjen over eller ved siden af billedet for at aktivere zoomtilstand. Brug musens rullehjul til at zoome direkte ind og ud.

![](images/measure.png) Klik på måleikonet i billedets værktøjslinje for at aktivere måleværktøjet og måle afstande i et billede i MPMS. Venstreklik derefter på billedet, hold knappen nede, træk til det ønskede slutpunkt, og slip for at afslutte målingen. Den målte afstand vises som en linje med værdier direkte på billedet.

I venstre menu finder du:

![](images/adjust.png) Klik på justeringsikonet i billedets værktøjslinje for at justere billedet i MPMS. Det åbner en menu med indstillinger for lysstyrke, kontrast, farvemætning, invertering og gråtoner. Klik og træk skyderen ved hver indstilling fra venstre mod højre eller fra højre mod venstre for at justere billedet efter behov. Ændringerne anvendes i realtid, så du kan finjustere billedet for optimal synlighed.

![](images/crop.png) Klik på beskæringsikonet i billedets værktøjslinje for at beskære et billede i MPMS. Klik og træk derefter for at vælge det område, du vil beholde. Bekræft beskæringen for at anvende ændringen.

![](images/draw.png) Klik på tegneikonet i billedets værktøjslinje for at tegne på et billede i MPMS. Vælg den ønskede stregtykkelse og farve (hvis relevant). Venstreklik og træk på billedet for at tegne på fri hånd.

##### 7.3.5.3 Kalibrering af et billede
![](images/warning-calibrate.png)

![](images/calibrate.png) Klik på kalibreringsikonet for at kalibrere et billede. Klik derefter, og hold venstre museknap nede, mens du trækker en linje hen over billedet for at angive kalibreringsafstanden. Når du slipper museknappen, vises en dialogboks, hvor du kan indtaste den faktiske længde af den linje, du har tegnet. Denne værdi bruges til at kalibrere målinger i billedet.


#### 7.3.6 Filhåndtering

MPMS' fillagring gør det muligt for behandlere at gemme og sikkerhedskopiere dokumenter hurtigt og sikkert. Det kan f.eks. vedrøre behandlingshistorik, økonomi og kommunikation med myndigheder.

Se vejledningen om <a href="https://support.muntra.se/file-handling/t/11">filhåndtering</a> for yderligere oplysninger.

### 7.4 Økonomi

MPMS understøtter håndtering af tilskudsanmodninger, fakturaer og betalinger. Alle økonomiske transaktioner afspejles i den enkelte organisations bogføring og rapportering.

#### 7.4.1 Tilskudsanmodninger

MPMS gør det muligt for behandlere at sende anmodninger til offentlige myndigheder, så relevante tilskud udbetales korrekt og sikkert.

Se vejledningen om <a href="https://support.muntra.se/claims-handling/t/4">tilskudsanmodninger</a> for yderligere oplysninger.

#### 7.4.2 Fakturering

MPMS' faktureringsfunktioner omfatter både direkte patientbetalinger og almindelige fakturaer. De giver en række muligheder for at oprette kundetilgodehavender, håndtere forudbetalinger og sikre, at klinikken får sin betaling effektivt.

Se vejledningen om <a href="https://support.muntra.se/invoicing/t/3">fakturering</a> for yderligere oplysninger.

#### 7.4.3 Bogføring

MPMS har fuld understøttelse af bogføring for organisationen i overensstemmelse med lokale love og regler.

Se vejledningen om <a href="https://support.muntra.se/accounting/t/13">bogføring</a> for yderligere oplysninger.

#### 7.4.4 Rapportering

Behandlere kan forbedre organisationens og klinikkens resultater ved hjælp af enkle og gennemsigtige rapporter.

Se vejledningen om <a href="https://support.muntra.se/reporting/t/2">rapportering</a> for yderligere oplysninger.

### 7.5 Øvrigt

#### 7.5.1 Samarbejdspartnere

Behandlere, der bruger MPMS, får adgang til Muntras samarbejdspartnere, som leverer supplerende værdiskabende tjenester. Det omfatter f.eks. udbydere af betalings- og fakturatjenester. MPMS' modul for samarbejdspartnere gør det muligt at administrere disse partnere.

Se vejledningen om <a href="https://support.muntra.se/sourcing/t/17">samarbejdspartnere</a> for yderligere oplysninger.

## 8. Indberetning af problemer

Hvis der sker en ulykke eller hændelse ved brug af MPMS med skade på en patient eller en bruger, eller hvis der opstår en situation, hvor skade eller fejlbehandling kunne være sket, skal Muntra AB straks underrettes, så hændelsen kan undersøges og indberettes til myndighederne.

Formålet med denne brugsanvisning er at give en tilstrækkelig beskrivelse af produktet til, at det kan anvendes til sit erklærede formål på en sikker og effektiv måde. Det er vigtigt, at alle brugere af systemet har læst brugsanvisningen og følger alle sikkerhedsforanstaltninger. Hvis der opdages fejl eller mangler i brugsanvisningen, bedes Muntra AB underrettet.

Brugersupport ydes primært af Muntra AB via telefon, e-mail, chat eller fjernopkobling for at løse problemer.

### 8.1 Indberetning af alvorlige hændelser

Alle alvorlige hændelser i forbindelse med brug af Muntra Journal skal indberettes til fabrikanten og til den kompetente myndighed i det land, hvor hændelsen fandt sted.

I henhold til forordning (EU) 2017/745 (MDR) defineres en alvorlig hændelse som enhver hændelse, der direkte eller indirekte har ført til, kunne have ført til eller kan føre til et af følgende:
- En patients, brugers eller anden persons død,
- En midlertidig eller varig alvorlig forringelse af en patients, brugers eller anden persons helbredstilstand,
- En alvorlig trussel mod folkesundheden.

I Danmark er den kompetente myndighed Lægemiddelstyrelsen. Kontaktoplysninger findes på www.laegemiddelstyrelsen.dk. I Sverige er den kompetente myndighed Läkemedelsverket (www.mpa.se).

### 8.2 Fejl i tilsluttet udstyr

Der kan tilsluttes forskelligt udstyr fra andre leverandører til Muntra, f.eks. sensorer og kameraer. Hvis udstyret ikke kan tilsluttes eller ikke fungerer korrekt, skal du først kontrollere, at det understøttes af MPMS, og at det er installeret korrekt i henhold til <a href="https://support.muntra.se/installation/t/7">installationsvejledningen</a>. Kontakt derefter den distributør, der har leveret eller installeret udstyret, for fejlfinding. Hvis problemet ser ud til at skyldes en fejl i applikationen, skal du kontakte Muntra AB.

### 8.3 Applikationsfejl

Hvis der opstår en applikationsfejl i MPMS, vises en særlig fejlmeddelelse med en fejlkode. Det er vigtigt at underrette Muntra AB med henblik på fejlfinding, så produktet kan forbedres. Alle applikationsfejl gemmes i en log.

De mest almindelige fejl er desuden forklaret og om muligt løst i <a href="https://support.muntra.se/error-handling/t/20">Muntras fejlhåndtering</a>.

## 9 Revisionshistorik

| Revision | Dato       | Beskrivelse af ændring                                                                   | Godkendt af             |
|--------------|------------|------------------------------------------------------------------------------------------|-------------------------|
| Rev0         | 2019-10-23 | Første udgave af brugsanvisningen                                                        | Niels Rask-Andersen     |
| Rev1         | 2020-11-18 | Erklæret formål opdateret, installationsvejledning tilføjet                              | Niels Rask-Andersen     |
| Rev2         | 2021-07-05 | CE-mærke tilføjet, mærkning præciseret, sikkerhedsforanstaltninger opdateret             | Niels Rask-Andersen     |
| Rev3         | 2022-05-19 | Revideret med medicinske symboler, produktbeskrivelse opdateret                          | Niels Rask-Andersen     |
| Rev4         | 2025-03-30 | Overgang fra MDD til MDR, oplysninger om sikkerhed og ydeevne samt forventede fordele tilføjet. | Pontus Green     |
| Rev5         | 2026-02-22 | PNG/DICOM-forbehold tilføjet (afsnit 2, 5.3, 5.7, 7.3.5). Risikokontroludsagn efter ISO 14971 tilføjet: forbehold om diagnostisk støtteværktøj (5), advarsel om bekræftelsesbias (5.3), understøttede billedformater (5.8), henvisning til understøttet hardware (6), vejledning om omtagning ved utilstrækkelig billedkvalitet (7.3.5), meddelelse om lokal mellemlagring ved netværksafbrydelse (7.3.5), kontrol af billedorientering (7.3.5.2). | Pontus Green     |
| Rev6         | 2026-03-01 | Identifikation af bemyndiget organ tilføjet (afsnit 4). Omfang af medicinsk udstyr og modulklassificering tilføjet (afsnit 4.1). Forholdsregler for brugere tilføjet (afsnit 2). Skærm- og systemkrav tilføjet (afsnit 6.2). Udsagn om softwarens levetid tilføjet (afsnit 5.6). | Pontus Green     |
| Rev7         | 2026-05-10 | Opdateret efter Intertek NC Maj 1 (TD00674-001, runde 2). (1) Afsnit 2.1 tilføjet — Begrænsninger ved 2D-røntgenbilleddannelse (MDR bilag I 23.4(s), 23.4(g)). (2) Tilsagn om levering af trykte eksemplarer inden for 7 dage tilføjet (forordning (EU) 2021/2226, art. 4, stk. 2). (3) Liste over steder, hvor eIFU er tilgængelig, tilføjet på forsiden. (4) Udsagn om CE-mærkning (afsnit 1, 4, 4.1) præciseret, så de afspejler, at overensstemmelsesvurderingen efter MDR var i gang. (5) Skærmkrav i afsnit 6.2 opdateret til 1920 × 1080 pixel og 23–24 tommer i overensstemmelse med risikokontrolforanstaltningerne for fare RM-RAD-03. | Pontus Green     |
| Rev8         | 2026-08-14 | Basis-UDI-DI og UDI-DI, anbefaling om paneltype, udsagn om modulomfang og henvisning til softwareversion tilføjet i henhold til IFU Consistency Checklist (EIFU-02). | Pontus Green     |
| Rev9         | 2026-12-09 | CE-mærkning i henhold til forordning (EU) 2017/745 (MDR) med det bemyndigede organ Intertek (NB 2862), certifikat 28620262910: mærkatbillede og regulatorisk status (afsnit 1, 4, 4.1) opdateret; henvisninger til MDD og artikel 120 fjernet. Produktnavn tilpasset certifikatet: Muntra Practice Management System. Katalognummer (REF) tilpasset mærkaten: MPMS. UDI-format på mærkaten angivet (afsnit 1). Gennemgået i henhold til IFU Consistency Checklist (EIFU-02). Første udgave på dansk. | Pontus Green     |
