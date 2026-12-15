# TrailforksFusedGPS

> **Läuft auf dem Hammerhead Karoo 2 und Karoo 3** (getestet: Karoo 3 mit Android 12, Karoo 2 mit Android 8.1 ab Version 1.5.1). Für den Karoo 2 siehe [Anleitung Karoo 2](#anleitung-karoo-2-trailforks-mit-pro-einrichten).

*English version: [README.md](README.md) (ausführlicher: Problem, Ursache, Lösung)*

Anzeigename auf dem Karoo: **TrailforksFusedGPS** (steht in der App-Liste direkt nach Trailforks). Paketname: `ch.dansoft.karoofusedgps`

Kleine Android-App für den **Hammerhead Karoo 2 und 3**: Sie leitet die GPS-Positionen des Karoo an den
Android-Standortdienst **„fused“** weiter, damit nachgeladene Apps wie **Trailforks** den Standort
laufend bekommen.

## Problem

Auf dem Karoo 3 (Android 12) liefert der „fused“-Dienst von Qualcomm (`com.qualcomm.location`) nie eine
Position. Trailforks (Kartenbibliothek Mapbox) hört aber auf „fused“ und übernimmt eine neue Position
nur kurz nach dem Einschalten des Displays. Getestet am 21.11.2026: Mit einem simulierten
„fused“-Standort folgt Trailforks laufend.

## Lösung

Die App ersetzt „fused“ durch einen Test-Provider (Mock-Location) und speist jede echte GPS-Position
1:1 dort ein (Genauigkeit, Höhe, Geschwindigkeit, Richtung). Sie fragt das GPS selbst jede Sekunde an,
denn ohne Karoo-App im Vordergrund fragt das Karoo-System GPS nur alle 30 Minuten an. Auf Wunsch
pausiert diese Anfrage bei ausgeschaltetem Display (Schalter, siehe unten). Den GPS-Provider
ersetzt sie nicht: Die Karoo-App und Locus Map holen ihr GPS
direkt und sind nicht betroffen. Die Weiterleitung startet nach dem Einschalten des Karoo automatisch (LOCKED_BOOT_COMPLETED und BOOT_COMPLETED, mit bis zu drei Versuchen). Jeder Schritt steht im Log: `adb logcat -s KarooFusedGPS`.

## Schalter in der App

Im Karoo-Stil: eingeschaltet schwarzer Knopf, ausgeschaltet hellgrau.

| Schalter | Grundeinstellung | Wirkung |
|---|---|---|
| Weiterleitung GPS → fused | ein | Aus entfernt den Fused-Ersatz, alles wie vorher |
| Autostart beim Einschalten | ein | Aus: Weiterleitung startet erst, wenn man die App öffnet (nach einem App-Update startet sie immer) |
| Auch bei Display aus weiterleiten | ein | GPS-Anfrage läuft auch bei dunklem Display weiter, damit Aufzeichnungen in Trailforks nicht unterbrechen. Aus spart etwas Strom, Trailforks bekommt dann bei dunklem Display keine Positionen |

| Schalter | Status |
|---|---|
| <img src="docs/app-schalter.png" width="240" alt="Schalter in der App"> | <img src="docs/app-status.png" width="240" alt="Status in der App"> |

*Screenshots vom Karoo 2, Version 1.5.1.*

## Getestet mit

| Komponente | Karoo 3 | Karoo 2 |
|---|---|---|
| Karoo-Firmware | 1.665.2548.20 | K2_00_007_EQ3001_HW01 (Ride-App 4.197.1) |
| Android | 12 (API 32) | 8.1 (API 27) |
| Trailforks (Sideload) | 2024.10.1 (versionCode 19168404) | 2024.10.1 (versionCode 19168404) |
| TrailforksFusedGPS | 1.4 (Tag `v1.4`), getestet 21.11.2026 | 1.5.1, getestet 15.12.2026 |

Ergebnis Karoo 3: Nach einem Neustart startet der Dienst von selbst, Trailforks folgt dem Standort laufend,
Karoo-App und Locus Map sind nicht betroffen.

Ergebnis Karoo 2: Die Weiterleitung läuft, Trailforks meldet sich bei `fused` an und zeigt den Standort
(drinnen am USB getestet). Autostart nach einem Neustart und eine echte Fahrt sind noch nicht getestet.

Andere Versionen können sich anders verhalten; mit `adb shell dumpsys location` lässt sich prüfen,
ob Trailforks beim `fused`-Provider angemeldet ist.

## Versionen und Karoo 2

| Version | Status |
|---|---|
| **1.5.1** (aktuell, `apk/karoo-fused-gps.apk`) | Behebt einen Absturz auf dem **Karoo 2** (Android 8.1, API 27): Bis Android 10 muss ein `LocationListener` `onStatusChanged`, `onProviderEnabled` und `onProviderDisabled` selbst umsetzen, sonst stürzt die App ab, sobald sich der GPS-Status ändert. Auf dem Karoo 2 am 15.12.2026 getestet: Weiterleitung läuft, Trailforks 1.63.1 zeigt den Standort. Für den Karoo 3 ändert sich nichts am Verhalten. |
| **1.5** (Tag `v1.5`, [Release mit APK](https://github.com/dansoft-ch/Karoo-TrailforksGPS/releases/tag/v1.5), Kopie in `apk/karoo-fused-gps-1.5-karoo3.apk`) | **Bewährt auf dem Karoo 3.** Stürzt auf dem Karoo 2 ab. |
| 1.4 (Tag `v1.4`) | Auf dem Karoo 3 getestet am 21.11.2026. |

Auf dem Karoo 2 lässt sich die Berechtigung `ACCESS_BACKGROUND_LOCATION` nicht setzen (gibt es erst ab Android 10), sie wird dort auch nicht gebraucht.

**Zurück auf 1.5** (falls 1.5.1 auf dem Karoo 3 Probleme macht): Deinstallieren ist nötig, weil 1.5.1 die höhere Versionsnummer hat.

```
adb uninstall ch.dansoft.karoofusedgps
adb install apk/karoo-fused-gps-1.5-karoo3.apk
```

Danach die Befehle aus „Auf den Karoo bringen“ für Berechtigungen und Mock-Location erneut ausführen.

## Bauen

GitHub Actions baut bei jedem Push die APK und legt sie als `apk/karoo-fused-gps.apk` ins Repository
(Bot-Commit). Danach `git pull`.

Signiert wird mit dem festen Schlüssel in `keystore/`, damit sich neue Versionen über alte
installieren lassen.

## Auf den Karoo bringen (adb, Karoo per USB, USB-Debugging erlaubt)

```
adb install -r apk/karoo-fused-gps.apk
adb shell pm grant ch.dansoft.karoofusedgps android.permission.ACCESS_FINE_LOCATION
adb shell pm grant ch.dansoft.karoofusedgps android.permission.ACCESS_COARSE_LOCATION
adb shell pm grant ch.dansoft.karoofusedgps android.permission.ACCESS_BACKGROUND_LOCATION
adb shell appops set ch.dansoft.karoofusedgps android:mock_location allow
adb shell am start -n ch.dansoft.karoofusedgps/.MainActivity
```

Der `appops`-Befehl entspricht „Entwickleroptionen → App für simulierte Standorte → TrailforksFusedGPS“.

In der App zeigt der Status, ob der Fused-Ersatz aktiv ist und wie viele Positionen weitergeleitet
wurden. Positionen gibt es nur, wenn der Karoo GPS-Empfang hat.

## Rückgängig machen

Schalter in der App aus (entfernt den Fused-Ersatz) oder ganz deinstallieren:

```
adb uninstall ch.dansoft.karoofusedgps
```

Danach läuft „fused“ wieder über Qualcomm, alles ist wie vorher.

## Anleitung Karoo 2: Trailforks mit Pro einrichten

Am 15.12.2026 auf einem Karoo 2 (Android 8.1) so eingerichtet:

1. **USB-Debugging einschalten:** Einstellungen → Über das Gerät → 7× auf die Build-Nummer tippen,
   dann in den Entwickleroptionen USB-Debugging aktivieren. Kabel neu einstecken und die Abfrage am
   Karoo bestätigen. Vorher meldet sich der Karoo 2 am PC nur als Dateispeicher.
2. **Trailforks 2024.10.1 installieren** (dieselbe Version wie auf dem Karoo 3, braucht Android 8.1;
   die 2026er-Versionen brauchen Android 9 und laufen auf dem Karoo 2 nicht):
   `adb install -r Trailforks_2024.10.1.apk`. Ältere Versionen wie 1.63.1 erkennen Pro über das
   Konto nicht.
3. **TrailforksFusedGPS ab 1.5.1 installieren** (siehe oben; 1.5 stürzt auf dem Karoo 2 ab).
4. **Pro über das Konto, nicht über „Restore Pro Subscription“:** Restore läuft über Google Play,
   und Google Play gibt es auf dem Karoo nicht (`BILLING_UNAVAILABLE`). Stattdessen in Trailforks mit
   dem Trailforks/Outside-Konto einloggen; Pro muss an diesem Konto hängen.
5. **Login bequem vom PC aus:** Mit [scrcpy](https://github.com/Genymobile/scrcpy) erscheint der
   Karoo-Bildschirm als Fenster, getippt wird mit der PC-Tastatur:
   `scrcpy -s <Seriennummer> --stay-awake --no-audio`. Ein Rechtsklick ins Fenster wirkt wie die
   Zurück-Taste und blendet die Tastatur aus.
6. **Fehlender „Weiter“/„Login“-Knopf:** Das Login-Fenster von Trailforks 2024.10.1 passt nicht auf
   den kleinen Karoo-2-Bildschirm, der Knopf wird unsichtbar. Abhilfe: Anzeige vorübergehend
   verkleinern, Trailforks neu starten, einloggen, dann zurückstellen:

   ```
   adb shell wm density 240
   adb shell am force-stop com.pinkbike.trailforks
   (Trailforks öffnen und einloggen)
   adb shell wm density reset
   ```

   `wm density` gilt für das ganze Gerät, nicht nur für Trailforks. Deshalb nach dem Login unbedingt
   `reset` ausführen. Der Login bleibt danach erhalten; Pro erkennt man am Logo „Trailforks PRO“ im
   Menü.
