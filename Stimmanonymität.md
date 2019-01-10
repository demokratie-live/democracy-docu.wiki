![](https://github.com/demokratie-live/democracy-assets/blob/master/images/forfb2.png) 

### Präambel

Der gemeinnützige Verein [DEMOCRACY Deutschland e.V.](https://www.democracy-deutschland.de/#!start) treibt mit seiner gleichnamigen App DEMOCRACY die Entwicklung einer öffentlichen Beteiligungsinfrastruktur voran, die das Funktionieren einer lebendigen Demokratie begünstigen soll. Als Nutzer informiert Sie die App DEMOCRACY dafür über die aktuellen Bundestagsabstimmungen und ermöglicht Ihnen eine eigene direkte Abstimmung. Aus Sicht des DEMOCRACY Deutschland e.V. sind die dabei entstehenden Nutzerdaten keine handelbaren Wirtschaftsgüter, sondern im Sinne des Grundgesetzes zu schützen. Weiterhin sind wir der Überzeugung, dass die größtmögliche Vermeidung (Konzept der Datenvermeidung) und der Schutz Ihrer Daten (Konzept des Datenschutzes) langfristig wichtig für Ihre informationelle Selbstbestimmung sind. Die Aufrechterhaltung des Abstimmungs- bzw. Wahlgeheimnis ist insofern zentraler Bestandteil der DNA der DEMOCRACY App.

Dieses Konzeptpapier erklärt Ihnen, welche Nutzerdaten („Profiling Daten“) die App DEMOCRACY über sie (nicht) sammelt und wie die Software das Wahlgeheimnis aufrechterhält.
Das Wahlgeheimnis ist eine der zentralen [[Anforderungen an ein Wahlverfahren|Anforderungen-Wahlverfahren]]. Das nachstehende Bild zeigt eine unvollständige Liste der Anforderungen.
 
![](https://github.com/demokratie-live/democracy-docu/blob/master/stimmanonymitaet/ZentraleAnforderungenanWF.png)

### Ein kurzer, aber notwendiger Exkurs

Bei der klassischen Papierwahl, wie sie in Deutschland für politische Wahlen verwendet wird, wird dem Wähler die Möglichkeit gegeben, durch ein Kreuz auf einem Stimmzettel, den er anschließend in eine Urne wirft, seine Stimme abzugeben. 

Gelöst werden bei einem solchen, sogenannten Wahlverfahren also mindestens 2 Probleme: <br>**(1) das Urnenbuchproblem** und **(2) das Auszählungsproblem**. 

Während sich das Urnenbuchproblem mit der Frage beschäftigt: „Wer darf an der Abstimmung teilnehmen?“ und die Berechtigten eben im sogenannten Urnenbuch führt, befasst sich zweiteres Problem damit, dass die von Berechtigten abgegebenen Stimmen unter der Wahrung des Wahlgeheimnis (Anonymität) korrekt und nachvollziehbar (Nachvollziehbarkeit) ausgezählt werden.

Bezogen auf das Beispiel der klassischen Papierwahl, bedeutet dies, dass der/die Abstimmungsberechtigte zunächst seine Berechtigung im Urnenbuch durch die Wahlkommission prüfen lassen muss (Lösung des Urnenbuchproblems auf Basis der Wählerkartei), bevor er auf einem vorher leeren Stimmzettel, den er in einer Wahlkabine ausfüllt und anschließend in die Urne wirft, durch ein Kreuz, seine Stimme anonym abgibt. Der Wähler kann sich dabei selbst davon überzeugen, dass sein Stimmzettel in der Urne gelandet ist - er hat ihn schließlich selbst hineingeworfen - und durch Wahlbeobachtung kann sichergestellt werden, dass das Wahlergebnis richtig ausgezählt wird. 

Wird nun diese Art der Stimmabgabe durch einen Wahlcomputer ersetzt oder verläuft sogar dezentral über das Internet, entstehen mehrere Probleme und Zielkonflikte, die es zu lösen gilt.

Zum einen ist diese oben beschriebene Nachvollziehbarkeit durch Wahlbeobachtung so nicht mehr gegeben, was bedeutet, dass neue Maßnahmen zum Erhalt der verifizierbaren Korrektheit der Wahl herangezogen werden müssen; zum anderen verschärft sich dabei das vom klassischen Papierwahlsystem durch (Medien-)Bruch gelöste Problem der Interdependenz des Urnenbuch- mit dem Auszählungsproblem.

Wenn wir uns zurückerinnern, bedeutet Wahlgeheimnis, _dass während und nach einer Wahl keine Information bekannt werden darf, die darauf schließen lässt, was ein Wähler gewählt hat_. Im Konkreten geht es dabei also genau um die Trennung von Person und Stimme in Urnenbuch und Auszählung. Erfolgt eine Stimmabgabe nun digital, ist diese Trennung konzeptuell nicht mehr sauber, denn ggfs. könnte Ihre Stimmabgabe per digitaler Spur zu Ihnen zurückverfolgt werden.

### Wie wird die Stimmanonymität gewährleistet?

Wie also hält die Software DEMOCRACY nun Ihr Wahlgeheimnis aufrecht, wenn in der digitalen Welt doch alles eine Spur hinterlässt? 

Unser Konzept sieht vor, jede Ihrer Abstimmungsentscheidungen (Ja, Enthaltung, Nein) zu einem Papier von Ihren personenbezogenen Identifikationsdaten zu trennen. Um für die dazugehörigen technischen Begrifflichkeiten ein besseres Verständnis zu erlangen, werfen wir gemeinsam einen Blick auf die Software-Architektur des DEMOCRACY-Dienst.

![](https://github.com/demokratie-live/democracy-assets/blob/master/docu/api_structure.png)

Weil [bundestag.de (1)](http://dipbt.bundestag.de/dip21.web/bt) keine maschinenlesbare API zum Auslesen aller parlamentarischen Informationen für die Zivilgesellschaft bereitstellt, haben wir mit [bundestag.io (2)](https://github.com/demokratie-live/bundestag.io) einen eigenen Open-Data-Service geschaffen, der durch ständiges Abgreifen der DIP-21-Parlamentsdatenbank diese Informationen sammelt und strukturiert aufbereitet anbietet.

Unser eigentliche Dienst, die DEMOCRACY App, splittet sich wiederum in 2 Teile, den [DEMOCRACY Application Server (3)](https://github.com/demokratie-live/democracy-server) und die eigentliche Applikation auf dem Handy, den [DEMOCRACY Application Client (4)](https://github.com/demokratie-live/democracy-client). Während der Application Server auf der einen Seite als Mittler für die Parlamentsdaten zwischen bundestag.io (Datenquelle) und dem Application Client (Datenanzeiger) dient ([Bundestag.io ⇆ Application-Server](https://github.com/demokratie-live/democracy-assets/blob/master/docu/Communication_bundestagio_democracyserver.png)), ist dieser auf der anderen Seite auch für die Dokumentierung der [Nutzeraktivitäten](https://github.com/demokratie-live/democracy-assets/blob/master/docu/vote.png) (Abstimmungsentscheidungen,...) sowie deren [Identifikation](https://github.com/demokratie-live/democracy-assets/blob/master/docu/auth.png) als Abstimmungsberechtigte zuständig. 

#### Identifikation

Eine zentrale Anforderung an ein Wahlverfahren ist neben der Aufrechterhaltung des Wahlgeheimnis die sogennante 'Integrität'. Integrität bedeutet, _dass bei einer Wahl/Abstimmung nur diejenigen Stimmen gezählt werden dürfen, die von Wahlberechtigten Wählern abgegeben wurden. Es dürfen keine Stimmen hinzugefügt, gelöscht oder verändert werden_. Daraus ergeben sich 2 Notwendigkeiten: a) die eindeutige Identifikation der Wahlberechtigten und b) die überprüfbare, unter Aufsicht mehrerer Parteien durchgeführte Auszählung der abgegebenen Stimmen. In diesem Abschnitt beschäftigen wir uns mit ersterer: der (eindeutigen) Identifikation.

Da uns von DEMOCRACY Deutschland e.V. keine Wählerkartei vorliegt, haben wir uns dafür entschieden, das sogenannte Urnenbuchproblem heuristisch zu lösen und eine deutsche Handynummer (in Kombination mit einer Device ID) als Schlüsselidentifikator zu verwenden. 

![](https://github.com/demokratie-live/democracy-docu/blob/master/stimmanonymitaet/Identification.png)

Beim ersten erfolgreichen Start des DEMOCRACY Application Client legt der DEMOCRACY Application Server, basierend auf der verschlüsselten Handy-Identifikationsnummer (Geräte-ID) eine Nutzeridentität an. Diese wird in einem Token (JWT) verschlüsselt zurück an das Mobiltelefon gegeben und auf diesem hinterlegt.

Danach kann jeder Nutzer im Application Client eine Anfrage auf Registrierung zum Abstimmen (Verifikation) stellen. Diese Registrierung erfordert die Angabe einer deutschen Handynummer. DEMOCRACY Deutschland e.V. übermittelt diese Handynummer zusammen mit einem generierten Verifikationsschlüssel daraufhin an den SMS-Service-Provider SMSFlatrate (smsflatrate.net, Kloppe Media, Ansbacher Str. 85, 91541 Rothenburg), der den Nutzer per SMS über seinen Verifikationsschlüssel unterrichtet. Die Handynummer und die Device ID werden verschlüsselt in einer Datenbank des Vereins abgelegt; eine weitere Verwendung der Handynummer und Device ID ist insofern ausgeschlossen.
Nach Eingabe des per SMS erhaltenen Verfikationscodes erneuert sich das JWT-Token und der Nutzer gilt als verifiziert. 

![](https://github.com/demokratie-live/democracy-docu/blob/master/stimmanonymitaet/IdentProcess.png)

Wir haben das [Authentifizierungs- und Verifikationssverfahren](
https://github.com/demokratie-live/democracy-docu/wiki/Authentication-and-Verification) für sie an anderer Stelle ausführlich dokumentiert.

Wenn wir nun davon sprechen, dass unser Konzept vorsieht, jede Ihrer Abstimmungsentscheidungen (im Application Client) von Ihren personenbezogenen Identifikationsdaten (im Application Server) zu trennen, sprechen wir technisch gesehen von einer sogenannten “serverseitigen Profiling-Daten-Vermeidung”. 

Praktisch bedeutet dies, dass eine Quittung ihrer Abstimmungsentscheidung lediglich lokal auf Ihrem Handy (im Application Client) verbleibt, während Ihre Stimme serverseitig nur akkumuliert gespeichert wird, indem in der procedurespezifischen Voting-Table (je nach Stimmverhalten) eine Stimme (in der Ja-Nein- bzw. Enthaltungsspalte) auf das vorherige Ergebnis addiert und in der procedurespezifischen Voted-Tabelle ihre User-ID hinterlegt wird (vgl. Abbildung). Das [schematische Datenbankmodell](https://github.com/demokratie-live/democracy-assets/blob/master/docu/ServerDatabase.png) können Sie sich im Detail hier ansehen. Aber der Reihe nach.

![](https://github.com/demokratie-live/democracy-assets/blob/master/docu/Abstimmung.png)

#### Abstimmen

Das Abstimmen und akkumulieren der Stimme funktioniert im Detail also wie folgt:


1. Der authentifizierte Nutzer sendet sein Authentifizierungstoken, den Vorgang zu der er abstimmen möchte und seine Stimme(Ja/Nein/Enthaltung) über eine SSL-verschlüsselte Verbindung an den Server.
2. Der Server prüft, ob der Nutzer, dessen Token er erhalten hat, bereits für die entsprechenden Vorgang abgestimmt hat.
    1. Hat der Nutzer noch nicht abgestimmt speichert der Server, dass der Nutzer abgestimmt hat
    2. und zählt das akkumulierte Ergebnis des Vorgangs im entsprechenden Bereich(Ja/Nein/Enthaltung) um eine Stimme nach oben.
    3. Danach prüft der Server, ob der Nutzer schon eine Aktivität auf dem Vorgang hatte.
    4. Hatte der Nutzer noch nicht mit dem Vorgang interagiert, speichert der Server eine Aktivität für den Nutzer zu dem Vorgang.
3. Die neuen Werte des Vorgangs werden nun zurück an das Endgerät des Nutzers gegeben und die Darstellung aktualisiert.
4. Das Endgerät speichert (sofern nicht quittungsfrei abgestimmt wurde) die Stimme des Nutzers, so dass die konkrete Stimme dem Nutzer auf seinem Gerät angezeigt werden kann.


![](https://github.com/demokratie-live/democracy-assets/blob/master/docu/vote.png)

#### Anmerkungen zu diesem Verfahren

- Die Anonymität der Stimme des Nutzers ist nur so sicher, wie das Handy, welches er benutzt (sofern quittiert abgestimmt wird).
- Notwendige Anonymitätsbedingunung für diese Vorgehensweise ist natürlich, dass der Zeitpunkt einer Stimmabgabe serverseitig nicht erfasst wird (kein Server-Traffic-Logging, keine DB-Time-Stamps), denn ansosten wäre eine Rückverfolgbarkeit über die Zeit prinzipiell möglich.
- Die konkrete Stimme wird (verschlüsselt) über das Netzwerk übertragen. Kann eine dritte Person den Netzwerkverkehr belauschen und entschlüsseln verliert die Stimme ihre Anonymität.
- Der Server kennt die Stimme des Nutzers für die Zeit des oben beschriebenen Prozesses. Danach ist die Stimme anonym, vorausgesetzt es sind genügend diverse Stimmen eingegangen.

Wie bereits erwähnt, ermöglichen wir Ihnen im MVP die Option, auch quittungsfrei abzustimmen, d.h. nicht mal in Ihrem Application Client ihr Stimmverhalten zu speichern. Sie können damit Ihre Sicherheitseinstellung zukünftig selbst wählen. 

#### Registieren

Überdies sorgt der Server, wie oben bereits angerissen, natürlich auch dafür, Sie als Abstimmungsberechtigte/n zu identifizieren. Dies erfolgt gemäß nachstehendem Schaubild wie folgt: 

![Client -> Server: Authentification](https://github.com/demokratie-live/democracy-assets/blob/master/docu/auth.png)

1. Das Gerät registriert sich automatisch mittels des Hashes der Device-ID am Server.
2. Der Server gibt dem Gerät ein Authentifizierungstoken zurück, welches allen folgenden Netzwerkverkehr absichert.
3. Um abzustimmen wird im [[MVP|todo]] von dem Nutzer verlangt seine Telefonnummer zu registrieren.
    1. Der Nutzer gibt seine Telefonnummer in der Client-Software an und sendet diese an den Server.
    2. Der Server generiert eine Zufallszahl und sendet diese, zusammen mit der Telefonnummer an einen SMS-Verifikations-Service.
    3. Dieser sendet der Telefonnummer eine SMS mit der Zufallszahl.
    4. Der Nutzer tippt die Zufallszahl im Client ein und sendet diese, zusammen mit dem Hash seiner Gerätekennung, an den Server.
    5. Der Server prüft die Gültigkeit der Zufallszahl und
4. Der Server markiert das Gerät (Hash der Device-ID) als verifiziert.
5. Das Clientgerät ist nun abstimmungsberechtigt.

#### Login
1. Das Gerät sendet den Hash seiner Device-ID an den Server.
2. Der Server prüft, ob das Gerät verifiziert ist.
3. Der Server sendet ein gültiges Authentifizierungstoken an den Client.

#### Anmerkungen zu diesem Verfahren
- Im Prototyp gibt es keine Verifikation der Identität des Gerätes/Nutzers
- Der Hash der Device-ID dient als primärer Identifikator des Gerätes/Nutzers
- Ab dem MVP dient die Telefonnummer der Verifikation der Identität des Gerätes/Nutzers
- (nicht abgebildet) Es ist geplant die Länderkennung der Telefonnummer als zusätzliche Metadaten zu der Device-ID zu speichern, um die Stimmberechtigung auf Länder zu begrenzen (Abstimmen zu Vorgängen des Bundestags nur mit einer deutschen Handynummer (Vorwahl: +49))


### Zusammenfassung

Ihre Stimmnonymität stellen wir also sicher, indem
- wir Ihre Stimme serverseitig nur akkumuliert speichern (für Sie besteht wie erwähnt die Möglichkeit, eine Quittung über Ihre Stimme auf Ihrem Handy unakkumuliert zu speichern)
- wir keinen Servertraffic loggen 
- und wir kein Datum (Time-Stamps in der Datenbank) zu Ihrer Stimmabgabe speichern (notwendige Bedingung für diese Anonymisierungsstrategie). 


### Kritische Würdigung

Der Vollständigkeit halber sei gesagt, dass dieses Verfahren in Grenzfällen zur Deanonymisierung führt, nämlich wenn
- nur Sie abgestimmt haben
- wenige Nutzer inklusive Ihnen abgestimmt haben und die Stimme der anderen bekannt ist, so dass Ihre Stimme ermittelt werden kann
- Der Netzwerkverkehr überwacht wird und das SSL Zertifikat gebrochen wird.

Der Vollständigkeit halber sei überdies gesagt, dass dieses Verfahren für die Ergebnissicherheit, bzw. die (individuelle wie globale) Verifizierbarkeit des korrekten Auszählungsergebnis (eine weitere [[Anforderung an ein Wahlverfahren|Anforderungen-Wahlverfahren]]) noch keine adäquate Lösung bietet.