### Welcher Benutzer bekommt die Admin-Rechte bei Authentifikation mit LDAP/AD?

Nach der erfolgreichen Installation der Urlaubsverwaltung bekommt der erste Benutzer, der sich einloggt, automatisch die Rolle
> OFFICE: darf Einstellungen zur Anwendung vornehmen, die Daten aller Mitarbeiter verwalten, Urlaub für alle Mitarbeiter beantragen/stornieren und Krankmeldungen pflegen

Dies liegt daran, dass der erste Benutzer, der sich einloggt, normalerweise derjenige ist, der globale Einstellungen wie den E-Mail Versand in der Anwendung konfiguriert. Weitere privilegierte Rollen, wie z.B. BOSS, müssen von diesem Benutzer vergeben werden.

Es ist geplant, das aktuelle Berechtigungskonzept feingranularer zu gestalten:<br/>
https://github.com/synyx/urlaubsverwaltung/issues/467

### Wo kann ich neue Benutzer anlegen?

In der Menüleiste gibt es einen Punkt "Benutzer". Hier können neue Benutzer
erstellt werden. Hier werden sowohl die Stammdaten (Name etc.) des Benutzers
gepflegt, als auch sein Urlaubsanspruch und seine
Arbeitszeit.

### Wieso kann ein Benutzer keinen Urlaub beantragen?

Damit ein Benutzer Urlaub beantragen kann, müssen seine Daten vollständig sein.
Unter dem Menüpunkt "Benutzer" sieht man eine Liste der Benutzer. Klickt man auf
einen Benutzer (Klick auf ganze Zeile) gelangt man auf die Übersichtsseite des
Benutzers. Klickt man auf das Details-Icon) gelangt man auf die Übersicht der
Daten des Benutzers. Hier können die einzelnen Benutzerdaten wie Stammdaten,
Arbeitszeiten und Urlaubsanspruch durch Klick auf die Editieren-Aktion
(Stift-Icon) gepflegt werden. Sobald der Benutzer über alle erforderlichen Daten
verfügt, sollte er auch in der Lage sein, Urlaub zu beantragen.

### Wie kann ich den Urlaubsanspruch eines Benutzers für das nächste Jahr pflegen?

Bei der Übersicht der Benutzerdaten (vgl. obige Frage) gibt es einen Unterpunkt
"Urlaubsanspruch". Die angezeigte Jahreszahl stellt standardmäßig das aktuelle
Jahr dar. Man kann aber auf die Jahreszahl klicken, um ein anderes Jahr
auszuwählen. So kann man bspw. das nächste Jahr auswählen, um den
Urlaubsanspruch für das nächste Jahr einzutragen.

Das manuelle Eintragen des Urlaubsanspruchs für das nächste Jahr ist aber nur
dann notwendig, wenn der Urlaubsanspruch für das nächste Jahr sich vom
diesjährigen unterscheidet. Ansonsten hat der Benutzer im nächsten Jahr einfach
den gleichen Urlaubsanspruch, den er im aktuellen Jahr hat.

![Urlaubsanspruch bearbeiten](https://raw.githubusercontent.com/wiki/synyx/urlaubsverwaltung/img/Holiday_next_year.png)

### Muss ich den Resturlaub der Benutzer manuell eintragen?

Nein. Zum Anfang eines neuen Jahres (nachts am 1. Januar) läuft automatisch ein
Prozess, der den Resturlaub für das neue Jahr anhand des bis dato genommenen
Urlaubs im alten Jahr berechnet.

Wenn bereits Resturlaub für das nächste Jahr eingetragen wurde, wird dieser
am 1. Januar automatisch überschrieben.