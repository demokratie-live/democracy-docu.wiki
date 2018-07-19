Das zweite Entwicklerhangout hat am Mittwoch den 13.12.17 um 20-22:00 Uhr stattgefunden

## Server Technologie

Die Frage nach der Richtigen Servertechnologie. Alle haben übereingestimmt, das es maßgeblich von dem Entwickler, der mit dieser Aufgabe vertraut ist, abhängt.

- PHP
  - schnell
  - verbreitet
  - sehr basisch, eigenes Framework
- Ruby
  - stabiles integriertes Framework
  - Tests sind gängige Praxis
  - stabil
  - langsam
- Node.js
  - nicht sonderlich verbreitet, da sehr neu
  - schnell
  - gleiche Sprache wie Client

Es gab Gegenstimmen zu GraphQL - es ist zu neu und die Technologie nicht erprobt.

## Lizenz

Die Frage nach der Lizenz unter der der Source-Code veröffentlicht werden soll. Hier ist besonders das deutsche Copyright-Recht zu beachten.

- MIT
- CC
- Apache2 aufgrund des Deutschen Recht - Abgabe des Copyrights bei PR
- Contributer Licence Agreement
- Lizenzen von Libs gegenchecken

## UX Feedback

Anhand des [Prototpyen](https://www.democracy-deutschland.de/#!prototyp) wurde das UX von den Teilnehmern untersucht. Hier wurde im Besonderen nach Unklarheiten gefragt.

- Unklar: Liste: Uhrzeit - "wann hat jemand als letztes abgestimmt"
- Unklar: Liste: Hamburger = Menü - kein Filter
- Unklar: Liste: Was bedeuten die Zahlen? Ist die grüne Zeitanzeige ein Countdown?
- Unklar: Liste: Upvotes
- Unklar: Details: 467 Pinmarker
- Unklar: Details: 74 Kommentar - Zeilen
- Unklar: Details: 18/11277
- Unklar: Details: Blauer Knopf Enthaltung - Wage mit ? - anderes Symbol wählen
- Unklar: Desk: Kategorien Neu/Einsteiger/Relevant - Bedeutung?
- Unklar: Desk: Wer bestimmt was relevant ist
- Unklar: Mehr: Vokabel Fragen entspricht Vokabel Abstimmung?
- Unklar: Mehr: Nur dort kann man suchen - warum nicht auf Liste?
- Unklar: Einstellungen: Was bedeutet Kodex
- Unklar: Wo kann ich eigene Fragen hochladen?
- Unklar: "Einsteiger" => "Beliebt"

#

- Feature Request: Redaktionelle Titel nach oben - Offizieller Titel nach unten
- Feature Request: Client & Server entkoppeln - Beliebige Liste
- Feature Request: Blauer Knopf auf gleiche Größe

## Testing

- Robert's Cucumber Tests: [Definitionen](https://github.com/roschaefer/rundfunk-mitbestimmen/blob/master/features/step_definitions/steps.rb) & [Use Case/Feature](https://github.com/roschaefer/rundfunk-mitbestimmen/blob/master/features/landing_page/stats.feature)
- User Storys schreiben - Marius schreibt Cucumber User Storys
- Vorträge von Robert zu Testing: [Vortrag 1](https://www.youtube.com/watch?v=xSukVhdX0DI&list=PL1CiawkXA01N8PRcrZ4UlFJRT8Bx9gDOp) & [Vortrag 2](https://speakerdeck.com/roschaefer/ember-plus-rails-plus-capybara-equals-3)
- [Test Pyramide](https://cdn.discordapp.com/attachments/372403545086885891/390601627452702730/Ideal_testing_pyramid1.png)
- React Testframework: Enzym

## Next Hangout

- Alex: möchte über React vs Cordova berichten