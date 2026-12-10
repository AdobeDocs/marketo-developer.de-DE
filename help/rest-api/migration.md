---
title: Lead-API-Aktualisierungen abrufen
feature: REST API
description: Erfahren Sie mehr über Änderungen an den Beschränkungen für die Endpunkte „Lead-Aktivitäten abrufen“ und „Lead-Änderungen abrufen“.
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 1a6d5aff62b04dfa1d720d19babd534d327875e7
workflow-type: tm+mt
source-wordcount: '311'
ht-degree: 0%
---
# Lead-API-Aktualisierungen abrufen

Ab dem 15.03.2027 schlagen Aufrufe der [Lead-Aktivitäten abrufen](https://developer.adobe.com/marketo-apis/api/mapi#operation/getLeadActivitiesUsingGET) oder [Lead-Änderungen abrufen](https://developer.adobe.com/marketo-apis/api/mapi#operation/getLeadChangesUsingGET)-Endpunkte, die den Parameter `listId` enthalten, fehl, wenn die Ziellisten 10.000 oder mehr Leads enthalten. Die Endpunkte geben einen 1003-Fehler-Code zurück, der angibt, dass die statische Zielliste zu viele Datensätze enthält.

Diese Änderung würde sich auf einen oder mehrere aktuelle API-Aufrufe auswirken. Um Service-Unterbrechungen zu vermeiden, müssen Sie die Integration Ihrer Programme mit Marketo möglicherweise bis zum 15.03.2027 aktualisieren.

Diese Abfragen erstellen oft Suchvorgänge, die keine potenziellen Ergebnisse aufweisen, oder eine Zeitüberschreitung, bevor Ergebnisse gefunden werden. Durch die Begrenzung der eingestellten Größe wird die Reaktionsfähigkeit der Abfrage verbessert und Suchvorgänge können zeitnah abgeschlossen werden.

## Wie kann ich feststellen, ob ich betroffen bin?

Diese Änderung betrifft nur eine geringe Anzahl von Marketo Engage-Instanzen. Administratoren betroffener Abonnements erhalten eine Benachrichtigung im Programm, bevor die Änderung angewendet wird.

## Was muss ich tun?

Geben Sie dieses Dokument für die Personen oder das Team frei, die für Ihre Marketo Engage-Integrationen verantwortlich sind.

Verwenden Sie je nach Anwendungsfall eine der folgenden Migrationsoptionen:

* Begrenzen Sie statische Listen, die für die Aktivitätsextraktion verwendet werden, auf 10.000 Mitglieder. Teilen Sie bestehende Listen in kleinere Listen auf, um dieselbe Zielgruppe weiterhin für Aktivitäten abzurufen.
* Extrahieren von Aktivitäten oder Datenwertänderungen mithilfe von Massenaktivitäten oder Extrahieren von Datenströmen. Die Ergebnisse mit [getLeadByListId](https://developer.adobe.com/marketo-apis/api/mapi#operation/getLeadsByListIdUsingGET_1) oder [Massen-Lead-Extraktion](https://experienceleague.adobe.com/en/docs/marketo-developer/marketo/rest/bulk-extract/bulk-lead-extract) zu einer statischen Liste verbinden.

## Was passiert, wenn ich nichts tue?

Ihre API-Integrationen werden möglicherweise durch nicht behandelte Fehler unterbrochen, wenn Aktivitäten aus statischen Listen mit einer großen Anzahl von Mitgliedern abgefragt werden.
