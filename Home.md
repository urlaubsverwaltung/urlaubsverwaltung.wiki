Hier soll es Raum geben für Fragen, die bei der Benutzung der Urlaubsverwaltung aufkommen können.
Der Fragenkatalog erhebt keinen Anspruch auf Vollständigkeit und befindet sich im ständigen Wachstum und in Veränderung.

## Fragen zu Benutzern

### Wo kann ich neue Benutzer anlegen?

In der Menüleiste gibt es einen Punkt "Benutzer". Hier können neue Benutzer erstellt werden.
Hier werden sowohl die Stammdaten (Name etc.) des Benutzers gepflegt, als auch sein Urlaubsanspruch und seine
Arbeitszeit.

### Was bedeutet die Berechtigung "Benutzer"?

Ein Benutzer, der nur die Berechtigung "Benutzer" hat, darf Urlaub für sich selbst beantragen und sieht seinen
bisherigen Urlaub und seine eingetragenen Krankmeldungen.

### Was bedeutet die Berechtigung "Abteilungsleiter"?

Ein Benutzer mit der Berechtigung "Abteilungsleiter" darf die Urlaubsanträge der Benutzer seiner Abteilung(en) einsehen,
genehmigen und ablehnen. Er darf allerdings nur seine eigenen Krankmeldungen einsehen, nicht die der Benutzer seiner
Abteilung(en).

### Was bedeutet die Berechtigung "Chef"?

Ein Benutzer mit der Berechtigung "Chef" darf die Urlaubsanträge aller Benutzer einsehen, genehmigen und ablehnen.
Er darf allerdings nur seine eigenen Krankmeldungen einsehen, nicht die der anderen Benutzer.

### Was bedeutet die Berechtigung "Freigabe Verantwortlicher"?

Beim zweistufigen Genehmigungsprozess erfolgt die endgültige Freigabe von Urlaubsanträgen erfolgt durch einen Benutzer mit der Rolle "Freigabe Verantwortlicher".

### Was bedeutet die Berechtigung "Office"?

Ein Benutzer mit der Berechtigung "Office" darf Einstellungen zur Anwendung vornehmen, Benutzer verwalten, Urlaub für
alle Benutzer einsehen/beantragen/stornieren und außerdem die Krankmeldungen aller Benutzer einsehen und pflegen.

### Was bedeutet die Berechtigung "inaktiv"?

Ein Benutzer mit der Berechtigung "inaktiv" hat keinen Zugang mehr zur Urlaubsverwaltung, d.h. er kann sich nicht mehr
einloggen. Die Daten des Benutzers bleiben allerdings aus Archivierungszwecken bestehen.

### Wieso kann ein Benutzer keinen Urlaub beantragen?

Damit ein Benutzer Urlaub beantragen kann, müssen seine Daten vollständig sein. Unter dem Menüpunkt "Benutzer" sieht man
eine Liste der Benutzer. Klickt man auf einen Benutzer (Klick auf ganze Zeile) gelangt man auf die Übersichtsseite des
Benutzers. Klickt man auf die Editieren-Aktion (Stift-Icon) gelangt man auf das Formular zum Editieren des Benutzers.
Hier können neben den Stammdaten auch Arbeitszeiten und Urlaubsanspruch für den Benutzer eingepflegt werden.
Anschließend sollte der Benutzer in der Lage sein, Urlaub zu beantragen.

### Wie kann ich den Urlaubsanspruch eines Benutzers für das nächste Jahr pflegen?

Im Formular zum Editieren von Benutzern gibt es einen Unterpunkt "Urlaubsanspruch". Die angezeigte Jahreszahl stellt
standardmäßig das aktuelle Jahr dar. Man kann aber auf die Jahreszahl klicken, um ein anderes Jahr auszuwählen.
So kann man bspw. das nächste Jahr auswählen, um den Urlaubsanspruch für das nächste Jahr einzutragen.
("Speichern" drücken nicht vergessen)

Das manuelle Eintragen des Urlaubsanspruchs für das nächste Jahr ist aber nur
dann notwendig, wenn der Urlaubsanspruch für das nächste Jahr sich vom diesjährigen unterscheidet. Ansonsten hat der
Benutzer im nächsten Jahr einfach den gleichen Urlaubsanspruch, den er im aktuellen Jahr hat.

![Urlaubsanspruch bearbeiten](https://raw.githubusercontent.com/wiki/synyx/urlaubsverwaltung/img/Holiday_next_year.png)

### Muss ich den Resturlaub der Benutzer manuell eintragen.

Nein. Zum Anfang eines neuen Jahres (nachts am 1. Januar) läuft automatisch ein Prozess, der den Resturlaub für das
neue Jahr anhand des bis dato genommenen Urlaubs im alten Jahr berechnet.


## Fragen zu Urlaub

### Wer genehmigt Urlaub?

Der Urlaub kann entweder vom Abteilungsleiter des Mitarbeiters oder von globalen Chefs genehmigt werden.

### Wird der im Urlaubsantrag ausgewählte Vertreter informiert?

Der Vertreter erhält eine Mitteilung per E-Mail, vorausgesetzt der E-Mail-Versand ist unter dem Menüpunkt
"Einstellungen" aktiviert und korrekt konfiguriert.

### Wer wird informiert, wenn ein Urlaubsantrag gestellt wurde?

Wenn ein Urlaubsantrag gestellt wurde, erhalten sowohl Abteilungsleiter des Mitarbeiters als auch globale Chefs eine E-Mail-Benachrichtigung. (vorausgesetzt bei diesen Personen ist die entsprechende E-Mail-Benachrichtigung aktiviert)

Voraussetzung: Der E-Mail-Versand ist unter dem Menüpunkt "Einstellungen" aktiviert und korrekt konfiguriert.

### Wer wird informiert, wenn ein Urlaubsantrag genehmigt wurde?

Wenn ein Urlaubsantrag genehmigt wurde, erhalten sowohl der betroffene Mitarbeiter als auch die Office Nutzer eine E-Mail-Benachrichtigung. (vorausgesetzt beim Office ist entsprechende E-Mail-Benachrichtigung aktiviert)

Voraussetzung: Der E-Mail-Versand ist unter dem Menüpunkt "Einstellungen" aktiviert und korrekt konfiguriert.

### Wer wird informiert, wenn ein Urlaubsantrag abgelehnt wurde?

Wenn ein Urlaubsantrag abgelehnt wurde, erhält nur der betroffene Mitarbeiter eine E-Mail.

### Wie funktioniert der zweistufige Genehmigungsprozess von Urlaubsabträgen?

Der einfache Genehmigungsprozess für Urlaubsanträge sieht vor, dass Urlaubsanträge von einem Abteilungsleiter oder Chef genehmigt werden.

Beim zweistufigen Genehmigungsprozess wäre der Urlaubsantrag nach der Genehmigung durch den zuständigen Abteilungsleiter nur vorläufig genehmigt. Die endgültige Freigabe erfolgt durch einen Benutzer mit der Rolle 'Freigabe Verantwortlicher'.

Voraussetzungen: Wie beim Abteilungsleiter muss der Freigabe Verantwortliche der Abteilung zugeordnet sein, für deren Mitarbeiter er zuständig ist. Des Weiteren muss der zweistufige Genehmigungsprozess für die einzelnen Abteilungen aktiviert werden. So lassen sich beide Workflows für jeweils verschiedene Abteilungen nutzen.

## Fragen zu Feiertagen

### Wie kann ich die geltenden Feiertage für die Urlaubsverwaltung konfigurieren?

In der Menüleiste gibt es einen Punkt "Einstellungen". Hier kann das Bundesland ausgewählt werden, dessen geltende
Feiertage beim Beantragen von Urlaub als 0 Arbeitstage gezählt werden. Außerdem kann konfiguriert werden, wie
Heiligabend und Silvester behandelt werden: gelten diese als gar kein Arbeitstag, als halber Arbeitstag oder als voller
Arbeitstag?

## Fragen zu Krankmeldungen

### Was passiert, wenn eine Krankmeldung in einem Urlaubszeitraum angelegt wird?

Wenn eine Krankmeldung innerhalb eines gebuchten Urlaubs angelegt wird, wird momentan der Urlaub für die Krankheitstage
nicht automatisch storniert. Man muss den Urlaub händisch stornieren und anschließend die Krankmeldung anlegen.

Beispiel: Max Mustermann hat Urlaub vom 23.11. - 27.11. und war nun am 25.11. krank

Vorgehen:
* Man storniert den kompletten Urlaubsantrag (23.11. - 27.11.)
* Man legt eine Krankmeldung für den 25.11. an
* Man legt Urlaub für 23.11. - 24.11. plus für den 26.11. - 27.11. an

## Fragen zu Überstunden

### Kann ich die Überstundenfunktion deaktivieren?

Jein. Unter dem Menüpunkt "Einstellungen" beim Tab "Arbeitszeiten" kann die Überstundenfunktion deaktiviert werden.
Dies hat zur Folge, dass keine Überstundeneinträge angelegt werden können. Außerdem wird die Überstundenübersicht auf der persönlichen Übersichtsseite ausgeblendet.

Sollte die Überstundenfunktion in der Vergangenheit genutzt worden sein und wird nachträglich deaktiviert, so hat dies keine Auswirkung auf die bestehenden Überstundeneinträge; diese bleiben erhalten. Es können allerdings keine neuen Überstundeneinträge angelegt werden.

### Wer wird informiert, wenn ein Überstundeneintrag angelegt wurde?

Wenn ein Überstundeneintrag erstellt wurde oder ein bereits bestehender editiert wurde, erhalten die Benutzer, die die Rolle "Office" haben und bei denen die entsprechende E-Mail-Benachrichtigung aktiv ist, eine E-Mail.

Voraussetzung: Der E-Mail-Versand ist unter dem Menüpunkt "Einstellungen" aktiviert und korrekt konfiguriert.

## Fragen zu Abteilungen

### Wie werden Abteilungen Mitarbeiter zugeordnet?

In der Menüleiste gibt es einen Punkt "Abteilungen". Hier kann man die bestehenden Abteilungen sehen und über das
"+"-Symbol neue Abteilungen anlegen. Sowohl beim Anlegen als auch beim Bearbeiten einer Abteilung können die
Mitarbeiter zu der Abteilung zugeordnet werden.

### Wie werden den Abteilungen Abteilungsleiter zugeordnet?

Damit ein Mitarbeiter überhaupt Abteilungsleiter werden kann, muss er die entsprechende Rolle erhalten. In der
Menüleiste gibt es einen Punkt "Benutzer". Hier können die Benutzer bearbeitet werden und neue Benutzer angelegt
werden. Beim Anlegen/Bearbeiten eines Benutzers müssen auch die Rollen/Berechtigungen des Benutzers vergeben werden.
Hier hat man auch die Auswahl "Abteilungsleiter". Hat ein Benutzer diese Rolle erhalten, ist er nun theoretisch in der
Lage tatsächlich Abteilungsleiter zu werden. Nun geht man über die Menüleiste zu den "Abteilungen". Hier bearbeitet man
eine bestehende Abteilung oder legt eine neue an. Beim Zuordnen der Mitarbeiter zu einer Abteilung hat man nun bei den
Benutzern, die die Rolle "Abteilungsleiter" haben, die zusätzliche Auswahlmöglichkeit "ist Abteilungsleiter". Wählt man
diese aus und speichert die Zuordnung ist der entsprechende Benutzer nun Abteilungsleiter der bearbeiteten Abteilung.

## Fragen zur Exchange Anbindung

### Welche Bedingungen muss der Exchange Benutzer erfüllen?

Es wird die E-Mail-Adresse und das Passwort des Exchange Benutzers angegeben, der automatisch Termine anlegen soll.
Für diese Zugangsdaten muss der Autodiscoverdienst funktionieren - am Besten dies vorher separat testen.

Außerdem muss der Benutzer über folgende Berechtigungen verfügen:
* Kalender anlegen können
* Termine im angegebenen Kalender anlegen können
* beim Anlegen von Terminen die entsprechenden Benutzer einladen können (E-Mail-Adresse der Benutzer wird hierzu verwendet)


### Muss der konfigurierte Kalender existieren?

Bei der Synchronisierung wird überprüft, ob es bereits einen Kalender mit dem angegebenen Namen gibt. Wenn kein
Kalender mit diesem Namen existiert, wird automatisch ein neuer angelegt.

## Fragen zu E-Mails

### Wo konfiguriere ich den E-Mail-Versand?

In der Menüleiste gibt es einen Punkt "Einstellungen". Hier kann man konfigurieren, ob der E-Mail-Versand überhaupt
aktiv sein soll und ferner wie Mail Server und andere Konfigurationen lauten.

### Die Links zu gestellten Urlaubsanträgen in den verschickten E-Mails sind nicht korrekt, was kann ich tun?

Wie die Basis URL der Links in den verschickten E-Mails aussieht, wird ebenfalls unter dem Punkt "Einstellungen"
konfiguriert. Hier gibt es ein Textfeld für "Basis URL der Anwendung für Links in E-Mails". Die hier eingestellte
URL wird herangezogen, um die Links zusammen zu bauen, die in den E-Mails verwendet werden.

### Wie kann ich den E-Mail-Versand für bestimmte Benutzer deaktivieren?

In der Menüleiste gibt es einen Punkt "Benutzer". Dort kann man einzelne Benutzer bearbeiten. Bei der Zuordnung von
Berechtigungen hat man zusätzlich die Möglichkeit auszuwählen, ob die E-Mail-Benachrichtigung zur jeweiligen Rolle
aktiv oder nicht aktiv sein soll. Die E-Mail-Benachrichtigung, die man erhält, wenn der eigene Urlaubsantrag
genehmigt/abgelehnt/storniert wurde, kann man nicht deaktivieren.

## Fragen zum Drucken

### Wie konfiguriere ich Ausdrucke

Auf manchen Seiten der Urlaubsverwaltung gibt es einen "Drucken" Button. Dieser löst ein Drucken der aktuellen Webseite
aus. Dies ist nur eine Abkürzung, um die aktuelle Webseite zu drucken. Man könnte auch die Webseite über die
Standard-Druckfunktion des Browsers ausdrucken. Wie man bspw. im Firefox Webseiten druckt, kann man hier nachlesen:
https://support.mozilla.org/de/kb/Eine-Webseite-drucken

Manche Seiten der Urlaubsverwaltung haben sehr viel horizontalen Inhalt, können daher nur im Querformat gedruckt werden.
Beim Auslösen des Drucks ist dann also darauf zu achten, dass beim Punkt "Ausrichtung" der Wert "Querformat" aktiviert
ist:

![Seite einrichten](https://raw.githubusercontent.com/wiki/synyx/urlaubsverwaltung/img/Seite_einrichten.png)

Man kann sich auch eine Druckvorschau anzeigen lassen, wenn man statt über den "Drucken" Button über die normale
Druckfunktion des Browsers druckt. Dann sieht man auch das jeweilige Verhalten im Quer- und Hochformat,
vgl. [Beispiel Screenshot](http://raw.githubusercontent.com/wiki/synyx/urlaubsverwaltung/img/Druckvorschau.png)



