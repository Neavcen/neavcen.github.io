---
layout: post
title: So startest du ein Projekt richtig
description: Zum Start eines Projekts werden die Weichen für dessen Verlauf und Abschluss gestellt. Was gibt es zu beachten? Welche Fallstricke solltest du vermeiden? Ich teile hier meine Erfahrungen.
image:
  path: "/assets/projektmanagement/projektstart.png"
  alt: "Titelbild generiert mit KI"
categories:
- Projektmanagement
tags:
- Projektstart
- Rahmenbedingungen
- Scheitern
- Projektziele
- Project Canvas
- C4-Modell
- Risikomanagement
- Erwartungsmanagement
- Projektplanung
date: 2026-12-25 21:00 +0100
---
{% assign mehrwerte = site.posts | where: "slug", "mehrwerte-in-kundenprojekten-messbar-und-transparent-machen" | first %}
## Einleitung
Was ist ein Projekt und warum scheitern eigentlich so viele Projekte? 

Definition "Projekt" nach IPMA®
> _"Ein Projekt ist definiert als ein einmaliges, zeitlich befristetes, interdisziplinäres und organisiertes Unterfangen, um festgelegte Arbeitsergebnisse im Rahmen vorab definierter Anforderungen und Randbedingungen zu erzielen."_

Alle Projekte haben also theoretisch gemeinsam, dass sie einen definierten Startzeitpunkt und ein definiertes Ende haben. Es liegt ein Zielbild in Form von Anforderungen sowie ein festgelegtes Budget zu Grunde. Für die Realisierung bedarf es mehrerer Personen und es liegen gewisse Rahmenbedingungen vor. Die Praxis sieht aber oft anders aus. Dies gibt bereits einen Anhaltspunkt, warum Projekte gerne auch mal in die Hose gehen.

Ich möchte mich in diesem Beitrag mit dem Projektstart beschäftigen und welche Weichen du stellen kannst, um dein Projekt erfolgreich ins Rollen zu bekommen und bestenfalls auch ins Ziel zu bringen. Mein Bezugspunkt sind dabei CPQ-Projekte, die ich bei der encoway GmbH leite. Die meisten Punkte lassen sich aber auf andere (IT-)Projekte übertragen.

## Motivation
Die Quote des Scheiterns von IT-Projekten variiert je nach Studie und Definition. Grundsätzlich kann man von etwa 50% und mehr Projekten ausgehen, die es nicht in Time, Scope oder Budget ins Ziel schaffen.[^handelsblatt] Lass dir diese Zahl mal auf der Zunge zergehen. Das sind keine rosigen Aussichten, wenn du selbst Projektmanager:in und für Projekte verantwortlich bist.

Und selbst wer in Time, Scope und Budget landet, ist nicht automatisch erfolgreich. Am Ende zählt, ob das Projekt die angestrebten Mehrwerte erzielt. Dazu habe ich einen eigenen Beitrag geschrieben: {% if mehrwerte %}[Mehrwerte in Kundenprojekten identifizieren, messbar und transparent machen](/posts/mehrwerte-in-kundenprojekten-messbar-und-transparent-machen/){% else %}"Mehrwerte in Kundenprojekten identifizieren, messbar und transparent machen" (erscheint am 03.01.2027){% endif %}.

Du und ich wollen sicherlich zu den 50% gehören, die ihre Projekte erfolgreich ins Ziel bringen. Die gute Nachricht ist, du hast einen wesentlichen Einfluss darauf, wie dein Projekt läuft und wie erfolgreich es ist. Na, verspürst du schon den Leistungsdruck? Dann lass uns mal schauen, wie wir den Druck und die aufkommende Panik durch ein strukturiertes Vorgehen eindämmen können.

Der Projektstart ist ein essenzieller Zeitpunkt im Projekt. Dieser legt den Grundstein und es ist wichtig, dass du sorgfältig vorgehst und nicht einfach blind losrennst.

## Die Gründe des Scheiterns
Viele Projekte scheitern aufgrund schlechter Planung, unpassender Ressourcenallokation, unklarer Anforderungen, fehlender Kommunikation, mangelnder Abstimmung zwischen den Beteiligten und unrealistischer Zeit- und Budgetvorgaben.[^projektron]

Im Internet gibt es unzählige Seiten, in denen du die Gründe nachlesen kannst. Ich möchte diese hier nicht nochmal ausführen, sondern lieber aus meinen Erfahrungen erzählen und meine Sicht auf die Dinge einbringen.

### Du rennst vorschnell los
Die oder der Vorgesetzte kommt zu dir und sagt: "Wir wollen Projekt XY starten und du wirst das Projektmanagement übernehmen. Lege am besten gleich los." Du bekommst ein paar lose Informationen mündlich übergeben und schon steckst du mittendrin. Du stellst vielleicht noch ein, zwei Rückfragen, die dir spontan einfallen, bist natürlich ordentlich überrumpelt in der Situation und Nein-Sagen ist eventuell keine Option. Du läufst los, sprichst mit den ersten Leuten und stellst dir ein Team zusammen, sofern es nicht bereits vorgegeben ist. In zwei Wochen steht das erste Statusgespräch an.

### Du hast nur eine vage Zieldefinition und unklare Anforderungen vorliegen
Zu oft habe ich erlebt, dass mit dem Projektauftrag nur ein vages Ziel ausgerufen wird, z.B.: "Wir wollen XY besser machen." Gerne werden qualitative Anforderungen ohne messbare Zahlen genannt. Dies würde ja eine tiefere Auseinandersetzung mit der Problemstellung erfordern. Du läufst also los, ohne wirklich zu wissen, wie das Ziel des Projekts konkret aussieht. Entsprechend wird es auch schwer, dessen Erfolg zu messen.

### Du analysierst die Risiken nicht
Du agierst nach dem Motto: "Was ich nicht weiß, macht mich nicht heiß!". Die Erstellung einer Risikoliste löst bei dir Bedrückung und Angst vor Unwägbarkeiten aus. Aus diesem Grund beschäftigst du dich nicht mit dem, was schiefgehen könnte, sondern fokussierst dich lieber darauf, was du jetzt als Nächstes tun musst.

### Ohne Plan kannst du deinen Fortschritt nur schwer messen
Du hangelst dich von Ast zu Ast, ohne einen Plan zu machen, was du wann eigentlich erreicht haben möchtest. Dadurch ist es schwer, frühzeitig zu kommunizieren, wenn du vom Weg abkommst bzw. dir die Zeit ausgeht. Ein Plan macht dich handlungsfähig, weil schnell auffällt, wenn der Plan nicht aufgeht bzw. du hinterherhängst. Wir Menschen gehen gerne vom bestmöglichen Verlauf aus und glauben auch kurz vor Ende noch, dass wir etwas schaffen können, auch wenn es objektiv überhaupt nicht mehr möglich ist.

### Die Voraussetzungen für Erfolg sind nicht erfüllt, aber du musst Fortschritte vorweisen
Ist die Grundlage für ein erfolgreiches Projekt überhaupt vorhanden? Du kannst viele Dinge tun, unheimlich beschäftigt sein, Stress ohne Ende haben, aber nichts von dem garantiert dir, dass am Ende auch etwas Sinnstiftendes dabei herauskommt. Hast du mal hinterfragt, ob es überhaupt möglich ist, die angestrebten Ziele zu erreichen? Die Voraussetzungen zu überprüfen, kann anstrengend sein, weil du mit verschiedenen Expert:innen sprechen musst. Diese sind schwer greifbar. Naja, vielleicht kannst du das ja auf später verschieben. Wird schon passen. Schließlich steht das nächste Statusmeeting bald an und du musst Ergebnisse und Fortschritte präsentieren.

### Du arbeitest im stillen Kämmerlein vor dich hin
Dein Kalender ist voll und du kommst zu nichts. Ständig diese Statustermine, in denen du dich mit anderen Leuten über den aktuellen Status abstimmen musst. Du willst doch einfach nur mal in Ruhe arbeiten. In Projekten gibt es viele Abhängigkeiten, du wartest auf Informationen oder musst Arbeitsergebnisse weitergeben. Kapazitäten müssen eingeplant werden und dafür ist wichtig, wann die notwendigen Vorarbeiten abgeschlossen sind. Nur auf sich zu schauen, führt hier nicht zum Ziel.


## Die Erfolgsfaktoren
Aus den aufgezeigten Gründen des Scheiterns lassen sich entsprechend die Erfolgsfaktoren ableiten. Ich stelle sie dir in der Reihenfolge vor, in der ich sie beim Projektstart typischerweise angehe.

### Studiere das Angebot
Bevor du mit irgendjemandem sprichst, nimm dir das Angebot vor, das der Kunde beauftragt hat. Was ist der Scope? Was genau wurde verkauft und was nicht? Wo siehst du bereits Schwierigkeiten? Wurde zu viel versprochen oder zu wenig Aufwand abgeschätzt?

Hör auf deine Intuition und Erfahrung. Wenn sich etwas beim Lesen schon komisch anfühlt, wird es im Projekt selten besser. Mache diese Themen frühzeitig kenntlich, zum Beispiel als Risiken (dazu weiter unten mehr). Jetzt ist der Zeitpunkt, an dem du solche Punkte noch ohne Gesichtsverlust ansprechen kannst. In drei Monaten heißt es: "Warum sagst du das erst jetzt?"

### Kläre die Ziele
Ein Projekt ohne klares Ziel ist wie eine Reise ohne Ziel: Du bist zwar unterwegs, weißt aber nie, ob du schon angekommen bist. Nimm dir deshalb am Anfang die Zeit, sowohl qualitative als auch quantitative Ziele herauszuarbeiten. "Wir wollen schneller Angebote erstellen" ist ein Wunsch. "Wir wollen die Angebotsdurchlaufzeit von fünf auf einen Arbeitstag senken" ist ein Ziel.

Ein klares Ziel löst Fragezeichen in den Köpfen der Beteiligten auf und schafft intrinsische Motivation, weil klar ist, wofür ihr das macht. Kläre außerdem, wer der Projektsponsor ist und woran er oder sie den Projekterfolg misst.

> Wie du Ziele und Mehrwerte konkret herausarbeitest, mit Kennzahlen hinterlegst und über die Projektlaufzeit transparent hältst, beschreibe ich ausführlich im Beitrag {% if mehrwerte %}[Mehrwerte in Kundenprojekten identifizieren, messbar und transparent machen](/posts/mehrwerte-in-kundenprojekten-messbar-und-transparent-machen/){% else %}"Mehrwerte in Kundenprojekten identifizieren, messbar und transparent machen" (erscheint am 03.01.2027){% endif %}.
{: .prompt-tip }

### Hol das gesamte Team ab und manage die Erwartungen
Zwischen Angebot und Beauftragung können mehrere Wochen oder auch Monate liegen. Zudem war meist nur ein Teil des späteren Projektteams überhaupt in der Angebotsphase involviert. Das heißt, du musst das gesamte Team abholen, und zwar intern wie beim Kunden.

Stelle vor, was der Kunde bestellt hat und was er erwarten kann. Und genauso wichtig: was er **nicht** erwarten kann.

***Erwartungsmanagement ist unfassbar wichtig.***

Wird direkt auf vermeintlich unabdingbaren Features herumgeritten, die nicht im Scope sind, mache deutlich, dass Software kontinuierlich weiterentwickelt wird und die erste Version nicht der finale Stand ist. Du musst knallhart mit dem Kunden priorisieren. Was braucht es zwingend für den Go-live, was kann in eine spätere Ausbaustufe? Passt du nicht auf, erleidest du Scope Creep, da immer wieder neue Anforderungen hinzukommen, ohne dass sich Budget oder Zeitplan ändern.

### Fülle das Project Canvas gemeinsam mit dem Kunden aus
Ich nutze in meinen Projekten das Project Canvas[^canvas]. Es fasst das Projekt mit den wichtigsten Fakten auf einer Seite zusammen: Ausgangssituation, Ziele, Scope, Meilensteine, Budget und mehr. Wie meine angepasste Version aussieht, habe ich im Beitrag [Projekte mittels Project Canvas übersichtlich darstellen](/posts/projekte-mittel-project-canvas-uebersichtlich-darstellen/) beschrieben.

***Fülle das Canvas unbedingt gemeinsam mit dem Kunden aus.*** Der eigentliche Wert liegt nicht im fertigen Dokument, sondern in der Diskussion dorthin. Ihr stellt dabei fest, wo ihr euch einig seid und wo ihr unterschiedliche Vorstellungen habt. Genau so entsteht ein gemeinsames Verständnis.

Das Canvas zahlt sich über das gesamte Projekt aus:
* **Zum Projektstart** schafft es ein gemeinsames Verständnis mit dem Kunden.
* **Beim Onboarding** neuer Teammitglieder bekommen diese in wenigen Minuten einen Überblick.
* **Im späteren Verlauf** eignet es sich für Projektvorstellungen vor Unbeteiligten, z.B. vor dem Management oder anderen Abteilungen.

### Visualisiere die Systemlandschaft mit C4-Diagrammen
Ein weiteres wichtiges Mittel in unseren CPQ-Projekten sind Architekturdiagramme nach dem C4-Modell[^c4]. Sie ermöglichen einen schnellen Überblick über die Systemarchitektur. Das C4-Modell kennt vier Detailstufen. Wir verwenden davon nur die ersten beiden:

| Level | Bezeichnung | Was es zeigt | Zielgruppe |
|---|---|---|---|
| 1 | System Context | Welche Systeme sind überhaupt im Spiel und wie hängen sie zusammen? | Alle Projektbeteiligten, auch das Management |
| 2 | Container | Welche Module bzw. Komponenten der Systeme werden verwendet? | Vor allem Techniker:innen |

Gerade Level 1 eignet sich hervorragend, um die angebundenen Systeme kenntlich zu machen. In einem CPQ-Projekt sitzt das CPQ-System wie die Spinne im Netz: ERP, CRM, PIM, Webshop, Dokumentenmanagement. Mit einem Bild wird allen Beteiligten auf einen Blick klar, wie viele Schnittstellen und damit auch Ansprechpartner:innen und Abhängigkeiten im Projekt stecken.

<!-- TODO: Beispielhaftes C4-Systemkontextdiagramm eines CPQ-Projekts einfügen -->

### Besprich die Risiken gemeinsam mit dem Kunden
Erstelle eine Risikoliste und besprich sie gemeinsam mit dem Kunden. Mein Tipp: Befülle die Liste vorab mit den Risiken, die du aus Erfahrung kennst. Du hast als Projektmanager:in in der Regel viel mehr Erfahrung mit dieser Art von Projekt als dein Kunde. Für ihn ist es oft das erste und einzige CPQ-Projekt.

Der Kunde wiederum weiß, wo es intern gerne mal hakt. Diese Themen kann er viel besser einschätzen als du, zum Beispiel:
* **Ressourcenengpässe**, weil wichtige Wissensträger:innen chronisch überlastet sind
* **Lange Zulieferungen** aus bestimmten Fachbereichen
* **Lange Bereitstellungszeiten**, z.B. wenn die IT-Abteilung Wochen braucht, um einen Server bereitzustellen

***Deine Erfahrung mit dem Projekttyp plus das Wissen des Kunden über seine Organisation ergeben eine realistische Risikoeinschätzung.*** Nebenbei signalisierst du dem Kunden, dass du die Fallstricke kennst. Das schafft Vertrauen.

### Räume Hürden frühzeitig aus dem Weg
Nichts ist frustrierender als ein motiviertes Team, das nicht loslegen kann, weil Zugänge fehlen. Richte deshalb die notwendigen Systeme ein oder lass sie einrichten, bevor das Team startet. Bei uns sind das typischerweise:
* **Jira** für die Aufgabenverwaltung
* **Confluence** für die Dokumentation
* **Git** für den Code
* **Microsoft Teams** für die Kommunikation und den Dateiaustausch mit dem Kunden

Kläre außerdem, welche Zugänge das Team auf Kundenseite benötigt, z.B. einen Zugang zum CRM oder zum SAP-System, um Schnittstellen zu testen.

Muss der Kunde auf seiner Seite Systeme einrichten, kommuniziere das so früh wie möglich. Das dauert in der Regel lange. Es muss klar sein, was genau zu tun ist, und am besten nimmst du den Kunden dabei an die Hand. Auch hier helfen Schaubilder, damit ihr die gleiche Sprache sprecht. Meistens werfen beide Seiten mit vielen Abkürzungen um sich und verstehen nur die Hälfte von dem, was die andere Partei sagt.

### Stelle einen Projektplan mit klaren Meilensteinen auf
Du brauchst einen Projektplan mit klaren Meilensteinen. Nur so hast du etwas, an dem du den Fortschritt messen kannst. Ist das Ziel noch haltbar oder muss es neu justiert werden?

***Ohne Plan kein Benchmark. Und ohne Benchmark fliegst du blind.***

Natürlich musst du den Plan immer wieder anpassen. Das ist nervig, aber immer noch besser, als nicht aussagefähig zu sein, wann ihr wirklich fertig seid. Ein Plan, der regelmäßig aktualisiert wird, ist außerdem das beste Frühwarnsystem, das du hast. Abweichungen fallen auf, solange noch Zeit ist, gegenzusteuern.

## Zusammenfassung und Fazit
Der Projektstart entscheidet maßgeblich darüber, ob dein Projekt erfolgreich wird. Renn nicht blind los, sondern nimm dir die Zeit, die Weichen richtig zu stellen:

1. **Studiere das Angebot** und benenne Unstimmigkeiten früh.
2. **Kläre die Ziele** qualitativ und quantitativ.
3. **Hol das gesamte Team ab** und manage die Erwartungen.
4. **Fülle das Project Canvas** gemeinsam mit dem Kunden aus.
5. **Visualisiere die Systemlandschaft** mit C4-Diagrammen.
6. **Besprich die Risiken** gemeinsam und bring deine Erfahrung ein.
7. **Räume Hürden aus dem Weg**, damit das Team direkt loslegen kann.
8. **Stelle einen Projektplan** mit klaren Meilensteinen auf.

Das klingt nach viel Aufwand, bevor die eigentliche Arbeit beginnt. Ist es auch. Aber jede Stunde, die du am Anfang investierst, sparst du dir später mehrfach, wenn Missverständnisse, falsche Erwartungen oder fehlende Zugänge das Projekt ausbremsen.

## Quellen
[^handelsblatt]: [Handelsblatt: Erfolgsfaktoren und Fallstricke von IT-Projekten](https://live.handelsblatt.com/erfolgsfaktoren-und-fallstricke-von-it-projekten/)
[^projektron]: [Projektron: Warum Projekte scheitern – 8 häufige Gründe, 8 Lösungen](https://www.projektron.de/blog/detailseite/warum-projekte-scheitern-3867/)
[^canvas]: [Wikipedia: Project Canvas](https://de.wikipedia.org/wiki/Project_Canvas)
[^c4]: [Simon Brown: The C4 model for visualising software architecture](https://c4model.com/)
