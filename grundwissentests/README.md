# Grundwissentests am PC – Anleitung

**Lehrerbereich:** https://matthiasknollmueller.github.io/JavaGrundlagenGym/grundwissentests/#lehrer

## 1. Test erstellen

1. Lehrerbereich öffnen und ein **Lehrerpasswort** eintragen (mind. 6 Zeichen).
   - Mit diesem Passwort werden die Abgaben verschlüsselt. Nur damit lassen sie sich später öffnen.
   - Das Passwort wird nirgends gespeichert. Wer es vergisst, kann die Codes dieses Tests nicht mehr auswerten.
2. **Titel** eintragen, optional eine **Bearbeitungszeit** (0 = ohne Limit; bei Ablauf wird automatisch abgegeben).
   - Optional einen **Abgabelink** eintragen, z. B. den Link zum Teams-Chat der Klasse (in Teams: Chat → „…“ → „Link kopieren“). Die Schüler bekommen dann den Knopf „Code kopieren und Abgabe öffnen“.
3. Aufgaben zusammenstellen:
   - Knopf **„Wie Excel-Test Klassendefinitionen“** übernimmt den bisherigen Kurztest (25 BE), oder
   - pro Aufgabentyp die gewünschte **Anzahl** eintragen.
   - Mit **„+ freie Aufgabe“** eigene Aufgaben ergänzen (werden von Hand bewertet; `Code` in Backticks setzen).
4. **„Testlink erzeugen“** und den Link in den Teams-Chat der Klasse posten (der Link ist lang, also nicht abtippen lassen).
   - Mit „Als Schüler ausprobieren“ den Test vorher selbst ansehen.
   - Die letzten Tests stehen unter „Zuletzt erstellte Tests“ (nur auf diesem Gerät).

Jede Schülerin und jeder Schüler bekommt eigene Zufallswerte. Aufgabentypen und BE sind für alle gleich.

## 2. Test schreiben (Schülersicht)

1. Link öffnen, Namen und Klasse eintragen, „Test beginnen“.
2. Antworten werden beim Tippen gespeichert. Ein Neuladen derselben Seite ist unproblematisch, das Schließen des Tabs startet einen neuen Test.
3. „Test abgeben“, dann erscheint der **Abgabecode** (beginnt mit `GWT1-`).
4. Code kopieren und als eigene Nachricht in den Teams-Chat der Klasse senden (Strg+V, Enter). Der Code ist verschlüsselt, die anderen können damit nichts anfangen.

## 3. Auswerten

1. Lehrerbereich → Tab **„Auswerten“**, dasselbe Lehrerpasswort eintragen.
2. Im Teams-Chat die Nachrichten mit den Codes markieren und kopieren (oder Codes einzeln kopieren) und alles in das Feld einfügen. Namen, Uhrzeiten und sonstiger Text werden ignoriert, doppelt gepostete Codes nur einmal gezählt. Dann **„Auswerten“**.
3. Die Tabelle zeigt pro Schüler: Dauer, **Fensterwechsel**, **Einfügen** aus der Zwischenablage, BE, Prozent und **Notenvorschlag**.
   - Hinweise wie „Name mehrfach“ oder „2. Start an diesem PC“ deuten auf einen Neustart hin.
   - „(x prüfen)“ heißt: Mindestens eine Aufgabe sollte von Hand angesehen werden (z. B. freie Aufgaben, unklare Fehlersuche).
4. **„Details“** öffnet Antwort, Musterlösung und Prüfpunkte je Aufgabe. Unter „Deine Bewertung“ lassen sich die BE anpassen. Die Änderungen werden auf diesem Gerät gespeichert.
5. **Notenschlüssel** bei Bedarf anpassen (Standard: Note 4 ab 50 %). Darunter stehen die Grenzen in BE.
   - **Abzug je Tippfehler** (0 / 0,5 / 1 BE): Ein Wort mit einem vertauschten, fehlenden, falschen Buchstaben oder falscher Groß-/Kleinschreibung (z. B. `itn` statt `int`) wird als richtig gewertet, kostet aber diesen Abzug. Solche Aufgaben sind zum Prüfen markiert.
6. **„Als CSV exportieren“** erzeugt eine Liste für Excel.

## Hinweise

- Schüler können den Lehrerbereich zwar öffnen, aber ohne Passwort keine Codes auswerten.
- Die automatische Korrektur akzeptiert frei gewählte Parameter-, Methoden- und Objektnamen sowie `this.x = x` und `System.out.println(...)`.
- Fehlt ein Zeichen im Code, meldet die Auswertung „Code beschädigt“. Dann den Code noch einmal vollständig abgeben lassen.
