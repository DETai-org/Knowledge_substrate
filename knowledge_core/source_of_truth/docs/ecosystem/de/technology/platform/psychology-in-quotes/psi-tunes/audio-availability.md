---
title: "Audioverfügbarkeit in ΨTunes"
lang: de
translation_of: /ru/technology/platform/psychology-in-quotes/psi-tunes/audio-availability/
---

# Audioverfügbarkeit in ΨTunes

[← Anhören und Lesezeichen](listening.md)

Ziel ist es, eine begonnene Wiedergabe unterwegs auch bei wechselnder Verbindung fortzusetzen. Telegram und das Gerät können bei gesperrtem Bildschirm die App-Aktivität einschränken.

> Dies ist das geplante Modell. Bis zur Veröffentlichung bestimmt die App-Oberfläche, welche Aktionen verfügbar sind.

## Normales Anhören {#regular-listening}

Der kurze Medienpuffer kann kleine Unterbrechungen überbrücken, garantiert aber keine Minutenreserve. In unseren Android-Telegram-Tests lief die direkte native Wiedergabe bei gesperrtem Bildschirm weiter; die gesteuerte Vorladung erschöpfte ihren Vorrat. Vollständig gespeichertes Audio ließ sich ohne Netz abspielen. Diese Ergebnisse gelten nicht garantiert für jedes Gerät.

Geplant ist die Vorbereitung des aktuellen und nächsten Kapitels parallel zur normalen Wiedergabe, sofern die App laden kann. Beim Buchwechsel können temporäre Daten freigegeben werden. Nachladen im Hintergrund ist nicht garantiert; ohne gespeicherte Daten kann die Wiedergabe stoppen.

## Warum ein Buch offline herunterladen? {#offline-download}

Vor einer Reise lässt sich ein ausgewähltes Hörbuch vollständig auf dem Gerät vorbereiten. Nach Abschluss kann der bereits geöffnete Player gespeichertes Audio ohne neue Netzabfragen pro Fragment nutzen.

Geplant sind Fortschrittsanzeige und Bereitschaftsstatus im Player sowie ein grünes Symbol in der Bibliothek. Der Wechsel zu einem anderen offline gespeicherten Buch erfordert eine Bestätigung. Das bisherige Buch bleibt gemäß den normalen Zugangsbedingungen in der Bibliothek; wichtige gespeicherte Stellen können erhalten bleiben.

Downloads benötigen Datenvolumen und Speicherplatz. Vor dem Verlust der Verbindung abschließen; der Browser kann Speicher freigeben. Hörrechte gelten weiterhin. Weder der Offline-Start der gesamten Mini-App noch Offline-Lesen wird zugesagt. Lesezeichen und Hörposition sollen im bereits geöffneten Player lokal gespeichert und später synchronisiert werden.

## Wichtige Stellen {#anchor-points}

Buch- und Kapitelanfänge, Kapitelenden, Lesezeichen und die letzte Hörposition dienen als vorbereitete Bezugspunkte. Überlappende Audiodaten werden wiederverwendet; ein Lesezeichen gewährt kein Hörrecht.

[Player und Lesezeichen verwenden](listening.md)
