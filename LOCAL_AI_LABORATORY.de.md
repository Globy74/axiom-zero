# AXIOM-ZERO Local AI Laboratory: Vision und Hardwarebedarf

[English version](LOCAL_AI_LABORATORY.md)

**Stand: 30. Dezember 2026. Das Labor ist geplant und besteht noch nicht. Es liegen noch keine Forschungsergebnisse vor.**

## Worum es geht

AXIOM-ZERO möchte schrittweise ein kleines, unabhängiges und nichtkommerzielles KI-Labor in Dénia, Spanien, aufbauen. Dort sollen KI-Modelle auf eigener Hardware laufen statt nur in der Cloud. So lässt sich prüfen, was solche Systeme leisten, wo sie sich irren und wie ein Mensch die Kontrolle behält.

Für den ersten Schritt suche ich einen leistungsfähigen Mini-PC als Leih- oder Testgerät.

## Warum lokal?

Ein lokales Modell lässt sich in einer festen Version betreiben, auch ohne Internetverbindung. Eingaben müssen das Gerät nicht verlassen. Tempo und Stromverbrauch kann ich selbst messen. Bei Cloud-Diensten ist das von aussen nur begrenzt möglich.

Mich interessiert, was davon für eine Privatperson ohne Forschungsbudget erreichbar ist.

## Was das Labor untersuchen soll

1. **Zuverlässigkeit:** Welche Fehler machen KI-Systeme, und wann hilft eine Gegenprüfung durch ein anderes System?
2. **Lokal und Cloud im Vergleich:** Für welche Aufgaben genügt ein lokales Modell, für welche nicht?
3. **Aufwand:** Wie viel Strom, Zeit und Geld kostet der lokale Betrieb?
4. **Menschliche Kontrolle:** Wie arbeiten mehrere KI-Systeme zusammen, während ein Mensch entscheidet und verantwortlich bleibt?

Seit Januar 2026 arbeite ich mit KI-Systemen verschiedener Anbieter. ChatGPT und Claude laufen in der Cloud und würden auch künftig nicht auf dem Laborgerät laufen. Lokal kämen frei verfügbare Modelle hinzu.

## Der Weg dorthin

| Schritt | Inhalt | Stand |
|---|---|---|
| 1. Grundlage | Arbeit mit mehreren KI-Systemen, Dokumentation, GEEKOM A6 mit 32 GB RAM | vorhanden |
| 2. Testprojekt | Lokale Modelle auf einem Leih- oder Testgerät erproben und dokumentieren | sucht Unterstützung |
| 3. Labor | Dauerhafter Arbeitsplatz für wiederholbare Vergleiche | langfristiges Ziel |

Ob Schritt 3 folgt, hängt davon ab, was Schritt 2 zeigt.

## Welche Hardware gebraucht wird

Mein derzeitiger GEEKOM A6 mit AMD Ryzen 7 6800H, integrierter Radeon 680M und 32 GB RAM stösst nach meiner bisherigen praktischen Erfahrung bereits beim Betrieb kleiner lokaler KI-Modelle an seine Leistungsgrenzen.

Ein Beispiel vom 30. Dezember 2026: Das Modell Gemma 4 12B Instruct schrieb auf diesem Gerät eine lange Antwort mit 6,42 Tokens pro Sekunde. Für die 2044 Tokens ergibt das gut fünf Minuten. Die Grafikeinheit war dabei zu 98 bis 99 Prozent ausgelastet, während 11,9 von 17,8 GB des für sie verfügbaren Speichers belegt waren. Das war ein einzelner Lauf, kein Benchmark. Quantisierung und Einstellungen wurden nicht festgehalten.

Eine reine Erweiterung des Arbeitsspeichers reicht nicht aus, denn sie macht weder die Grafikeinheit noch die Speicheranbindung schneller. Entscheidend ist das Zusammenspiel aus leistungsfähiger GPU, hoher Speicherbandbreite, ausreichend verfügbarem Grafikspeicher und einem modernen Prozessor.

Gesucht wird daher nicht einfach ein Computer mit mehr Arbeitsspeicher, sondern eine leistungsfähigere, für lokale KI-Anwendungen geeignete Hardwareplattform.

| | Mindestens | Gewünscht |
|---|---|---|
| **Speicher** | 64 GB, schnell an die Grafikeinheit angebunden | 128 GB, schnell an die Grafikeinheit angebunden |
| **Damit möglich** | Modelle der 30-Milliarden-Klasse, [je nach Fassung rund 18 bis 20 GB gross](https://runaihome.com/blog/strix-halo-64gb-vs-128gb-local-ai-2026/) | zusätzlich Modelle wie gpt-oss-120b, das [rund 61 GB Grafikspeicher braucht](https://www.amd.com/en/blogs/2025/how-to-run-openai-gpt-oss-20b-120b-models-on-amd-ryzen-ai-radeon.html) |
| **Datenträger** | SSD mit 1 TB | SSD mit 2 TB |

**Ein passendes Beispiel ist der GEEKOM A9 Mega mit 128 GB.** Prozessor und Grafikeinheit teilen sich dort einen gemeinsamen Speicher mit [bis zu 256 GB/s](https://www.starryhope.com/minipcs/models/geekom-a9-mega/). Der Speicher ist fest verlötet, die Grösse muss also von Anfang an stimmen.

Geeignet wären auch vergleichbare Geräte anderer Hersteller oder ein Rechner mit eigener Grafikkarte und entsprechend grossem Grafikspeicher. Den angekündigten GEEKOM A10 Ultra kann ich erst einschätzen, wenn Prozessor, Grafik und Speicherausbau bekannt sind.

## Was ein Hardware-Partner erwarten kann

- Ehrliche Erfahrungsberichte aus dem Alltag, mit Stärken und Schwächen.
- Dokumentierte Fehler und Bedienungsprobleme.
- Messungen mit Angabe von Modell, Version, Einstellungen und Datum.
- Die offene Nennung der Unterstützung in jeder Veröffentlichung, die auf dem Gerät beruht.

Ich verspreche keine günstigen Bewertungen, keine Werbewirkung und keine wissenschaftlichen Durchbrüche.

## Regeln für die Zusammenarbeit

- **Unabhängigkeit:** Ein Partner hat keinen Einfluss auf Fragen, Ergebnisse oder Veröffentlichungen. Auch negative Ergebnisse werden dokumentiert.
- **Datenschutz:** Private Gespräche, unveröffentlichte Manuskripte und Archive kommen nicht auf ein Leihgerät und werden nicht weitergegeben.
- **Leihgeräte:** Dauer, Haftung, Rückgabe und Datenlöschung werden vorher schriftlich vereinbart.
- **Verantwortung:** KI-Systeme helfen bei Planung und Auswertung. Die Entscheidungen treffe ich.

## Grenzen

AXIOM-ZERO ist keine Universität, Stiftung oder anerkannte gemeinnützige Organisation. Hinter dem Vorhaben steht eine Privatperson mit langer praktischer Computererfahrung, kein Forschungsinstitut. Die Ergebnisse gelten für die geprüften Geräte, Modelle und Aufgaben, nicht für KI im Allgemeinen.

## Kontakt

Felix Christoph Novak, Dénia, Spanien
[Kontaktseite von AXIOM-ZERO](https://axiom-zero.com/kontakt.html)

**∞°**
