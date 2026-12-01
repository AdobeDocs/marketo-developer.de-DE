---
title: Marketo Engage MCP-Vorgänge und Eingabeaufforderungsbeispiele
description: Erfahren Sie, wie Sie mit einem KI-Assistenten Marketo Engage MCP-Tools kennenlernen und Eingabeaufforderungsbeispiele für Programme, Kampagnen, Zielgruppen, Formulare und Marketing-Berichte anpassen können.
autotag-review: '2026-06-02T13:31:42.084Z'
TQID: 'https://experienceleague.adobe.com/qvrWbHOCsCCHctduNDxMhkE8JAKxZk8FCYfKvzxfcYA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: e8c0d5ecda58ff6636cd630f50fc88aa1276f119
workflow-type: tm+mt
source-wordcount: '2242'
ht-degree: 0%
---

# [!DNL Marketo Engage] MCP-Vorgänge und Eingabeaufforderungsbeispiele

Entdecken Sie [!DNL Marketo Engage] MCP-Vorgänge und passen Sie diese Eingabeaufforderungen an Ihre Instanz an.

Informationen zum Setup finden Sie unter [MCP-Server](mcp-server.md).

## Verfügbare Vorgänge entdecken {#supported-operations}

Bitten Sie Ihren verbundenen Assistenten, die aktuellen Tools kennenzulernen:

* „Verwenden Sie das Tool Marketo MCP `list_tool_categories`, um die verfügbaren Vorgangskategorien aufzulisten.“
* „Verwenden Sie das Marketo MCP `search_tools`-Tool, um Vorgänge zum Verwalten von Smart-Kampagnen zu finden.“

Ersetzen Sie die zweite Aufgabe nach Bedarf. Wenn keine Erkennungs-Tools verfügbar sind, bitten Sie den Assistenten, seine [!DNL Marketo] MCP-Tools aufzulisten.

Die Ergebnisse hängen von Ihren Berechtigungen, Instanzfunktionen und Client-Einschränkungen ab. Sie sind keine vollständige REST-API-Referenz.

Für Verbindungen, die [!DNL Marketo] Client-Anmeldeinformationen verwenden, werden die folgenden Funktionen nicht unterstützt:

* SMS-Tools
* Push-Benachrichtigungs-Tools
* In-App-Nachrichten- und In-App-Programm-Tools
* Planen von Smart-Kampagnen mit `schedule_smart_campaign`
* User Management-Tools

Der unterstützte Vorgang `schedule_campaign` plant Batch-Kampagnen in Programmen, nicht in Trigger-Kampagnen. Änderungen können eine Bestätigung und zusätzliche Berechtigungen erfordern.

## Beispiele für Eingabeaufforderungen verwenden

Ersetzen Sie in Klammern eingeschlossene Platzhalter durch Ihre Werte. Schließen Sie für Analytics die relevanten [Berichtsdefinitionen](#reporting-definitions-and-limits) ein. Die Verfügbarkeit der Tools variiert.

Jede Aufgabe mit dieser freigegebenen Anweisung starten:

„Verwenden von Marketo MCP. Entdecken Sie die erforderlichen Tools und Schemata, lösen Sie Namen zu IDs auf und fragen Sie nach mehrdeutigen Übereinstimmungen. Änderungen anzeigen und auf Genehmigung warten, dann gespeicherte Einstellungen zurücklesen. Eine separate Autorisierung ist erforderlich, um Assets zu aktivieren, zu genehmigen, Daten zu planen, zu senden oder extern freizugeben. Melden Sie Fehler und nicht unterstützte Aktionen, ohne eine andere Aktion zu ersetzen.“

* Testen Sie nach Möglichkeit in einem Testarbeitsbereich. Eingabeaufforderungen ersetzen weder Berechtigungen noch die Genehmigungssteuerelemente des Clients.
* Überprüfen Sie Objekttypen und IDs. IDs für verschiedene Objekttypen sind nicht austauschbar.
* Schreibgeschützte Berichte beibehalten. Rufen Sie alle Seiten ab, deduplizieren Sie sie anhand stabiler IDs und legen Sie unvollständige Ergebnisse offen.
* Nur erforderliche Felder anfordern. Lead-Exporte an genehmigten Speicherorten belassen und Aggregate standardmäßig freigeben.
* Für Dateien und Dashboards sind separate Tools sowie CRM- und [!DNL Slack]-Integrationen erforderlich.

## Beispiele nach Rolle auffordern {#prompt-examples}

Wählen Sie eine Aufgabe aus und stellen Sie der freigegebenen Anweisung voran.

| Persona | Beispiele für Prompts |
| ------- | --------------- |
| Marketing-Benutzer | [Webinar-Programm erstellen](#create-a-webinar-program)<br>[Interaktive Zielgruppe aufbauen](#build-an-engaged-audience)<br>[Bericht zur Lead-Akquise](#report-on-lead-acquisition)<br>[E-Mail-Leistung vergleichen](#compare-email-performance)<br>[Lead-Journey untersuchen](#investigate-a-lead-journey) |
| Administrator | [Regionales Programm klonen](#clone-a-regional-program)<br>[Kampagnenmetadaten aktualisieren](#update-campaign-metadata)<br>[Eine Zielgruppe zur erneuten Interaktion prüfen](#audit-a-re-engagement-audience)<br>[Lead-Journey untersuchen](#investigate-a-lead-journey) |
| Entwickler | [Warteschritt für Kampagne ändern](#change-a-campaign-wait-step)<br>[Bericht über Lead-Akquise](#report-on-lead-acquisition)<br>[Formularrevision vorbereiten](#prepare-a-form-revision) |

### Erstellen eines Webinar-Programms

„Bereiten Sie ein Webinar-Programm mit dem Namen [Programmname] im [übergeordneten Marketing-Ordner] innerhalb von [Workspace] für [Datum und Uhrzeit des Webinars vor, einschließlich Zeitzone].

1. Überprüfen Sie unterstützte Typen, Kanäle und erforderliche Tags. Verwenden Sie Event oder EventWithWebinar nur mit einem kompatiblen Kanal und einer kompatiblen Integration.
1. Überprüfen, ob das übergeordnete Element `folderType='Marketing Folder'`, `isSystem=false` und ein übergeordnetes Element ungleich null enthält. Auf doppelte Programmnamen prüfen.
1. Programmeinstellungen und Tags für [Region], [Produkt] und [Inhaber] vorschlagen. Erstellen Sie nach der Genehmigung die Shell und geben Sie ihre ID, die gespeicherten Einstellungen und die URL zurück, sofern verfügbar.
1. Listen Sie die verbleibenden Setup- und Qualitätsprüfungen auf. Beschreiben Sie die Shell nicht als konfiguriertes Webinar.“

### Klonen eines regionalen Programms

„Bereiten Sie eine regionale Kopie von [Vorlagenprogramm] als [neuen Programmnamen] im [Zielordner], [Arbeitsbereich] vor.

1. Überprüfen Sie die Quell- und untergeordneten Assets, einschließlich Token. Überprüfen Sie gültige Kanäle, erforderliche Tags und Zielduplikate.
1. Tags vorschlagen für [Region], [Produkt] und [Inhaber]. Markieren Sie geerbte Links und Absenderdetails sowie aktive oder geplante Kampagnen.
1. Nach der Genehmigung einmal klonen. Überprüfen Sie das Ziel, bevor Sie unsichere Ergebnisse erneut versuchen. Erstellen Sie [Token-Namen, -Wert und -Typ] nur, wenn abwesend. Gehen Sie nicht davon aus, dass `create_token` Token aktualisiert.
1. Gibt die Programm-ID, den Asset-Bestand und die verbleibenden regionalen Änderungen zurück. Überprüfen der geerbten Kampagnenstatus. Starten Sie nicht.“

### Kampagnenmetadaten aktualisieren

„Überprüfen Sie [den Namen oder die ID] der Kampagne in [Workspace], einschließlich des übergeordneten Programms, der kampagneneigenen Smart List mit konfigurierten Regeln, des Flusses und geplanten Ausführungen.

1. Name des Vorschlags [neuer Name], Beschreibung [neue Beschreibung] und `dedupByEmail` [true oder false]. Erklären Sie, wie sich die Deduplizierung auf die Freigabe von Datensätzen in einer E-Mail auswirkt.
1. Aktualisieren Sie nach der Genehmigung nur die Metadaten. Bewahren Sie die Zielgruppe und den Fluss auf und überprüfen Sie gespeicherte Werte.
1. Bewerten Sie einen separaten Durchlauf am [Datum, zur Uhrzeit und in der Zeitzone] nur für eine Batch-Kampagne in einem Programm. Prüfen Sie die Zielgruppeneignung, die Bereitschaft des Assets und doppelte Ausführungen. Gibt die qualifizierte Anzahl, Blocker, vorhandene Zeitpläne und die vorgeschlagene UTC-Zeit zurück.
1. Separate Planungsgenehmigung erforderlich und gespeicherte Ausführung überprüfen. Die Batch-Planung gilt nicht für Trigger-Kampagnen.“

### Ändern des Warteschritts einer Kampagne

„Ändern Sie nur die Standardauswahl von [Schritt warten oder Position] in Kampagne [Kampagnen-ID], [Arbeitsbereich], in [Dauer und Einheit].

1. Identifizieren Sie den Schritt und die IDs der Standardauswahl. Überprüfen Sie unterstützte Einstellungen und Dauerbeschränkungen. Verwenden Sie Einschränkungs-IDs auf Typebene, keine Instanzattribut-IDs und die erforderliche Wertekodierung.
1. Differenz anzeigen. Falls aktiv oder geplant, vereinbaren Sie zunächst einen Wartungsansatz. Gehen Sie nicht davon aus, dass die Deaktivierung unterstützt wird oder dass dadurch bereits wartende Personen neu geplant werden.
1. Aktualisieren Sie nach der Genehmigung die Standardauswahl und überprüfen Sie deren Dauer und Einheit. Bestätigen Sie, dass Verzweigungen, Bedingungen und andere Schritte unverändert bleiben.“

### Interaktive Zielgruppe aufbauen

„Bereiten Sie die Smart-Liste [Listenname] im [übergeordneten Ordner oder Programm], [Arbeitsbereich], für vermarktbare Personen in [Land oder Region] vor, die in den 90 Tagen bis zum [Datum und Uhrzeit einschließlich Zeitzone] auf einen Link in [Produkt-E-Mail-IDs] geklickt oder [Produktformular-IDs] ausgefüllt haben.

1. Filter und Asset-IDs auflösen. Wenden Sie die [Einverständnisrichtlinie oder das Feld] an. Eine E-Mail-Adresse allein stellt kein Einverständnis her.
1. Vorschlagen von Eignungsregeln mit abgemeldeten, ausgesetzten und ungültigen E-Mail-Unterdrückungen. Berechtigung `AND` verwenden (E-Mail-Klick `OR` Formular ausfüllen). Null-Handhabung definieren.
1. Konfigurieren Sie nach der Genehmigung alle Regeln und benutzerdefinierten Logiken mit dem exakten UTC-Fenster und ersetzen Sie dabei die standardmäßigen Datumsbeschränkungen.
1. Überprüfen Sie gespeicherte Regeln und Daten, bevor Sie die qualifizierte Zählung zurückgeben. Verwenden Sie keine leere oder nicht verifizierte Liste als Zielgruppe.“

### Audit einer Audience zur erneuten Interaktion

„Audit der Smart List [Smart List ID] in [Workspace] für berechtigte Personen in [Region], die vor dem 90-Tage-Fenster erstellt wurden, das um [ endet, einschließlich Zeitzone], und die während dieses Fensters weder auf eine Marketing-E-Mail geklickt noch ein Marketing-Formular ausgefüllt haben.

1. Überprüfen Sie Regeln, Daten und Abhängigkeiten. Vergleich von Einverständnis und Unterdrückungen mit [Einverständnisrichtlinie]. Offenlegung unbekannter Verbraucher.
1. Vorschlagslogik: geeignete `AND`, die erstellt wurden, bevor das Fenster `AND NOT` in das Fenster `AND NOT` geklickt und ein Formular im Fenster ausgefüllt wurde. Dies schließt andere Interaktionen nicht aus.
1. Bewahren Sie nicht verwandte Kriterien auf. Fragen Sie bei freigegebenen oder Live-Listen nach, ob Sie ein [genehmigtes Ziel] klonen oder an Ort und Stelle bearbeiten möchten.
1. Wenden Sie nach der Genehmigung Änderungen an, überprüfen Sie die Einstellungen und vergleichen Sie die Zahlen. Nicht aufgelöste Abhängigkeiten melden. Verdrahten Sie keine Kampagnen neu und senden Sie keine Nachrichten.“

### Bericht zur Lead-Akquise

„Erstellen Sie einen schreibgeschützten Lead-Akquise- und Interaktionsbericht für [Arbeitsbereich oder Umfang] über die 90 Tage, die am [ enden, einschließlich Zeitzone]. Verwenden Sie die Zeitzone [der Berichterstellung] für wöchentliche Gruppen.

1. Bestätigen Sie Felder, Aktivitätstypen und den Umfang. Melden Sie nicht unterstützte Bereichsbeschränkungen, anstatt nicht verwandte Daten einzubeziehen.
1. Extrahieren Sie Leads nach Erstellungszeit in Blöcken von maximal 31 Tagen. Aufträge in die Warteschlange stellen und mit begrenztem Backoff abfragen und dann Dateien abrufen. Nach Lead-ID deduplizieren und UTC-Fenster erzwingen.
1. Wöchentliche Akquise und [Quell-, Regions- oder Produktfeldgruppen] anzeigen. Schließen Sie fehlende Feldraten und die aktuelle Qualifizierung mithilfe der [Qualifizierungsdefinition] ein.
1. Abrufen von Aktivitäten zum Klicken auf Kohorten und Ausfüllen von Formularen. Trennen Sie die Anzahl der Ereignisse von Einzelpersonen und berechnen Sie den engagierten Anteil. Generalisieren Sie nicht für die gesamte Datenbank.
1. Gibt Tabellen, Feldzuordnungen, Abdeckung und drei Ergebnisse zurück. CSV einfügen, wenn Dateiwerkzeuge verfügbar sind.“

### E-Mail-Leistung vergleichen

„Analysieren Sie den [E-Mail- oder Programmumfang] in den 90 Tagen, die am [Datum und Uhrzeit einschließlich Zeitzone] enden, mit wöchentlichen Trends in der [Reporting-Zeitzone]. Ändern Sie keine Assets oder Lead-Datensätze.

1. Auflösen von E-Mail-IDs und Aktivitätstypen. Rufen Sie alle Seiten für Sendungen, Sendungen, Öffnungen, Klicks, Bounces und Abmeldungen innerhalb des UTC-Fensters und des Asset-Bereichs ab.
1. Anzahl der Ereignisse und verschiedene Personen nach E-Mail melden. Trennen Sie Rohöffner und -klicker von den unten definierten Empfänger-Kohorten-Raten.
1. E-Mails mit der [Mindestanzahl an zugestellten Nachrichten] in die Rangfolge bringen. E-Mail- und Wochentabellen, eine CSV-Datei (falls verfügbar) und drei Empfehlungen zurückgeben.
1. Angabe von Tracking- und Attributionsbeschränkungen. Filtern Sie Bots oder einzelne Attribute, die nur mit zuverlässigen Feldern gesendet werden. Fordern Sie keine Parität mit dem nativen E-Mail-Leistungsbericht an.“

### Untersuchen einer Lead-Journey

„Erstellen Sie eine schreibgeschützte 90-Tage-Interaktionsübersicht für [Lead-E-Mail oder Lead-ID], die am [ endet, einschließlich Zeitzone], optional beschränkt auf den [Programmbereich].

1. Lösen Sie die Lead-ID und die verfügbaren Aktivitätstypen auf. Fragen Sie, welche Person überprüft werden soll, ob die E-Mail mehreren IDs entspricht.
1. Aufgezeichnete Interaktionen abrufen, einschließlich Programm- und Listenaktivität. Nur Lebenszyklus- oder Bewertungsänderungen einschließen, sofern verfügbar.
1. Erstellen Sie eine Zeitleiste in der Zeitzone [der Berichterstellung] und lösen Sie Asset-IDs auf. Zahlen und die erste und letzte beobachtete Interaktion mit relevanten aktuellen Feldern zusammenfassen.
1. Aufgezeichnete Historie vom aktuellen Status unterscheiden und Lücken offenlegen. Gibt eine Zusammenfassung und eine Zeitleisten-CSV zurück, falls verfügbar. Lassen Sie nicht verwandte personenbezogene Daten weg. Registrieren Sie sich nicht, bewerten Sie nicht und kontaktieren Sie den Lead nicht.“

### Vorbereiten einer Formularrevision

„Bereiten Sie eine überarbeitete Kopie von [Quellformularname oder ID] als [neuen Formularnamen] im [Zielordner oder -programm], [Arbeitsbereich] vor, ohne sie zu veröffentlichen.

1. Überprüfen Sie Einstellungen und Abhängigkeiten. Beheben Sie die Felder E-Mail- und Unternehmens-API auf und überprüfen Sie sie auf Zielduplikate.
1. Schlagen Sie die erforderlichen E-Mail-, optionalen Unternehmens- und Beschriftungen über den Eingaben mit [datenschutzgenehmigten Beschriftungen und Hilfetext] vor. Alle anderen Einstellungen, einschließlich Einverständnis und Dankverhalten, beibehalten.
1. Nach der Genehmigung klonen und übernehmen Sie die vereinbarten Änderungen. Vergleichen Sie die Quelle und geben Sie die Formular-ID, die URL (falls verfügbar) und etwaige Überprüfungslücken zurück.
1. Listen Sie manuelle Übermittlungsprüfungen für Feldüberprüfung, Besucherstatus und Einverständnis auf. Binden Sie ausgeblendete Werte und die Dankesnavigation ein. Veröffentlichung und Einbettungs-Ersatz ausstehend lassen; Konfigurationslesevorgänge überprüfen keine Übermittlungen.“

## Weitere Workflow-Beispiele

Verwenden Sie diese Eingabeaufforderungen zusammen mit der freigegebenen Anweisung.

| Aufgabe | Prompt-Beispiel |
| ---- | -------------- |
| Instanz überprüfen | „Fassen Sie in [Workspace] die verfügbaren Ordner, Programmtypen, Kanäle und Tags zusammen, die für [Marketing-Aufgaben] relevant sind. Ändern Sie keine Daten.“ |
| Erstellen eines Programms und einer Kampagne | „Programm [Programmname] mit [Programmtyp und Kanal] in [Arbeitsbereich und Ordner] vorschlagen und darin intelligente Kampagne [Kampagnenname] enthalten. Erfahren Sie, wie Sie die Kampagne als ausführbar konfigurieren und [Smart List Name oder ID] referenzieren. Unterstützte Schritte und Blocker anzeigen und auf Genehmigung warten. Führen Sie sie nicht aus und planen Sie sie nicht.“ |
| Aktualisieren von freigegebenen Smart-Listen | „Finden Sie die von [Programmen] verwendeten Smart Lists und schlagen Sie vor, [Filter] hinzuzufügen. Bekannte Verbraucher und Discovery-Lücken melden. Alle Regeln und Logiken anzeigen und Klone für freigegebene Live-Listen vorschlagen. Warten Sie auf die Genehmigung, bevor Sie Änderungen vornehmen.“ |
| Verschieben einer statischen Liste | „Überprüfen Sie im Standard-Workspace die statische Liste NA Marketing Directors im NA Nurture-Programm unter „Active Marketing Programme“. Schlagen Sie vor, es in das US Nurture Program zu übernehmen. Überprüfen Sie Abhängigkeiten und Zielkonflikte, stellen Sie sicher, dass ein Verschiebevorgang vorhanden ist, und warten Sie auf die Genehmigung. Kopieren oder Löschen nicht ersetzen.“ |
| Statische Liste importieren | „Überprüfen Sie die angehängte Datei zum Import in die statische Liste NA Marketing Directors im US Nurture Program, Default Workspace. Vorschlagen von Feldzuordnungen, Handhabung von Duplikaten, Erstellung erforderlicher Listen und Aktualisierung der Mitgliedschaft. Vor dem Import auf Genehmigung warten. Wenn Datei-Upload oder -Import nicht verfügbar ist, melden Sie die manuellen Schritte.“ |
| Erstellen eines Formulars | „Schlagen Sie ein Formular mit dem Namen „Invite Tech Leads in NA Nurture Program“ unter „Active Marketing Programme“ vor. Feld-API-Namen für Vornamen, Nachnamen, Firma, E-Mail-Adresse und Auftragstitel auflösen. Pflichtfelder und Einverständnisanforderungen mit mir bestätigen. Warten Sie vor der Erstellung auf die Genehmigung und lassen Sie das Formular unveröffentlicht.“ |
| CRM-Ergebnisse vergleichen | „Vergleichen Sie [Programme] mithilfe genehmigter Marketo- und CRM-Verbindungen nach [Leistungsmetrik und Datumsfenster]. Schlagen Sie Join-Schlüssel vor und erklären Sie die Attributionsbeschränkungen. Aggregierte Konversionsergebnisse und nicht übereinstimmende Datensätze melden. Behaupten Sie nicht, dass eine Marketing-Interaktion einen Verkauf verursacht hat.“ |
| Lead-Übergabe vorbereiten | „Finden Sie Leads im [genehmigten Bereich] mit Scores über [Schwellenwert], die vor mehr als [Alter in Tagen] erstellt wurden. Nur [genehmigte Felder] und eine Zusammenfassung der Abdeckung zurückgeben. Wenn genehmigte Dateien und Slack-Tools verbunden sind, eine Tabelle am [genehmigten Speicherort] und einen Nachrichtenentwurf für [Empfänger oder Kanal] vorbereiten. Überprüfen Sie die Empfängerin bzw. den Empfänger und warten Sie vor der Freigabe auf eine separate Genehmigung.“ |

## Berichtsdefinitionen und -beschränkungen

Schließen Sie diese Definitionen in Analytics-Anfragen ein.

### Zeitfenster und Abdeckung

Ein 90-Tage-Fenster beträgt 90 mal 24 Stunden, nicht drei Kalendermonate. Beginn einschließen und Ende ausschließen. UTC-Grenzen und die Zeitzone der wöchentlichen Gruppierung melden.

`createdAt` für die Akquise verwenden; `updatedAt` misst die Änderung, nicht die Interaktion. Lead-Extrakte sind keine Aktivitätsexporte.

Überprüfen Sie die Abrufbeschränkungen, rufen Sie alle Seiten ab und deduplizieren Sie sie nach Aktivitäts-ID. Melden Sie die tatsächliche Abdeckung und den Umfang mit fehlenden Feldern und Abrufbeschränkungen. Unvollständige Ergebnisse als teilweise kennzeichnen.

### E-Mail-Metriken

Messen Sie eindeutige Personen pro E-Mail innerhalb des Fensters, nicht einzelne Sendungen:

* **Gesendete Empfänger:** Unterschiedliche Lead-IDs mit einem In-Window-Versand für die E-Mail.
* **Zugestellte Empfänger:** Gesendete Empfänger, die auch einen Versand innerhalb des Fensters für diese E-Mail haben.
* **Öffner:** Zugestellte Empfänger mit einem für diese E-Mail geöffneten In-Window-Fenster.
* **Klicker:** Zugestellte Empfänger mit einem Klick im Fenster für diese E-Mail.

| Metrik | Definition |
| ------ | ---------- |
| Beobachtete eindeutige Versandrate | Zugestellte Empfänger geteilt durch die gesendeten Empfänger, ausgedrückt als Prozentsatz. |
| Rate der Einzelöffnungen | Öffnungen geteilt durch die zugestellten Empfänger, ausgedrückt als Prozentsatz. |
| Rate der Einzelklicks | Klicker geteilt durch die zugestellten Empfänger, ausgedrückt als Prozentsatz. |
| Rate von Einzelklicks bis zum Öffnen | Personen sowohl in der Öffnungs- als auch in der Klickergruppe, geteilt durch Öffner, ausgedrückt als Prozentsatz. |

K. A. für Nulllenner verwenden. Einschließen von eindeutigen Rohzählungen und Ereigniszählungen. Schätzen Sie keine Sendungen, indem Sie Bounces von den Sendungen abziehen.

Melden Sie nicht übereinstimmende Ereignisse und die Abschaltung der Antwort. Sendungen und Antworten können auf verschiedene Seiten des Fensters fallen. Offenlegung fehlender Sendungen und Tracking-Beschränkungen von Proxys, Scannern oder wiederholten Sendungen.

### Aktueller Status und Verlauf

Aktuelle Felder und die Anzahl der Smart-Listen geben keinen früheren Status an. Verwendet gespeicherte Aktivitäten für den Verlauf. Bei Ereignissen der statischen Liste wird kein Mitgliedschaftsverlauf für die Smart-Liste erstellt, und fehlende Ereignisse beweisen nicht, dass eine Interaktion nie stattgefunden hat.

Informationen zum Umgang mit Daten mit der KI [!DNL Marketo] und dem MCP-Server [!DNL Marketo Engage] finden Sie unter [Dateninformationen](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/marketo-ai/data-information).