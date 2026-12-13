# libtibik

[English](README.md) &middot; **Deutsch** &middot; [Bahasa Indonesia](README.id.md) &middot; [Português (Brasil)](README.pt_BR.md) &middot; [Русский](README.ru.md) &middot; [简体中文](README.zh_CN.md)

<p align="center">
  <img src="icon.png" alt="Tibik icon" width="128">
</p>

<p align="center">
  <img src="assets/powered-by-autism.de.svg" alt="Angetrieben von Autismus" height="28">
</p>

Tibik (libtibik) ist eine Quality-of-Life-Mod für Sky: Children of the Light (Sky: Kinder des Lichts) auf Android und Windows. Sie automatisiert die sich wiederholenden Aufgaben: Kerzen farmen, Farbschmetterlinge sammeln und zwischen Welten teleportieren. Außerdem bietet sie In-Game-Steuerungen für Position, Energie, Rufe und Chat-Verschlüsselung.

## <img src="assets/android.svg" alt="" height="18"> Schnellstart - Android

1. Installiere Canvas, das Framework, das Sky-Mods auf Android lädt:<br>
   https://github.com/skyprotocol/canvas-distribution/releases/latest
2. Lade `libtibik.so` aus dem neuesten Release herunter:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
3. Öffne Canvas.
4. Füge `libtibik.so` als Mod hinzu. Tippe auf „Mod hinzufügen".<br>
   _Öffne die `.so`-Datei nicht mit einer anderen App (Notizen, Galerie, Archivierer); nur Canvas kann sie laden._
5. Starte Sky von dort.
6. Sobald Sky läuft, erscheint Tibik in der Mod-Palette von Canvas.

## <img src="assets/windows.svg" alt="" height="18"> Windows / PC

<p align="center">
  <img src="assets/windows-unavailable.de.svg" alt="Windows vorübergehend nicht verfügbar" width="720">
</p>

Tibik für Windows ist vorübergehend nicht verfügbar. Die Installationsschritte unten dienen nur noch als Referenz.

<details>
<summary><b>Frühere Installationsschritte (nur zur Orientierung)</b></summary>

Du brauchst Sky von Steam. Sky auf dem PC gibt es nur für Windows.

Es gibt zwei Wege. Nimm den ersten, wenn du unsicher bist.

### Der einfache Weg: die App macht es

Der Tibik Launcher setzt die Mod für dich ein und nimmt sie später wieder raus.

1. Geh zum neuesten Release:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Lade die Datei herunter, deren Name mit `Tibik-Launcher-Setup` anfängt.
3. Öffne die Datei, die du gerade geladen hast.<br>
   Windows zeigt vielleicht ein blaues Fenster mit **Der Computer wurde durch
   Windows geschützt**. Klicke auf **Weitere Informationen**, dann auf **Trotzdem
   ausführen**. Windows sagt das, weil die App neu ist. Es ist nichts kaputt.
4. Sie richtet sich selbst ein und geht auf. Windows fragt dich nicht um
   Erlaubnis.
5. Sie sucht deinen Sky-Ordner von allein. Findet sie ihn nicht, öffne die
   **Einstellungen** und wähle den Ordner selbst.
6. Steht in einem gelben Balken *Sky can't use mods yet*, klicke auf **Set up**.
   Lies, was dort steht, und klicke dann noch einmal auf **Set up**.
7. Klicke auf der Tibik-Karte auf **Install**. Lies, was dort steht, und klicke
   dann auf **Add**.
8. Starte Sky über Steam, so wie immer.
9. Tibik erscheint, sobald du im Spiel bist.

Zum Entfernen öffnest du später die App und klickst auf der Tibik-Karte auf
**Remove**. Diese Anleitung brauchst du dafür nicht mehr.

### Was sich auf deinem Computer ändert

Das legt eine Datei namens `winhttp.dll` neben das Spiel. Windows öffnet diese
Datei, wenn Sky startet. So kommt die Mod hinein.

Manche Antivirenprogramme mögen das nicht. Deins löscht die Datei vielleicht
oder zeigt eine Warnung. Das Antivirenprogramm macht dann seine Arbeit. Es
bedeutet nicht, dass etwas schiefgelaufen ist. Du kannst alles rückgängig machen
- siehe unten.

Das ist auf beiden Wegen gleich. Die App nimmt dir nur das Kopieren ab.

<details>
<summary><b>Oder von Hand</b></summary>

Nimm das, wenn du keine zweite App starten möchtest.

1. Lade `Tibik-Windows.zip` aus dem neuesten Release herunter:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Schließe Sky, falls es offen ist.
3. Finde deinen Sky-Ordner. Klicke in Steam mit rechts auf **Sky: Children of
   the Light**. Wähle **Verwalten**, dann **Lokale Dateien durchsuchen**. Ein
   Ordner geht auf. `Sky.exe` liegt darin.
4. Entpacke die Datei, die du geladen hast.
5. Kopiere alles aus dem Zip in diesen Ordner. Lass die kleineren Ordner so, wie
   sie sind. Danach liegt in deinem Sky-Ordner das hier:

   ```
   Sky.exe
   winhttp.dll
   html-config.json
   htmodloader\mods\tibik\tibik.dll
   ```

6. Starte Sky über Steam, so wie immer.
7. Tibik erscheint, sobald du im Spiel bist.

</details>

</details>

### Wieder ausschalten

Hast du die App benutzt, öffne sie und klicke auf **Remove**. Den Rest macht sie.

Von Hand schließt du Sky und löschst dann genau diese eine Datei:

```
htmodloader\mods\tibik\tibik.dll
```

Danach startet Sky ohne Tibik.

Lass den Rest dieses Ordners, wo er ist. Darin liegen deine Einstellungen,
Wegpunkte, deine Herzziele und deine Noten. Außerdem liegt dort
`identity.json`, deine Tibik-Anmeldung auf diesem PC. Löschst du sie ohne
Wiederherstellungsphrase, und ist kein anderes Gerät mehr angemeldet, lässt sich
das Konto nicht mehr zurückholen. Eine Wiederherstellungsphrase legst du in der
Mod an, unter „Über" → „Konto" → „Wiederherstellungsphrase". Willst du neu
anfangen, nimm „Einstellungen zurücksetzen" im Tab „Über" der Mod, statt Dateien
zu löschen.

Lösche auch den Ordner `htmodloader` nicht. Der Ordner oben liegt darin.

`winhttp.dll` und `html-config.json` sind der Mod-Loader. Er startet Tibik und
sonst nichts. Du kannst die beiden also auch löschen, wenn der Loader ebenfalls
weg soll.

## Sprachen

**Wir sprechen deine Sprache!**

<!-- coverage:start -->
| Sprache | Fortschritt | Übersetzer |
| --- | --- | --- |
| 🇺🇸 English | 100% (1665/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇮🇩 Bahasa Indonesia | 99% (1664/1665) | - |
| 🇧🇷 Português (Brasil) | 99% (1658/1665) | Zixzto |
| 🇻🇳 Tiếng Việt | 99% (1664/1665) | [vulogah](https://github.com/vulogah), HugeFrog24 |
| 🇨🇳 简体中文 | 98% (1632/1665) | ciyun415, zzj123 |
| 🇩🇪 Deutsch | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇷🇺 Русский | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇬🇪 ქართული | 92% (1534/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
<!-- coverage:end -->

**So wechselst du die Sprache:**<br>
Öffne den Tab „Über" → scrolle zu „Sprache" → „Übersetzungspakete verwalten".

**So trägst du eine Übersetzung bei:**<br>
Hol dir die String-Vorlage → übersetze → teste lokal (vom Gerät importieren) → öffne einen PR (Pull Request). Nach dem Merge wird sie über den In-Game-Sprachmanager an alle ausgeliefert.

Neu bei Pull Requests? Sieh dir GitHubs [Anleitung](https://docs.github.com/de/pull-requests) an.

## Roadmap

| Status | Funktion | Beschreibung |
| --- | --- | --- |
| ⏳ | Freundschaftsaktionen mit Fremden | Biete Umarmungen, High Fives und andere Freundschaftsaktionen auch Spielern an, mit denen du nicht befreundet bist. Mit bestehenden Freunden funktionieren sie bereits |

## Fehler und Vorschläge

Einen Fehler gefunden oder eine Idee? [Öffne ein Issue](https://github.com/HugeFrog24/libtibik/issues). Beschreibe bei einem Fehler, was passiert ist und was du erwartet hast, und gib an:

- Gerätemodell
- Sky-Version
- Screenshots (falls vorhanden)

**Ein Screenshot kann helfen, dein Protokoll zu finden.** Öffne in Tibik **Protokoll → Teilen** und schicke einen Screenshot des ganzen **Diagnose-Halos**, des quadratischen Rings aus farbigen Punkten. Ist er schon um dein Menüsymbol sichtbar, kannst du ihn stattdessen im Screenshot des Problems mit aufnehmen.

<p align="center">
  <img src="assets/diagnostics/halo-example.png" alt="Beispiel eines Diagnose-Halos: vier quadratische Ringe aus farbigen Punkten um das Tibik-Symbol" width="240">
</p>

*Nur ein Beispiel - erfundene Geräte- und Sitzungs-IDs. Schicke einen Screenshot aus deinem eigenen Tibik.*

Der Halo identifiziert deine Tibik-Installation und die aktuelle Sitzung, damit der Entwickler nach dem hochgeladenen Protokoll suchen kann. Er enthält kein Passwort. Ist der Halo nicht verfügbar oder wird eine Protokolldatei benötigt, nutze **Protokoll → Teilen → Auf Gerat speichern / Datei senden** oder **Protokoll → Log kopieren**.
