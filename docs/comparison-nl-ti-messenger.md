# Vergelijking: Nederlandse Healthcare Messaging vs. Duitse TI-Messenger

Dit document vergelijkt de Nederlandse aanpak voor instant messaging in de zorg (op basis van de NUTS/mCSD-specificatie) met de Duitse TI-Messenger standaard van gematik.

**Stand: 29 december 2026.** De Nederlandse kant volgt de [specificatie](../specificatie.md) (versie 0.2.2), de afspraken uit het overleg van de Matrix-pilots (26 november tot en met 17 december 2026) en de Generieke Functie Adressering (implementatiegids 26.2.0, trial use). Waar een afspraak nog niet in de specificatie staat, verwijst de tekst naar het issue. De Duitse kant volgt de specificaties van gematik van 29 september 2026 (TI-M Basis 1.3.0, TI-M Pro 1.2.0, TI-M ePA 1.3.1) en de VZD-FHIR-Directory 1.7.0.

## Changelog

| Datum | Wijziging |
| --- | --- |
| 2026-12-29 | Nederlandse kant bijgewerkt naar de stand van december 2026 en Duitse kant gecorrigeerd aan de hand van de specificaties van gematik. Nieuwe sectie 7 (Versleuteling & Olm); de conclusie is daardoor sectie 8. Referenties aangevuld. Details hieronder. |
| 2025-11-26 | Eerste versie. |

**Wijzigingen van 29 december 2026, Nederlandse kant:**

- **Adressering (secties 2, 4 en 5)**: Het LRZa is een centraal register van zorgaanbieders, zonder zorgverleners. De zorgverleners staan met hun Matrix-ID in een los adresboek (mCSD) per organisatie, in `PractitionerRole.telecom` en niet meer in `Practitioner.telecom`. In de pilot staan alle deelnemers in één gedeelde directory, omdat de pilot de adressering niet test
- **Identiteit (sectie 3)**: Eén Matrix-ID per zorgverlener per zorgaanbieder. Een applicatie van een andere leverancier maakt geen tweede ID aan, maar werkt als client op de homeserver waar het ID thuishoort
- **Zorgnetwerk (sectie 6)**: Een Space staat voor een hulpvraag en niet meer voor het hele zorgnetwerk van een cliënt; meerdere Spaces per cliënt zijn toegestaan. De cliëntcontext gaat via Olm naar de ontvanger en staat niet meer in de uitnodiging
- **Versleuteling (sectie 7, nieuw)**: End-to-end-versleuteling staat aan, en Olm draagt de cliëntcontext

**Wijzigingen van 29 december 2026, Duitse kant:**

- **Homeserver**: Een Messenger-Service met een eigen Matrix-domein per organisatie. Er stond: een homeserver per provider
- **Registrierungs-Dienst**: Onderdeel van de dienst van elke aanbieder. Er stond: een centrale dienst
- **Inloggen**: Met een methode van de organisatie; smartcards zijn alleen nodig voor de registratie en de directory. Er stond: inloggen met een smartcard via een centrale IDP
- **Toelating**: Door gematik, met hosting in Duitsland, de EU/EER of Zwitserland. Er stond: accreditatie door het BSI en hosting in Duitsland
- **Wie mag wie uitnodigen**: Instellingen per gebruiker, gehandhaafd door de dienst van de ontvanger. Er stond: een allowlist per organisatie
- **Directory**: Toegevoegd dat zorgverleners in de centrale directory staan en hun Matrix-adres zelf toevoegen
- **Patiëntcontext**: Toegevoegd dat de casusverwijzing in een kamer is ingetrokken (TI-M Basis 1.1.2, maart 2025), en dat TI-M Connect nog in afstemming is
- **Versleuteling**: Toegevoegd dat end-to-end-versleuteling verplicht wordt ondersteund en standaard aan staat

## Samenvatting

| Aspect            | Nederlandse Aanpak                                             | Duitse TI-Messenger                                         |
|-------------------|----------------------------------------------------------------|-------------------------------------------------------------|
| **Protocol**      | Matrix                                                         | Matrix                                                      |
| **Directory**     | Centraal LRZa voor organisaties, adresboek (mCSD) per organisatie voor zorgverleners | Centrale VZD-FHIR-Directory voor organisaties en zorgverleners |
| **Vertrouwen**    | Adresboek-verificatie + UZI/URA 3PIDs                          | Federatielijst + smartcards (SMC-B/eHBA) voor registratie en directory |
| **Federatie**     | Open federatie, vindbaar via LRZa en adresboek                 | Gesloten federatie via federatielijst                       |
| **Adressering**   | URA→LRZa→adresboek→Matrix ID                                   | TelematikID→VZD→Matrix ID                                   |
| **Matrix-ID**     | Eén per zorgverlener per zorgaanbieder                         | Account bij de Messenger-Service van de organisatie         |
| **Versleuteling** | End-to-end (Olm/Megolm) aan; Olm ook voor de cliëntcontext     | End-to-end (Olm/Megolm) verplicht ondersteund, standaard aan |
| **Cliëntcontext** | Space per hulpvraag; context via Olm naar de ontvanger         | Geen cliëntcontext in Matrix; koppeling in het bronsysteem  |

---

## 1. Matrix Protocol Gebruik

### Nederlandse Aanpak

- **Provider-gehoste homeservers**: Zorgaanbieders kiezen een leverancier die een (multi-tenant) homeserver host
- **Eén Matrix-ID per zorgverlener per zorgaanbieder**: Het Matrix-ID hoort bij de aanstelling, niet bij de persoon alleen of bij een applicatie (zie sectie 3)
- **Organisatie kan wisselen**: Via het migratieprotocol kan een organisatie van provider wisselen met behoud van zorgcontexten
- **Volledige federatie**: Standaard Matrix Server-Server API voor cross-organisatie communicatie
- **Geen centrale proxy**: Directe federatie tussen homeservers
- **Homeserver-adres via de adressering**: Het homeserver-adres wordt op organisatieniveau gepubliceerd. Een eigen code voor het type endpoint (`connectionType`) bestaat nog niet; dat is een open punt in de specificatie
- **Versleuteling**: End-to-end-versleuteling staat aan (zie sectie 7)

### Duitse TI-Messenger

- **Messenger-Service per organisatie**: Elke organisatie krijgt een eigen Messenger-Service (homeserver plus proxy) met een eigen Matrix-domein, geleverd door een TI-Messenger-aanbieder. Een aanbieder mag meerdere domeinen in één installatie draaien, mits ze logisch gescheiden zijn
- **Messenger-Proxy**: Alle in- en uitgaande communicatie van de homeserver loopt via een proxy die controleert of het andere domein tot de federatie hoort. De proxy mag een logisch onderdeel van de homeserver zijn
- **Gesloten federatie**: Alleen Matrix-domeinen op de federatielijst kunnen met elkaar communiceren
- **Toelating door gematik**: Producten en aanbieders hebben een toelating (Zulassung) van gematik nodig. De beveiligingseisen stelt gematik op in overleg met het BSI. Hosting moet in Duitsland, een lidstaat van de EU of de EER, of Zwitserland plaatsvinden
- **Versleuteling**: End-to-end-versleuteling is verplicht ondersteund en staat standaard aan (zie sectie 7)

### Vergelijking

| Eigenschap | NL | DE |
|------------|----|----|
| Homeserver model | Multi-tenant per leverancier: meerdere organisaties op één homeserver | Eigen Matrix-domein per organisatie, gehost door een aanbieder |
| Directe federatie | Ja | Nee (via proxy) |
| Expliciete federatielijst | Nee | Ja |
| Centrale controle | Minimaal | Significant |
| Server locatie-eis | Nee | Ja (Duitsland, EU/EER of Zwitserland) |
| Leverancier wisselen | Ja (migratieprotocol) | Geen procedure in de specificaties gevonden |
| End-to-end-versleuteling | Aan; nog niet beschreven in specificatie 0.2.2 | Verplicht ondersteund, standaard aan |

---

## 2. Architectuur & Structuur

### Nederlandse Aanpak

```
┌─────────────────────────────────────────────────────────────┐
│        Centraal register, adresboek per organisatie         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────┐   ┌──────────────┐        │
│   │ Leverancier X (multi-tenant)│   │ Leverancier Y│        │
│   │ ┌─────────────────────────┐ │   │ ┌──────────┐ │        │
│   │ │      Homeserver         │◄────┼─►Homeserver│ │ Matrix │
│   │ │  (Org A, Org B, ...)    │ │   │ │ (Org C)  │ │ Feder. │
│   │ └─────────────────────────┘ │   │ └──────────┘ │        │
│   └─────────────────────────────┘   └──────────────┘        │
│                                                             │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│   │ Adresboek A  │  │ Adresboek B  │  │ Adresboek C  │      │
│   │ (mCSD)       │  │ (mCSD)       │  │ (mCSD)       │      │
│   │ zorgverlener │  │ zorgverlener │  │ zorgverlener │      │
│   │ + Matrix-ID  │  │ + Matrix-ID  │  │ + Matrix-ID  │      │
│   └──────────────┘  └──────────────┘  └──────────────┘      │
│            ▲              ▲                 ▲               │
│            │  Endpoint per organisatie      │               │
│            └──────────────┬─────────────────┘               │
│                           │                                 │
│   ┌───────────────────────┴─────────────────────────┐       │
│   │ LRZa: centraal register van zorgaanbieders      │       │
│   │ (organisaties, locaties, diensten, endpoints)   │       │
│   │ Geen zorgverleners, dus geen Matrix-ID's.       │       │
│   │ Afnemers zoeken in een lokale replica.          │       │
│   └─────────────────────────────────────────────────┘       │
│                                                             │
│   Tot het LRZa bruikbaar is: NUTS Discovery (interim).      │
│   Pilot 2026/27: één gedeelde mCSD-directory.               │
└─────────────────────────────────────────────────────────────┘
```

**Kerncomponenten:**
- **Matrix Homeserver**: Multi-tenant, gehost door leverancier (meerdere organisaties per homeserver)
- **LRZa**: Centraal landelijk register van zorgaanbieders met hun diensten, locaties en endpoints, onderdeel van de Generieke Functie Adressering. Afnemers zoeken niet in het LRZa zelf maar in een lokale replica. Zorgverleners (`Practitioner` en `PractitionerRole`) vallen buiten het LRZa, omdat er geen wettelijke grondslag is om hun gegevens daar te verwerken
- **Adresboek (mCSD)**: Per organisatie een eigen FHIR-directory met de zorgverleners en hun Matrix-ID's, los van het LRZa. De specificatie gaat ervan uit dat het LRZa per organisatie een Endpoint naar dit adresboek bevat; de implementatiegids van de Generieke Functie Adressering beschrijft dat koppelvlak nog niet
- **NUTS Discovery**: Interim oplossing om het adresboek bij een URA-nummer te vinden, totdat het LRZa daarvoor bruikbaar is
- **Gedeelde directory in de pilot**: In de pilot 2026/27 staan alle deelnemers in één mCSD-directory, omdat de pilot de adressering niet test. Zodra de Generieke Functie Adressering publiek beschikbaar is, volgt de adressering de route van de Generieke Functie ([issue 11](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/11))
- **IdentityServer (ma1sd)**: 3PID naar Matrix ID mapping
- **Migratieprotocol**: Organisaties kunnen van leverancier wisselen met behoud van rooms/spaces

### Duitse TI-Messenger

```
┌─────────────────────────────────────────────────────────────┐
│                    Gecentraliseerd Model                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────────────┐      ┌──────────────────────┐    │
│   │ VZD-FHIR-Directory   │      │ IDP-Dienst           │    │
│   │ (centraal)           │      │ (centraal)           │    │
│   │ + federatielijst     │      │ smartcards: SMC-B,   │    │
│   │                      │      │ eHBA                 │    │
│   └──────────┬───────────┘      └──────────────────────┘    │
│              │ federatielijst                               │
│        ┌─────┴──────────────────────┐                       │
│        ▼                            ▼                       │
│   ┌──────────────────┐      ┌──────────────────┐            │
│   │ Aanbieder A      │      │ Aanbieder B      │            │
│   │ Registrierungs-  │      │ Registrierungs-  │            │
│   │ Dienst           │      │ Dienst           │            │
│   │ ┌──────────────┐ │      │ ┌──────────────┐ │            │
│   │ │    Proxy     │◄├──────┤►│    Proxy     │ │            │
│   │ └──────┬───────┘ │      │ └──────┬───────┘ │            │
│   │ ┌──────▼───────┐ │      │ ┌──────▼───────┐ │            │
│   │ │  Homeserver  │ │      │ │  Homeserver  │ │            │
│   │ │   (Org 1)    │ │      │ │   (Org 2)    │ │            │
│   │ └──────────────┘ │      │ └──────────────┘ │            │
│   └──────────────────┘      └──────────────────┘            │
│                                                             │
│   Per organisatie een eigen Messenger-Service               │
│   (proxy + homeserver) met een eigen Matrix-domein          │
└─────────────────────────────────────────────────────────────┘
```

**Kerncomponenten:**
- **Messenger-Service**: Per organisatie een Matrix-homeserver met Messenger-Proxy en een eigen Matrix-domein, geleverd door een TI-Messenger-aanbieder
- **Messenger-Proxy**: Verplichte gateway voor alle in- en uitgaande communicatie van de homeserver
- **Registrierungs-Dienst**: Onderdeel van de dienst van elke aanbieder, niet centraal. Hier bestelt en beheert een organisatie haar Messenger-Services, en hier haalt de proxy de federatielijst op
- **VZD-FHIR-Directory**: Centrale nationale directory met organisaties en zorgverleners. Levert ook de federatielijst
- **IDP-Dienst**: Centrale dienst die organisaties en zorgverleners aan de hand van hun smartcard identificeert, voor de registratie en voor toegang tot de directory

### Vergelijking

In beide landen staan de homeservers decentraal bij leveranciers en beheert elke organisatie haar eigen accounts. Het verschil zit in wat centraal is geregeld.

De Nederlandse aanpak is **decentraal waar het om personen en toelating gaat**: het register van organisaties is centraal (het LRZa, met lokale replica's), maar elke organisatie beheert haar eigen adresboek met zorgverleners, en er is geen centrale lijst van wie mag federeren.

De Duitse aanpak is **gecentraliseerd voor controle**: één centrale directory met organisaties en zorgverleners, één centrale federatielijst, en verplichte proxies die al het verkeer tegen die lijst controleren.

---

## 3. Vertrouwen & Authenticatie

### Nederlandse Aanpak

**Vertrouwensmodel: Gedistribueerd via 3PIDs**

```
Zorgverlener authenticeert
         │
         ▼
    Organisatie IdP
         │
         ▼
┌────────────────────┐
│ UZI-nummer         │ ─── Persoonlijke zorgverlener ID
│ URA-nummer         │ ─── Organisatie ID
│ Rolcode (SNOMED)   │ ─── Functie/specialisme
└────────────────────┘
         │
         ▼
    Matrix Account
    (3PIDs opgeslagen)
```

**Mechanismen:**
- **UZI-nummer**: Unieke Zorgverlener Identificatie (persoonlijk)
- **URA-nummer**: Unieke Zorgaanbieder Registratie (organisatie)
- **Rolcode**: SNOMED CT code voor specialisme
- **Adresboek (mCSD)**: Per organisatie een directory met de FHIR resources van haar zorgverleners (`Practitioner`, `PractitionerRole`), los van het LRZa
- **3PID lookup**: Reverse lookup van Matrix ID naar FHIR resources

**Eén Matrix-ID per zorgverlener per zorgaanbieder** (besluit van december 2026, zie [issue 13](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/13) en [issue 16](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/16); specificatie 0.3.0 is in review):
- Het Matrix-ID hoort bij de aanstelling: de combinatie van zorgverlener en zorgaanbieder. Wie voor drie zorgaanbieders werkt, heeft drie Matrix-ID's, net als e-mailadressen
- Het Matrix-ID staat op de homeserver die de zorgaanbieder heeft gekozen en is vindbaar in `PractitionerRole.telecom`
- Een tweede applicatie leidt niet tot een tweede Matrix-ID. Een applicatie van een andere leverancier werkt als client op de homeserver waar het Matrix-ID thuishoort: de applicatie registreert zich daar als client, de zorgverlener meldt zich aan via de OAuth 2.0-API van Matrix, en de applicatie krijgt een sessie met een eigen apparaat. De stappen worden nog uitgewerkt ([issue 14](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/14))

**Verificatie:**
- Elk systeem kan onafhankelijk de 3PIDs verifiëren via het adresboek (mCSD)
- Geen centrale autoriteit nodig voor runtime verificatie
- Vertrouwen gebaseerd op FHIR resources in het adresboek (Practitioner, PractitionerRole)

### Duitse TI-Messenger

**Vertrouwensmodel: centrale toelating, smartcard bij de registratie**

De smartcards en de centrale IDP-Dienst stellen vast wie een organisatie of zorgverlener is op de momenten dat het ertoe doet: bij de registratie en bij het beheer van de directory. Voor het dagelijks inloggen zijn ze niet nodig.

```
Organisatie registreren              Zorgverlener logt in
(eenmalig)                           (dagelijks)
         │                                    │
         ▼                                    ▼
  SMC-B (organisatie)                Inlogmethode van de
         │                           organisatie (bijv.
         ▼                           Active Directory, SSO)
  Centrale IDP-Dienst                         │
         │                                    ▼
         ▼                           Homeserver van de
  Registrierungs-Dienst              organisatie
  van de aanbieder                            │
         │                                    ▼
         ▼                           Matrix Account (MXID)
  Messenger-Service met
  eigen Matrix-domein

Zelf vindbaar worden (optioneel):
  eHBA (persoon) → Centrale IDP-Dienst → eigen vermelding
  in de VZD-FHIR-Directory, met MXID
```

**Mechanismen:**
- **SMC-B**: Institutional Security Module Card (organisatie smartcard). Hiermee stelt de aanbieder bij de registratie de identiteit van de organisatie vast
- **eHBA**: Elektronischer Heilberufsausweis (persoonlijke smartcard). Alleen nodig om de eigen vermelding in de centrale directory te beheren
- **TelematikID**: Identifier van organisaties en zorgverleners in de directory en op de federatielijst. De ProfessionOID geeft daarnaast het soort instelling of beroep aan
- **IDP-Dienst**: Centrale identificatie voor de registratie en voor toegang tot de directory
- **Inloggen**: Met een methode die de organisatie en haar aanbieder samen afspreken, bijvoorbeeld Active Directory of single sign-on. TI-M Pro staat alleen de OAuth 2.0-API van Matrix toe; de oudere login-API is verboden
- **Account per organisatie**: Het account en de MXID worden aangemaakt op de homeserver van de organisatie. Een persoonsgebonden MXID over organisaties heen bestaat niet

**Verificatie:**
- De Messenger-Proxy controleert bij al het verkeer of het andere domein op de federatielijst staat
- De dienst van de ontvanger toetst een uitnodiging aan de instellingen van die ontvanger (zie sectie 4)
- Wie achter een MXID zit, is na te gaan in de centrale directory

### Vergelijking

| Aspect                  | NL                                     | DE                                                           |
|-------------------------|----------------------------------------|--------------------------------------------------------------|
| Hardware vereist        | Nee                                    | Smartcards voor de registratie (SMC-B) en de eigen directory-vermelding (eHBA), niet voor het inloggen |
| Inloggen                | IdP van de zorgaanbieder               | Methode van de organisatie                                   |
| Centrale identificatie  | Nee                                    | Ja, voor registratie en directory (IDP-Dienst)               |
| Runtime verificatie     | Gedistribueerd (adresboek)             | Federatielijst via de proxy, instellingen van de ontvanger   |
| Centrale afhankelijkheid | LRZa, opgevangen door lokale replica's | Directory, federatielijst en IDP-Dienst                      |
| Matrix-ID               | Eén per zorgverlener per zorgaanbieder | Account bij de Messenger-Service van de organisatie          |

---

## 4. Netwerk Opbouw & Federatie

### Nederlandse Aanpak

**Open Federatie Model**

- **Geen expliciete toestemming nodig**: Als je iemands Matrix ID kent, kun je communiceren
- **Discovery in twee stappen**: De organisatie via het LRZa, de zorgverlener via het adresboek (mCSD) van die organisatie
- **Registratie in het LRZa**: De zorgaanbieder, of een leverancier met een machtiging van de zorgaanbieder, publiceert de organisatie en haar endpoints in het LRZa. Tot het LRZa hiervoor bruikbaar is, vindt NUTS Discovery het adresboek bij een URA-nummer
- **Organische groei**: Netwerk breidt uit naarmate meer organisaties een adresboek publiceren
- **Toelating is nog open**: De specificatie regelt vindbaarheid, maar niet wie tot de federatie wordt toegelaten en onder welke afspraken ([issue 1](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/1))

**Netwerk toetreding:**
1. Zorgaanbieder kiest een leverancier voor de homeserver
2. Zorgaanbieder of gemachtigde leverancier registreert de organisatie en haar endpoints (nu: NUTS Discovery, straks: LRZa)
3. De zorgverleners komen met hun Matrix-ID in het adresboek (mCSD) van de organisatie
4. Andere organisaties kunnen nu de organisatie en haar zorgverleners vinden
5. Directe federatie met alle andere Matrix homeservers

In de pilot 2026/27 staan alle deelnemers in één gedeelde mCSD-directory, omdat de pilot de adressering niet test. Zodra de Generieke Functie Adressering publiek beschikbaar is, geldt de route hierboven.

**Voordelen:**
- Lage toetredingsdrempel
- Geen centrale goedkeuring nodig
- Snelle uitrol mogelijk
- Geen vendor lock-in

**Nadelen:**
- Geen centrale controle over wie mag meedoen
- Vertrouwen volledig afhankelijk van 3PID verificatie

### Duitse TI-Messenger

**Gesloten Federatie Model**

- **Expliciete federatielijst**: Alleen Matrix-domeinen op de federatielijst kunnen met elkaar communiceren. De lijst komt van de centrale VZD-FHIR-Directory; de proxy controleert in- en uitgaand verkeer ertegen
- **Registratie via de aanbieder**: De aanbieder meldt het domein van een organisatie aan via zijn Registrierungs-Dienst
- **Instellingen per gebruiker**: Elke gebruiker bepaalt zelf wie hem mag uitnodigen: iedereen toelaten met een blokkeerlijst, of iedereen blokkeren met uitzonderingen. De client legt die keuze vast in de accountgegevens op de homeserver, en de dienst van de ontvanger wijst een niet toegestane uitnodiging af. Het oudere model met een vrijgavelijst bij de proxy en een controle in de directory (TI-Messenger 1.1) is vervallen
- **Gecontroleerde groei**: Alleen door gematik toegelaten producten en aanbieders

**Netwerk toetreding:**
1. Fabrikant test zijn dienst tegen de referentie-implementatie van gematik en vraagt een toelating (Zulassung) aan bij gematik
2. Aanbieder krijgt een toelating als TI-Messenger-aanbieder
3. Organisatie bestelt een Messenger-Service bij een aanbieder en identificeert zich met haar SMC-B
4. Aanbieder zet het Matrix-domein van de organisatie op de federatielijst
5. Gebruikers van de organisatie kunnen nu communiceren met alle andere domeinen op de lijst, binnen de instellingen van de ontvanger

**Voordelen:**
- Sterke controle over netwerkdeelnemers
- Compliance met strenge Duitse regelgeving
- Duidelijke verantwoordelijkheid

**Nadelen:**
- Hoge toetredingsdrempel
- Langzame uitrol
- Centrale afhankelijkheid

### Vergelijking

```
Nederlandse Aanpak               Duitse Aanpak
─────────────────               ─────────────

  ┌───┐ ┌───┐ ┌───┐               ┌───────────┐
  │ A │─│ B │─│ C │               │Federatie- │
  └─┬─┘ └─┬─┘ └─┬─┘               │   lijst   │
    │     │     │                 └─────┬─────┘
    └──┬──┴──┬──┘                       │
       │     │                    ┌─────┼─────┐
     ┌─┴─┐ ┌─┴─┐                  │     │     │
     │ D │─│ E │                ┌─┴─┐ ┌─┴─┐ ┌─┴─┐
     └───┘ └───┘                │ A │─│ B │─│ C │
                                └───┘ └───┘ └───┘
  Mesh netwerk                  Mesh binnen de lijst
  (iedereen met iedereen)       (centrale toelating)
```

Ook in Duitsland federeren de homeservers rechtstreeks met elkaar, elk via de eigen proxy. Het verschil zit in de toelating: in Nederland bepaalt vindbaarheid wie bereikbaar is, in Duitsland de federatielijst.

---

## 5. Adressering & Discovery

### Nederlandse Aanpak

**Discovery in twee stappen: LRZa en adresboek**

De Generieke Functie Adressering is in 2026 herzien. Het LRZa is een centraal register van zorgaanbieders geworden, waarin geen zorgverleners staan. De zorgverleners staan met hun Matrix-ID in een los adresboek (mCSD) van de organisatie.

```
┌─────────────────────────────────────────────────────────────┐
│                    Discovery Flow                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Ken URA-nummer van doelorganisatie                      │
│                      │                                      │
│                      ▼                                      │
│  2. Zoek de organisatie op in de lokale replica van het     │
│     LRZa (nu: NUTS Discovery, pilot: gedeelde directory)    │
│                      │                                      │
│                      ▼                                      │
│  3. Ontvang het Endpoint van het adresboek (mCSD) van de    │
│     organisatie                                             │
│                      │                                      │
│                      ▼                                      │
│  4. Query mCSD:                                             │
│     GET /PractitionerRole?practitioner.identifier=uzi|123   │
│                      │                                      │
│                      ▼                                      │
│  5. Ontvang FHIR PractitionerRole resource met Matrix ID    │
│     {                                                       │
│       "telecom": [{                                         │
│         "system": "other",                                  │
│         "value": "@dr.jansen:hospital-a.nl"                 │
│       }]                                                    │
│     }                                                       │
│                      │                                      │
│                      ▼                                      │
│  6. Start Matrix conversatie met @dr.jansen:hospital-a.nl   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**FHIR Resources voor adressering:**
- `Organization.telecom` → Homeserver adres
- `PractitionerRole` → Koppeling persoon-organisatie-rol
- `PractitionerRole.telecom` → Matrix user ID (één per zorgverlener per zorgaanbieder)

**Wat staat waar:**
- **LRZa (centraal, met lokale replica's)**: organisaties, locaties, diensten en endpoints. Geen zorgverleners, en dus ook geen Matrix-ID's van personen
- **Adresboek van de organisatie (mCSD)**: de zorgverleners (`Practitioner`, `PractitionerRole`) met hun Matrix-ID

**Voordelen:**
- Rijk datamodel (FHIR)
- Gegevens over zorgverleners blijven bij de organisatie zelf
- Flexibele queries (naam, specialisme, locatie, etc.)
- Organisaties opzoeken werkt op een lokale replica, dus zonder centrale bottleneck

**Nadelen:**
- Een zorgverlener vinden vraagt twee stappen en twee bronnen
- Hoe een adresboek in het LRZa wordt aangemeld, ligt landelijk nog niet vast

### Duitse TI-Messenger

**Centrale Discovery via VZD-FHIR-Directory**

```
┌─────────────────────────────────────────────────────────────┐
│                    Discovery Flow                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Ingelogd bij de Messenger-Service van de eigen          │
│     organisatie                                             │
│                      │                                      │
│                      ▼                                      │
│  2. Query VZD: FHIRDirectorySearchAPI                       │
│     (zoek een organisatie of zorgverlener)                  │
│                      │                                      │
│                      ▼                                      │
│  3. Ontvang zoekresultaten met TI-Messenger adressen        │
│                      │                                      │
│                      ▼                                      │
│  4. Proxy valideert: Is doelserver op federatielijst?       │
│                      │                                      │
│                      ▼                                      │
│  5. Dienst van de ontvanger toetst de uitnodiging aan       │
│     de instellingen van die ontvanger                       │
│                      │                                      │
│                      ▼                                      │
│  6. Communicatie toegestaan → start Matrix conversatie      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**VZD APIs:**
- `FHIRDirectorySearchAPI` → Zoeken naar organisaties/personen
- `FHIRDirectoryTIMProviderAPI` → Federatielijst beheer
- `FHIRDirectoryOwnerAPI` → Eigen gegevens beheren
- `FHIRDirectoryFdvSearchAPI` → Zoeken door verzekerden (patiënten)

**Zorgverleners in de centrale directory:**
- De directory bevat naast organisaties ook een persoonsdirectory met zorgverleners. Hier ligt het grootste verschil met Nederland, waar zorgverleners juist buiten het centrale register blijven
- Het Matrix-adres komt er niet vanzelf in. De zorgverlener maakt zich zelf vindbaar: met de eHBA aanmelden en de eigen MXID bij de eigen vermelding zetten
- Een organisatie kan daarnaast adressen onder haar eigen vermelding publiceren, ook voor functie-accounts die door meerdere personen worden bediend
- Verzekerden kunnen ook zoeken. Een vermelding kan voor hen worden verborgen

**Voordelen:**
- Eén centrale plek voor alle zorgverleners
- Consistente data (centraal beheerd)
- Eenvoudiger zoeken (één API)

**Nadelen:**
- Single point of failure
- Centrale afhankelijkheid voor elke lookup
- Minder flexibiliteit in datamodel

### Vergelijking

| Aspect | NL (LRZa + adresboek) | DE (VZD) |
|--------|-----------------------|----------|
| Type | Centraal register voor organisaties, adresboek per organisatie voor zorgverleners | Centraal, voor organisaties en zorgverleners |
| Zorgverleners in het centrale register | Nee, daarvoor ontbreekt de wettelijke grondslag | Ja; het Matrix-adres voegt de zorgverlener zelf toe |
| Beheer | LRZa: zorgaanbieder of gemachtigde leverancier. Adresboek: de organisatie | Centraal + self-service |
| Queries | Organisaties in een lokale replica, zorgverleners bij het adresboek van de organisatie | Naar centrale directory |
| Consistentie | Variabel per adresboek | Hoog |
| Beschikbaarheid | Lokale replica's; adresboek per organisatie | Risico op SPOF |
| Schaalbaarheid | Lokale replica's en adresboeken per organisatie | Afhankelijk van centrale capaciteit |

---

## 6. Zorgnetwerk & Patiëntcontext

Dit is een van de meest fundamentele verschillen tussen de twee aanpakken.

### Nederlandse Aanpak

**Gestructureerd zorgnetwerk via Matrix Spaces**

```
┌─────────────────────────────────────────────────────────────┐
│              Matrix Space = Hulpvraag                       │
│              (cliënt en context)                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Space 1 (cliënt X, hulpvraag wondzorg)                    │
│   ├── Room: Huisarts <-> Specialist                         │
│   ├── Room: Wijkverpleging coördinatie                      │
│   └── Room: Mantelzorger communicatie                       │
│                                                             │
│   Space 2 (cliënt X, hulpvraag dementiezorg)                │
│   └── Room: Casemanager <-> Huisarts                        │
│                                                             │
│   Uitnodiging: zonder cliëntcontext                         │
│   Context (BSN, optioneel aandoening): apart, via Olm       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Kernprincipes:**
- **Space = Hulpvraag**: Een Matrix Space staat voor het zorgnetwerk rond een cliënt voor één hulpvraag: cliënt en context, bijvoorbeeld een casus of een zorgplan. Een Room is een gesprek binnen die Space
- **Meerdere Spaces per cliënt**: Voor dezelfde cliënt mogen meerdere Spaces bestaan. Elke leverancier houdt zelf bij welke Space bij welke cliënt en hulpvraag hoort. Netwerken rond dezelfde cliënt aan elkaar koppelen of vindbaar maken valt buiten de specificatie; dat is een vraagstuk voor de Generieke Functie Lokalisatie (NVI)
- **Cliëntcontext via Olm, niet in de uitnodiging**: De uitnodiging draagt geen cliëntgegevens. De context gaat apart naar de ontvanger in een Olm-versleuteld bericht en bindt de Space aan cliënt en hulpvraag: minimaal het BSN, optioneel een aandoening (zie sectie 7)
- **Geen cliëntgegevens in de Space zelf**: Naam, onderwerp en state van een Space of Room bevatten geen cliëntinformatie
- **Transparant netwerk**: Alle leden van een Space zien wie er betrokken is bij de zorg
- **Rooms binnen Space**: Individuele gesprekken (1:1, groep, met/zonder patiënt) leven binnen de Space context
- **Overleg zonder cliëntcontext**: Intercollegiaal overleg buiten de context van een cliënt is een wens uit de pilot en moet nog worden uitgewerkt

Deze afspraken komen uit het pilotoverleg van 26 november en 17 december 2026 ([issue 12](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/12) en [issue 15](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/15)). De specificatie 0.2.2 beschrijft nog één Space per cliënt met de cliëntidentificatie in de uitnodiging.

**Netwerk opbouw:**

| Actor         | Hoe uitgenodigd               | Account model                               |
|---------------|-------------------------------|---------------------------------------------|
| Professionals | Via het adresboek (mCSD)      | Eén Matrix-ID per zorgaanbieder (aanstelling) |
| Patiënten     | Direct door zorgverlener      | Meerdere accounts mogelijk (per platform)   |
| Mantelzorgers | Direct door zorgverlener      | Meerdere accounts mogelijk (per platform)   |

**Voordelen:**
- Volledig inzicht in wie betrokken is bij de zorg rond een hulpvraag
- Patiëntcontext beschikbaar bij elk gesprek in de Space
- Eenvoudige overdracht: nieuwe zorgverlener joint de Space
- Archivering: Space bevat de communicatiegeschiedenis van die hulpvraag

**Aandachtspunt:**
- Meerdere Spaces per cliënt betekent dat geen enkele Space het hele beeld van een cliënt geeft; dubbele netwerken voorkomen vraagt om lokalisatie buiten Matrix

### Duitse TI-Messenger

**Ad-hoc communicatie zonder structurele patiëntcontext**

```
┌─────────────────────────────────────────────────────────────┐
│              Ad-hoc Rooms (geen Space structuur)            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Room A: Dr. Müller <-> Dr. Schmidt                        │
│           (over patiënt X, context in berichten)            │
│                                                             │
│   Room B: Praxis ABC groepschat                             │
│           (interne communicatie)                            │
│                                                             │
│   Room C: Dr. Müller <-> Patiënt Y                          │
│           (via TI-M ePA van de zorgverzekeraar)             │
│                                                             │
│   Geen overkoepelende Space per patiënt                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Kenmerken:**
- **Ad-hoc communicatie**: TI-Messenger focust op "sichere Ad-hoc-Kommunikation": directe berichten tussen zorgverleners
- **Geen Space-hiërarchie**: Spaces zijn voor clients optioneel en worden niet gebruikt om zorgnetwerken te structureren
- **Casusverwijzing ingetrokken**: Tot en met TI-M Basis 1.1.1 (december 2024) bestond een kamertype voor casusgebonden communicatie, met gegevens over de casus in de state van de kamer. Fabrikanten hoefden dat niet volledig te bouwen, omdat state events in Matrix niet versleuteld kunnen worden. Sinds versie 1.1.2 (maart 2025) staat het niet meer in de specificatie
- **Patiëntcontext in AIS/KIS**: De koppeling met het patiëntdossier ligt in het bronsysteem (AIS/KIS), niet in Matrix zelf. De client moet gesprekken kunnen exporteren; hoe er wordt gearchiveerd, schrijft gematik niet voor
- **Groepschats voor coördinatie**: Behandelteams gebruiken groepschats, maar deze zijn niet structureel gekoppeld aan een patiënt op Matrix-niveau

**Patiënttoegang (TI-M ePA):**
- **TI-M ePA**: Verzekerden krijgen de messenger in de ePA-app (elektronisch patiëntendossier) van hun zorgverzekeraar. Beschikbaar sinds juli 2025
- **TI-M Connect**: Door gematik aangekondigd als derde variant, voor integratie in producten en platforms van derden. Volgens gematik is die nog in afstemming
- **Eén identiteit per zorgverzekeraar**: De MXID van een verzekerde bestaat uit het verzekerdennummer (KVNR) en het domein van de zorgverzekeraar. Verzekerden kunnen elkaar niet uitnodigen

### Vergelijking

| Aspect                    | Nederlandse Aanpak                                        | Duitse TI-Messenger                                   |
|---------------------------|-----------------------------------------------------------|-------------------------------------------------------|
| **Structuur**             | Spaces per hulpvraag, meerdere per cliënt mogelijk        | Ad-hoc rooms                                          |
| **Patiëntcontext**        | Buiten de Space: via Olm naar de ontvanger (BSN, optioneel aandoening) | In bronsysteem (AIS/KIS); casusverwijzing in de kamer ingetrokken |
| **Netwerk zichtbaarheid** | Alle Space-leden zien elkaar                              | Niet structureel beschikbaar                          |
| **Patiënt accounts**      | Meerdere (per platform)                                   | Eén per zorgverzekeraar (TI-M ePA)                    |
| **Focus**                 | Zorgnetwerk coördinatie rond een hulpvraag                | Ad-hoc berichten uitwisseling                         |

### Implicaties

**Nederlandse aanpak biedt:**
- Structurele transparantie over het zorgnetwerk rond een hulpvraag
- Context bij elk gesprek (via Space membership), zonder cliëntgegevens in de Space zelf
- Eenvoudige onboarding van nieuwe zorgverleners
- Audittrail per hulpvraag

**Duitse aanpak biedt:**
- Eenvoudiger model (alleen rooms, geen Spaces)
- Flexibiliteit in ad-hoc communicatie
- Integratie met bestaande patiëntdossier-systemen
- Eén patiëntidentiteit per zorgverzekeraar

---

## 7. Versleuteling & Olm

Matrix kent end-to-end-versleuteling met twee bouwstenen. **Megolm** versleutelt de berichten in een Room. **Olm** is een versleuteld kanaal tussen twee apparaten; Matrix gebruikt het om de Megolm-sleutels van een Room aan de apparaten van de deelnemers te geven. Uitnodigingen, namen en andere state events van een Room worden niet versleuteld.

### Nederlandse Aanpak

**Versleuteling van gesprekken: aan**

- **Uitgangspunt**: End-to-end-versleuteling staat aan, zoals standaard Matrix die kent: Megolm voor de berichten in een Room, met de sleutels per apparaat over Olm
- **Nog niet in de specificatie**: Versie 0.2.2 beschrijft de versleuteling nog niet
- **Bridges**: Een bridge leest en verstuurt berichten namens gebruikers en heeft daarvoor zelf sleutels nodig. Sinds Matrix 1.17 (december 2025) kan een application service apparaten beheren voor zijn gebruikers; zo kan ook een bridge aan de versleuteling meedoen
- **Een applicatie als client op een andere homeserver** (zie sectie 3) krijgt een eigen apparaat en ontsleutelt de berichten zelf. Sleutels voor oudere versleutelde berichten komen daarbij niet vanzelf mee

**Olm voor de cliëntcontext**

Een uitnodiging is in Matrix een state event. Zij blijft op elke deelnemende homeserver staan, is leesbaar voor de leden van de Space en kan niet worden versleuteld. Een BSN in de uitnodiging blijft dus in het zorgnetwerk staan. Daarom gaat de cliëntcontext buiten de uitnodiging om.

```
Uitnodiger (homeserver A)                 Ontvanger (homeserver B)
        │                                          │
        │  1. Uitnodiging voor de Space,           │
        │     zonder cliëntcontext                 │
        ├─────────────────────────────────────────►│
        │                                          │
        │  2. Olm-versleuteld bericht naar het     │
        │     apparaat van het systeemaccount      │
        │     van B: Space + BSN (+ aandoening)    │
        ├─────────────────────────────────────────►│
        │                                          │
        │        3. B koppelt de Space aan de      │
        │           juiste cliënt en hulpvraag     │
```

- **Kanaal**: Een Olm-versleuteld bericht van apparaat naar apparaat (to-device), hetzelfde kanaal waarmee Matrix sleutels uitwisselt. De homeservers zien alleen versleutelde inhoud en er komt niets in de Space te staan
- **Ontvanger**: Een apparaat van een systeemaccount dat de ontvangende homeserver publiceert
- **Inhoud**: De Space, het BSN als identifier van een FHIR Patient, en optioneel de aandoening waar de hulpvraag over gaat. De context bindt de Space aan cliënt en hulpvraag
- **Nog uit te werken**: het eventtype, hoe de uitnodiger het systeemaccount vindt en vaststelt dat het bij de juiste organisatie hoort, de regel om context en uitnodiging aan elkaar te koppelen, en hoe de ontvanger de context opnieuw kan opvragen
- **Status**: Vastgesteld in het pilotoverleg en beproefd in een prototype tussen twee Synapse-servers ([issue 12](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/12) en [issue 15](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/15)). De specificatie 0.2.2 is hier nog niet op aangepast
- **Wat het vervangt**: De specificatie 0.2.2 beschrijft nog een pseudoniem van het BSN in de uitnodiging, dat de ontvanger bij de landelijke pseudoniemendienst (PRS) omwisselt voor het BSN. Die omwisseling bestaat in het herontwerp van de PRS niet meer

### Duitse TI-Messenger

- **End-to-end-versleuteling verplicht ondersteund**: Elke client moet end-to-end-versleuteling op basis van Olm en Megolm ondersteunen
- **Standaard aan, niet uit te zetten**: Bij het aanmaken van een kamer staat de versleuteling standaard aan, en de dienst mag niet toestaan dat zij daarna wordt uitgezet
- **Uitzonderingen**: TI-M Pro staat een onversleutelde kamer alleen toe als die openbaar is. TI-M ePA sluit openbare en onversleutelde kamers uit
- **Apparaatverificatie**: Clients moeten cross-signing en veilige sleutelopslag (SSSS) ondersteunen
- **Geen patiëntcontext via Olm**: In de Duitse specificaties is geen tegenhanger van het Nederlandse Olm-bericht gevonden. De casusverwijzing in de state van een kamer is ingetrokken omdat state events niet te versleutelen zijn (zie sectie 6). Dat is hetzelfde probleem dat Nederland met het Olm-bericht oplost

### Vergelijking

| Aspect                          | NL                                                              | DE                                                  |
|---------------------------------|-----------------------------------------------------------------|-----------------------------------------------------|
| End-to-end-versleuteling        | Aan; nog niet beschreven in specificatie 0.2.2                  | Verplicht ondersteund, standaard aan, niet uit te zetten |
| Apparaatverificatie             | Nog niet beschreven                                             | Cross-signing en SSSS verplicht voor clients        |
| Cliënt- of patiëntcontext       | Olm-bericht naar het systeemaccount van de ontvanger            | Niet in Matrix                                      |
| Gegevens in uitnodiging of state | Geen cliëntgegevens                                             | Casusverwijzing in de state ingetrokken             |
| Bridges en bots                 | Een bridge doet mee via apparaten die de application service beheert (Matrix 1.17) | Chatbots zijn gewone deelnemers met een eigen apparaat en versleuteling |

---

## 8. Conclusie & Aanbevelingen

### Fundamentele Ontwerpfilosofie

| Nederlandse Aanpak                                                  | Duitse TI-Messenger                                          |
|---------------------------------------------------------------------|--------------------------------------------------------------|
| **Vertrouwen aan de rand**                                          | **Vertrouwen in het centrum**                                |
| Organisaties beheren eigen identiteiten en hun adresboek met zorgverleners; alleen het register van organisaties is centraal | Centrale directory met organisaties en zorgverleners, centrale federatielijst |
| Open federatie, verificatie via 3PIDs en adresboek                  | Gesloten federatie, handhaving via proxies                   |
| Bottom-up netwerk groei                                             | Top-down netwerk controle                                    |

### Wat de herziening van december 2026 laat zien

De twee aanpakken liggen dichter bij elkaar dan de eerste versie van dit document deed voorkomen. Nederland heeft met het LRZa een centraal register van organisaties gekregen. Duitsland blijkt, net als Nederland, de homeservers decentraal bij leveranciers te hebben, met accounts per organisatie en een inlogmethode die de organisatie zelf kiest. In beide landen hoort een Matrix-ID bij een organisatie en niet bij een persoon.

De verschillen die overblijven:

1. **Toelating**: Nederland kent geen lijst van wie mag federeren; Duitsland wel, met een toelating door gematik
2. **Zorgverleners vinden**: in Nederland in het adresboek van de organisatie, in Duitsland in de centrale directory
3. **Cliëntcontext**: Nederland bindt een Space aan cliënt en hulpvraag en stuurt de context via Olm; Duitsland houdt de context buiten Matrix
4. **Versleuteling**: in beide landen staat end-to-end-versleuteling aan; Duitsland heeft de eisen al uitgewerkt, in Nederland staan ze nog niet in de specificatie

### Sterke Punten

**Nederlandse Aanpak:**
- Hoge veerkracht (lokale replica's, geen centrale dienst nodig tijdens een gesprek)
- Snelle adoptie mogelijk
- Data-soevereiniteit voor organisaties
- Flexibel en uitbreidbaar

**Duitse TI-Messenger:**
- Sterke compliance-garanties
- Eenvoudiger beheer en monitoring
- Consistente gebruikerservaring
- Duidelijke verantwoordelijkheid
- End-to-end-versleuteling verplicht en uitgewerkt

### Overwegingen voor Harmonisatie

Beide systemen gebruiken Matrix en FHIR, wat interoperabiliteit in principe mogelijk maakt. Belangrijke aandachtspunten:

1. **Directory mapping**: NL LRZa en adresboek (mCSD) ↔ DE VZD-FHIR
2. **Identity bridging**: UZI/URA ↔ TelematikID/eHBA
3. **Federatie**: Open (NL) vs. gesloten (DE) model
4. **Proxy transparantie**: DE proxies laten alleen domeinen van de federatielijst toe
5. **Versleuteling**: beide gebruiken Olm en Megolm; de Duitse eisen (standaard aan, niet uit te zetten, cross-signing) zijn uitgewerkt, de Nederlandse nog niet
6. **Cliëntcontext**: het NL Olm-bericht en de Space per hulpvraag hebben geen Duitse tegenhanger

---

## Referenties

**Nederland**

- [Specificatie Toepassing instante communicatie](../specificatie.md) (versie 0.2.2)
- [Generieke Functie Adressering, implementatiegids Care Service Directory](https://minvws.github.io/generiekefuncties-docs/en/csd.html) (26.2.0, trial use)
- Issues bij de specificatie: [11](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/11) (adressering in de pilot), [12](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/12) (meerdere Spaces, context via Olm), [13](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/13) en [16](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/16) (één Matrix-ID per zorgverlener per zorgaanbieder), [14](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/14) (remote homeserver), [15](https://github.com/nuts-foundation/toepassing-instante-communicatie/issues/15) (cliëntcontext via Olm)

**Duitsland**

- [gemSpec_TI-M_Basis 1.3.0](https://gemspec.gematik.de/docs/gemSpec/gemSpec_TI-M_Basis/gemSpec_TI-M_Basis_V1.3.0/) (29 september 2026)
- [gemSpec_TI-M_Pro 1.2.0](https://gemspec.gematik.de/docs/gemSpec/gemSpec_TI-M_Pro/gemSpec_TI-M_Pro_V1.2.0/) (29 september 2026)
- [gemSpec_TI-M_ePA 1.3.1](https://gemspec.gematik.de/docs/gemSpec/gemSpec_TI-M_ePA/latest/) (29 september 2026)
- [gemSpec_VZD_FHIR_Directory 1.7.0](https://gemspec.gematik.de/docs/gemSpec/gemSpec_VZD_FHIR_Directory/gemSpec_VZD_FHIR_Directory_V1.7.0/) (17 februari 2026)
- [gemSpec_DS_Anbieter 2.2.0](https://gemspec.gematik.de/docs/gemSpec/gemSpec_DS_Anbieter/latest/) (eis aan de hostinglocatie)
- [gemSpec_TI-Messenger-Dienst 1.1.1](https://gemspec.gematik.de/docs/gemSpec/gemSpec_TI-Messenger-Dienst/gemSpec_TI-Messenger-Dienst_V1.1.1/) (TI-Messenger 1.1, het oudere model)
- [SGB V § 325](https://www.gesetze-im-internet.de/sgb_5/__325.html) (toelating door gematik)
- [gematik - TI-Messenger](https://www.gematik.de/anwendungen/ti-messenger) (varianten en planning)
- [TI-Messenger - fachportal.gematik.de](https://fachportal.gematik.de/anwendungen/ti-messenger)
- [GitHub - gematik/api-ti-messenger](https://github.com/gematik/api-ti-messenger)
- [Matrix.org - Germany's national healthcare system adopts Matrix!](https://matrix.org/blog/2021/07/21/germany-s-national-healthcare-system-adopts-matrix/)
- [Element - TI-Messenger](https://element.io/en/matrix-in-germany/projects/ti-messenger)
- [TI-Messenger Advancing Secure Healthcare Communication (Matrix Conference 2024)](https://cfp.matrix.org/matrixconf2024/talk/JZCAFV/)
- [Adesso - The Matrix Protocol: A look inside the TI-Messenger](https://www.adesso.de/en/news/blog/the-matrix-protocol-a-look-inside-the-ti-messenger.jsp)
- [Healthcare Digital - TI-Messenger: Kommunikation für alle](https://www.healthcare-digital.de/ti-messenger-kommunikation-fuer-alle-a-59d476a4b39ac79da8e3e1260148fd02/)
- [Famedly - Anwendungsfälle: TI-Messenger im Klinikalltag](https://www.famedly.com/blog/anwendungsfaelle-ti-messenger)

**Matrix**

- [Matrix-specificatie, end-to-end-versleuteling](https://spec.matrix.org/latest/client-server-api/#end-to-end-encryption) (Olm en Megolm)
- [Matrix 1.17, changelog](https://spec.matrix.org/v1.17/changelog/v1.17/) (application services beheren apparaten)
