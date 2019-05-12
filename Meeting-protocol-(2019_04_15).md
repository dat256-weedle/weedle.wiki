---
Meeting moderator: Pontus Lindblom

Secretary: Oscar Östberg

Attendants: Adam Haux, Eric Carlsson, Erik Johnsson, Oscar Östberg, Pontus Lindblom, Teif Alsaid, Vidar Magnusson

Date: 2019-04-15

---

# Meeting protocol for Team Weedle
## §1 Decide on agenda

- §2 How is the project proceeding?
- §3 How are the members of the group feeling?
- §4 Group reflection
- §5 Discuss and define a design document
- §6 Decide on responsibilities for Product- and Vice Product Owner
- §7 Set Definition of Done
- §8 Modify the social contract when we plan the week?
- §9 Code conventions
- - §9.1 Documentation
- - §9.2 Linting
- - §9.3 How to name branches
- - §9.4 Other code conventions
- §10 Shall we have an adjuster?
- §11 Writing relevant daily scrums
- §12 How can we work on the Easter holiday?
- §13 Other questions
- §14 Decide on a time schedule for the week
- §15 Discuss agenda for the next meeting

## §2 How is the project proceeding?
Det går framåt och känns bra.

## §3 How are the members of the group feeling?
LP, Pontus: Svårt att hitta tid till projektet pga. mycket annat.
Övriga bra.

## §4 Group reflection
Kolla med Håkan/Jan om ok att lämna in gruppreflektion varje måndag.

## §5 Discuss and define a design document
Component-diagram: Mer generiskt än UML
Uppdatera i samband med gruppreflektion men Adam ska till nästa arbetsvecka kolla upp om det går att auto-generera.
LP: Skapa ett dokument som specificerar en enhetlig mapp-struktur, köra package-by-feature. Definiera i design-dokumentet.

## §6 Decide on responsibilities for Product- and Vice Product Owner
Prioritera och välja ut user stories till varje sprint
Godkänna på sprint-demo att uppfyller acceptans-kriterier

Vice tar över då produktägare är jävig pga eget skapade stories. 
Huvud- och vice PO kan hålla diskussion om product backlog men huvud- PO har slutord. 

## §7 Set Definition of Done
Vidde: Koden ska fungera, vara testad, göra PO nöjd (uppfylla acceptans-kriterier), och godkännas av övriga i gruppen.
Pontus: comments and clean code

Mötet beslutar att DoD innefattar. 

#### DoD:
Uppfylla acceptans-kriterier
Godkänd av PO
Test-coverage
Möta styleguides (clean code och dokumentation)


## §8 Modify the social contract when we plan the week?
Adam, Teif, Oscar: Reviewas individuellt. 
Mötespunkt varannan vecka.
LP uppdaterar sociala kontraktet och ser till att det följer till idag beslutade punkter.

## §9 Code conventions

### §9.1 Documentation
Adam: Dokumentera kod, t ex props etc för skapade komponenter

Lathund: /**
Ska upp i sociala kontraktet @LP

### §9.2 Linting
LP: TSLint i nuläget, just nu ingen konsekvent kodstruktur. Extension Prettier för att auto-formatera för gemensamt definierad struktur. 

LP och Vidde kollar upp och fixar

### §9.3 How to name branches
Vidde: standardformat 
- feature/(user_story_title) 
- fix/(bug_fix_title)
- test/(test_title)
- docs/(document_title)

Nya ord har bindestreck, inga stora bokstäver.

GitFlow-format

### §9.4 Other code conventions
Inga i nuläget

## §10 Shall we have an adjuster?
An adjuster is a person that proof-reads the documents the secretary writes.

Mötet beslutar att inte tillsätta en formell roll som adjuster

## §11 Writing relevant daily scrums
Endast skriva saker som explicit relaterar till kursen

## §12 How can we work on the Easter holiday?
Ledigt från 18/4-2/5.

## §13 Other questions

### Ansvar för Scrum master 
Ta fram mötesagenda
Hålla i möten
Se till att alla deadlines efterlevs

-- Uppdatera sociala kontraktet

### Ansvar för Team 

## §14 Decide on a time schedule for the week
No meeting this Thursday

## §15 Discuss agenda for the next meeting
Vad har folk gjort under ledigheten
