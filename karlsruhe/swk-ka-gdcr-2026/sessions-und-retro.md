# Testliste

## Beschreibung

Bevor angefangen wird zu Kodieren, soll eine möglichst ausführliche Testliste (auf Papier oder in einer Textdatei) erstellt werden, damit man die Aufgabe besser versteht.
Interessant zu beobachten ist hinter her inwiefern die Liste umgesetzt wurde und ob die Pairs sie angepasst haben.

## Retro

Die Pairs haben das Constraint unterschiedlich umgesetzt: Manche notierten nur eine kurze Beschreibung des Testfalls (Name und eventuell kurze Erläuterung), andere fügten auch Beispiele hinzu oder formulierten den Testcode sogar schon aus.
Da hätten wir als Facilitators klarer abgrenzen können was die Testliste genau darstellen soll und wie sie z. B. bei Test-Driven Development (TDD) Anwendung finden kann.

Die Pairs haben beobachtet, dass man sehr viele Fehlerfälle in die Liste aufnehmen kann (ungültige Eingaben, Erreichen der Grenzen, ...).

Die Liste hat bei der Kommunikation im Pair geholfen, da man besser auf den Punkt bringen konnte, was man manchen möchte (und was nicht).
Gegenüber dem ausformulierten Testcode fanden manche die Liste übersichtlicher, da man ohne technische Details die Fachlichkeit formulieren konnte.

In den Pairs gab es unterschiedliche Blickwinkel auf die Aufgabe und die Herangehensweise, was im Team auf der Arbeit häufiger nicht der Fall ist, da alle in ähnlichen Mustern denken.

Die Pairs haben unterschiedliche API-Oberflächen für die Tests verwendet. Bei manchen waren es eher Akzeptanztests (bzw. Ende-zu-Ende-Tests), bei anderen eher Komponententest.

In der Runde gab es noch die Diskussion, ob die Sprache, die man für die Implementierung verwenden wollte, sich auf die Art der Testliste ausgewirkt hat. Eine These war, dass funktionale Sprache wie Lisp zu einer formaleren Notation führen könnten, die man direkt in den Lisp-Testcode übernehmen kann.

# Startup-Mode


## Beschreibung

Für diese Session wurden die Four Rules of Simple Design bzw. die Forderung, dass man automatisierte Tests vorweisen muss, aufgeweicht:
Es ging darum wie in einem Startup in der ersten Hälfte der Session so schnell wie möglich ein vorzeigbares Produkt ("Time-To-Market") zu haben, technische Schulden können in Kauf genommen werden. In der zweiten Hälfte der 45 Minuten sollte dann aufgeräumt werden.
Was die Pairs nicht wussten: zum Beginn der zweiten Hälfte wurden sie durchrotiert ("Split-Brain").

## Retro

Die Pairs fühlten sich sehr produktiv, da sie schnell etwas umgesetzt hatten, merkten aber auch, dass die Bugs und hässlichen Code produziert hatten.
Für Prototypen könnten sich mehrere Teilnehmende diese Herangehenweise gut vorstellen.

Nach dem Durchrotieren in der zweiten Hälfte viel es schwer in den Code reinzukommen. Für die mit der Codebasis verbliebene Person war es teilweise eine unangenehme Situation, da man sich für den Code schämte.

Automatisierte Tests wurden entweder gar nicht geschrieben oder eher auf Akzeptanztestebene. Manuell wurde per CLI getestet (bei einem Pair wurden diese manuellen Tests später als automatisierte Tests abgebildet).

Der Feature-Druck hat dazu geführt, dass viel voraus gedacht wurde ("Was müssen wir alles noch einbauen: Hindernisse, mehrere Rover, ...?"). In manchen Pairs hat man sich aber bewusst beschränkt um eben schnell ein auslieferbares Produkt zu haben. Es gab auch die Situation, dass eigentliche Features erst in der zweiten Hälfte der Session entstanden sind.

Für ein Pair war es eine überraschende Erfahrung, dass sie den Code nachträglich erfolgreich mit automatisieren Tests versehen konnten, obwohl vorher nur manuelle Tests gemacht wurden.

Eine Erkenntnis war, dass sowohl die Qualität des Produktivcodes als auch des Testcodes zumindest bei einigen Pairs gelitten hat im Vergleich zum "normalen" Vorgehen von Anfang an auf automatisierte Tests zu achten. Irritierenden war z. B., dass die nachträglich geschriebenen Tests sofort grün waren (und man erst durch manuelles Mutation Testing prüfen musste, ob der Test auch rot werden kann). Auch Flüchtigkeitsfehler sind teilweise erst sehr spät aufgefallen.
Ein Pair hat zum Beginn der zweiten Hälfte mehr oder weniger allen bestehenden Code weggeschmissen und von vorne angefangen. Man hätte einiges schon von Anfang an besser machen können.

Eine weitere Beobachtung war, dass beim nachträglichen Schreiben von automatisierte Tests, der ersten Tests viel mehr Zeit zum Aufbau der Infrastruktur (z. B. Builder, geteilte Setups, ...) aufgewendet werden musste, da dieser Code nicht natürlich mitgewachsen war.

# Evil LLM

# Beschreibung

Bei diesem Constraint übernahm jeweils eine Person die Rolles eines Menschen und die andere Person die eines LLMs (mit einem Rollentausch nach der Hälfte der Session).
Die Kommunikation (also Prompting und Rückmeldungen dazu) erfolgte über eine Textdatei. Den Code bearbeiten durfte nur das "LLM", lesen durften beide.
Dabei war die Aufgabe des "LLMs" sich möglichst streng an die Prompts zu halten, so dass die Rolle des Menschen gezwungen war die Prompts möglichst präzise zu formulieren.
Um Prompts der Art "Setze bitte die Mars-Rover-Kata um" auszuschließen, gibt es eine maximale Bearbeitungsdauer für einen Prompt ("Timeout") von 5 Minuten.

# Retro

Für die LLM-Rolle war die Session sehr entspannenden ("chillig"), da der "Mensch" oft sehr lange mit der Formulierung der Prompts beschäftigt war.
Dadurch wurde auch klar, dass man für eine präzise Formulierung der gewünschten Ergebnisse sehr viel Text schreiben muss.

Hinderlich war gerade bei diesem Constraint, wenn das "LLM" sich mit der IDE oder der Sprache nicht gut auskannte. Hier hätten wir als Facilitators besser darauf hinweisen sollen, dass man in diesem Fall auch direkt sich austauschen darf.

Ein Trick um weniger schreiben zu müssen, den einige Pairs angewendet haben, war das "LLM" auf einen Link mit der Beschreibung der Kata zu verweisen und dann in den Prompts nur noch auf die einzelnen fachlichen Aspekte Bezug zu nehmen.

Das maximale Bearbeitungsdauer eines Prompts wurde manchmal gerissen. Insgesamt konnten die Pairs die 5 Minuten aber gut einhalten.
Hier gab es auch eine kleines Schlupfloch: Als ersten Prompt etwas in der Art "Setze die Mars-Rover-Kata um" und sobald die maximale Bearbeitungsdauer erreicht war, einfach ein "Continue".

Der Gruppe ist aufgefallen, wie (gerade für die "Menschen") der Kontextwechsel auf bei so einer kleineren Aufgabe bzw. kurzen Wartezeit doch sehr ins Gewicht fällt und erstmal wieder eine gewisse Zeit fürs Reindenken erforderlich macht.
Außerdem viel auf, wie langsam die Kommunikation über geschriebenen Text war.

Ein Punkt der diskutiert wurde und insbesondere bei der Arbeit mit "echten" LLMs der Gruppe aufgefallen ist: LLMs leider nicht unter dem Schrott ("Slop") den sie produziert, die Menschen aber schon.

Manche "LLMs" haben erst nach expliziter Nachfrage Tests geschrieben bzw. TDD angewendet.

# Baby Steps

Die Pairs mussten ca. 2-3 mal einen Revert machen, da die Zeit angelaufen war. Selbst wenn man aber die Änderungen zurückrollen musste, war die Zeit nicht verschwendet, da man etwas gelernt hat.
Das Constraint hat auch die Wirkung, dass man gezwungen war Tests zu schreiben.

Probleme bereiteten u.a. unbekannte Tastatur-Layouts oder wenn man die Sprache oder IDE nicht kannte. Eine gute IDE, die z. B. automatische Refacotrings unterstützt, half auf der anderen Seite in der kurzen Zeit einen Schritt abzuschließen. Auch Kommandozeilen-Alias helfen dabei schneller voran zu kommen (z. B. für Git-Befehle).

Manche hat die Uhr bzw. die Zeitbeschränkung unter Stress gesetzt. Die Erfahrungen aus der Session wollen aber andere auch in die tägliche Arbeit mitnehmen und sich bewusster Timeboxen und konkrete Ziele setzen bevor sie mit einer Aufgabe (z. B. Bugsuche) beginnen.

Außerdem wurde das kleinteilige Arbeiten mit häufigen, kleinen und abgeschlossenen Commits als Impuls mitgenommen.

Als Erfahrung aus der Session wurde noch mitgenommen, dass eine Aufgabe zusammen im Pair zu lösen besser ist, als nur am Ende den Pull Request anzuschauen.

# Immutability

Dieses Constraint brachte viele in der Gruppe dazu mehr im funktionalem Stil zu arbeiten.

Die Gruppe sah Vorteile durch Immutability, u.a.

* waren Fehlerfälle einfach zu behandeln,
* kam man zu einer vollständigeren und sauberen Lösung und
* der Code war einfacher zu lesen.

Dabei ist aber anzumerken, dass manche den Code eher schlechter verständlich fanden, da man beim funktionalen Stil mehr darauf achten müsse, keine zu starke Verschatelung der Funktionsaufrufe zu erzeugen.

Es kam noch das Thema auf, dass Immutability (bzw. der funktionale Stil) zu Code führt, der (fast) nur aus Ausdrücken (Expressions) besteht und nicht aus Anweisungen (Statements), d.h. jede Zeile erzeugt einen Wert.

# Veranstaltung allgemein

Viele fanden die Veranstaltung bzw. Übungen in Form von Katas sehr wichtig um kompetent zu bleiben, gerade auch, wenn man durch die Nutzung von LLMs weniger selber Code schreibt.
Manche schlugen einen regelmäßigen Termin im eigenen Kalender vor, um regelmäßig ein Kata oder ähnliches durchzuführen.

Pairing wurde als wertvolle Technik genannt nicht nur für die eigentliche Erstellung von Code, sondern auch für die Erstellung und Ausarbeitung von Tickets oder E-Mails.

Die ersten Constrains (Testliste und Startup-Mode) kamen in ihrer Kombination gut an und für manche augenöffnend.

Bei der Testliste kamen manche gar nicht zum Kodieren, da sie die ganzen 45 Minuten mit dem Erstellen der Liste beschäftigt waren. Da hätten wir als Facilitators eine klare zeitliche Aufteilung vorgeben sollen.
Für Startup-Mode wurde vorgeschlagen, dass man die beiden Teile auf zwei Sessions aufteilt, damit mehr Zeit bleibt.
