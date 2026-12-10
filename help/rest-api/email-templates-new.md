---
title: E-Mail-Vorlagen
feature: REST API
description: Verwenden Sie die Marketo Asset REST-API, um E-Mail-Vorlagen abzurufen, ihren Inhalt und den Genehmigungsstatus zu verwalten und Abhängigkeiten zu überprüfen.
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# E-Mail-Vorlagen

E-Mail-Vorlagen definieren die Struktur und das wiederverwendbare Layout, die beim Erstellen von E-Mails verwendet werden.

Das vollständige API-Schema finden Sie in der [Endpunkt-Referenz für E-Mail-Vorlagen](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)).

Mit dem neuen E-Mail-Designer erstellte E-Mail-Vorlagen werden in Antworten der E-Mail-Vorlagen-Endpunkte der Version 1 angezeigt, z. B. [E-Mail-Vorlagen abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`). Einige Felder sind null oder unvollständig. Verwenden Sie die Endpunkte in diesem Artikel, um vollständige Asset-Details zu erhalten. Um E-Mail-Vorlagen aufzulisten, verwenden Sie den [Filter-Endpunkt](#filter) (`GET /rest/asset/v2/emailtemplate/filter`).

Ihr Asset `id` (z. B. `699d693f27db741b95231274`) identifiziert E-Mail-Vorlagen. Verwenden Sie diese ID im Pfad und in den folgenden Feldern:

* `contentId`
* `assetId`
* `assetIds`

Die Marketo-ID der Vorlage wird in `externalId` zurückgegeben.

## Anfrage-Header

Um Anfragen zu authentifizieren, senden Sie ein Zugriffstoken in der Kopfzeile `Authorization`. Siehe [Authentifizierung](authentication.md) für Details. Für Anfragen ist außerdem die Kopfzeile `x-app-type` erforderlich, die auf `marketo` gesetzt ist:

E-Mail-Vorlagen werden durch ihr Asset `id` identifiziert (z. B. `699d693f27db741b95231274`). Verwenden Sie diese ID im Pfad und in den folgenden Feldern:

* `contentId`
* `assetId`
* `assetIds`

Die Marketo-ID der Vorlage wird in `externalId` zurückgegeben.

## Anfrage-Header {#access}

Um Anfragen zu authentifizieren, senden Sie ein Zugriffstoken in der Kopfzeile `Authorization`. Siehe [Authentifizierung](authentication.md) für Details. Für Anfragen ist außerdem die Kopfzeile `x-app-type` erforderlich, die auf `marketo` gesetzt ist:

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## Berechtigungen

Benutzer, die nur über eine API verfügen, überprüfen die Berechtigungen pro Arbeitsbereich. Die API-Rolle muss die Berechtigung in dem Arbeitsbereich gewähren, der das Asset enthält.

| Endpunkt | Erforderliche Berechtigung |
| --- | --- |
| [E-Mail-Vorlage nach ID abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | Schreibgeschütztes Assets oder Assets mit Lese-/Schreibzugriff im Arbeitsbereich der Vorlage |
| [Massen-E-Mail-Vorlagen abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | Schreibgeschütztes Assets oder Assets mit Lese-/Schreibzugriff im Arbeitsbereich jeder Vorlage |
| [E-Mail-Vorlagen auflisten](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | Schreibgeschützter Assets oder Assets mit Lese-/Schreibzugriff im angeforderten Arbeitsbereich (oder im Arbeitsbereich von `folderId`) |
| [E-Mail-Vorlage erstellen](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff im Zielarbeitsbereich |
| [E-Mail-Vorlage aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich der Vorlage |
| [E-Mail-Vorlage klonen](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff sowohl im Arbeitsbereich der Quellvorlage als auch im Zielarbeitsbereich |
| [Status der E-Mail-Vorlage aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich der Vorlage |
| [E-Mail-Vorlage löschen](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich der Vorlage |
| [E-Mail-Vorlagen mit Massenlöschung](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich jeder Vorlage |
| [E-Mail-Vorlage abrufen, die von](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) verwendet wird | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |
| [Massen-E-Mail-Vorlagen abrufen, die von](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate) verwendet werden | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |

Wenn eine Anfrage `workspaceId` zusammen mit einer `folderId` bereitstellt, muss die `workspaceId` mit dem Arbeitsbereich dieses Ordners übereinstimmen.

## Antworten

Erfolgreiche Antworten enthalten `success`, `requestId` und für die meisten Endpunkte eine `result`. Die meisten Endpunkte geben `result` als Array von [E-Mail-Vorlagenobjekten](#email-template-object) zurück. Der Filterendpunkt gibt stattdessen ein [Seitenobjekt](#filter) zurück, und die Löschendpunkte geben keine `result` zurück.

### E-Mail-Vorlagenobjekt

E-Mail-Vorlagenobjekte enthalten die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `id` | Zeichenfolge | Asset-ID der E-Mail-Vorlage. |
| `name` | Zeichenfolge | Name der E-Mail-Vorlage. |
| `description` | Zeichenfolge | Beschreibung der E-Mail-Vorlage. |
| `appType` | Zeichenfolge | Anwendungstyp des Assets. |
| `metadata` | object | Audit-Informationen für das Asset. Siehe [Metadaten](#metadata). |
| `status` | Zeichenfolge | Status der E-Mail-Vorlage. |
| `state` | Zeichenfolge | Status dieser Version der E-Mail-Vorlage. |
| `virtualId` | Zeichenfolge | Von allen Versionen der E-Mail-Vorlage freigegebene Kennung. |
| `associatedStates` | array | Versionen/Status des Assets (z. B. Entwurf oder Genehmigt). Jeder Eintrag enthält `contentId`, `externalId` und `state`. |
| `version` | integer | Versionsnummer der E-Mail-Vorlage. |
| `appData` | object | Speicherort der E-Mail-Vorlage. Enthält `editorType`, `folderId` und `workspaceId`. |
| `externalId` | Zeichenfolge | Marketo-ID der E-Mail-Vorlage. |
| `scriptEngine` | Zeichenfolge | Für die E-Mail-Vorlage verwendete Skript-Engine. |
| `data` | object | Inhalt der E-Mail-Vorlage. Enthält `html.body` (Zeichenfolge), `text.body` (Zeichenfolge) und `text.syncFromHtml` (Boolesch). Zurückgegeben von:<ul><li>Nach ID abrufen</li><li>Massenabruf</li><li>Erstellen</li><li>Update</li><li>Klon</li><li>E-Mail-Vorlagenstatus aktualisieren</li></ul>Nicht vom Filter zurückgegeben. |

#### Metadaten

Metadaten enthalten die folgenden Auditfelder:

| Feld | Typ |
| --- | --- |
| `createdBy` | string |
| `createdAt` | string |
| `createdById` | string |
| `createdByAepId` | string |
| `modifiedBy` | string |
| `modifiedAt` | string |
| `modifiedById` | string |
| `modifiedByAepId` | Zeichenfolge |

### Fehler

Fehlerantworten enthalten `success`, `requestId` und ein `errors`-Array. Jeder Eintrag kann die folgenden Felder enthalten:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `key` | Zeichenfolge | Fehlerschlüssel. |
| `message` | Zeichenfolge | Fehlermeldung. |
| `code` | Zeichenfolge | Fehlercode. |
| `dynamicMessage` | Zeichenfolge | Fehlermeldung mit dynamischen Werten. |
| `type` | Zeichenfolge | Schweregrad des Eintrags: `info`, `warning` oder `error`. |
| `source` | Zeichenfolge | Herkunft des Eintrags. Zu den Beispielen gehören:<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | Zeichenfolge | Fehlermeldung. |
| `errorPosition` | object | Speicherort im Inhalt, auf den der Eintrag verweist (bei Skript-/Validierungsfehlern). |

## Abfrage

Sie können E-Mail-Vorlagenmetadaten nach Asset-ID, nach einer Liste von IDs oder mit dem Filter-Endpunkt abrufen.

### Nach ID

Gibt eine einzelne E-Mail-Vorlage einschließlich ihres Inhalts zurück.

#### Anfrage

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### Antwort

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Massenabruf

Ruft mehrere E-Mail-Vorlagen nach ID in einer einzigen Anfrage ab, einschließlich ihres Inhalts. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

#### Anfrage

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Antwort

Die Antwort hat dasselbe Format wie [Nach ID](#by-id), mit einem [E-Mail-Vorlagenobjekt](#email-template-object) pro Asset in `result`.

### Filter

Der Filterendpunkt sucht in einem Arbeitsbereich. Der Parameter `workspaceId` ist erforderlich.

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| `workspaceId` | Zeichenfolge | Erforderlich. Für die Filteranfrage verwendete Workspace-Kennung. |
| `folderId` | Zeichenfolge | Filtert Ergebnisse in einen einzelnen Ordner oder ein Programm. |
| `folderType` | Zeichenfolge | Typ von `folderId`: `Folder` oder `Program`. |
| `status` | Zeichenfolgen-Array | Parameter, der nach einem oder mehreren Status filtert. |
| `pageIndex` | integer | Nullbasierter Seitenindex für paginierte Ergebnisse. |
| `pageSize` | integer | Maximale Anzahl an zurückzugebenden Ergebnissen pro Seite Der Höchstwert ist 50. |
| `createdAtStart` | Zeichenfolge | Gibt Assets zurück, die am oder nach diesem Zeitstempel erstellt wurden. |
| `createdAtEnd` | Zeichenfolge | Gibt Assets zurück, die am oder vor diesem Zeitstempel erstellt wurden. |
| `modifiedAtStart` | Zeichenfolge | Gibt die am oder nach diesem Zeitstempel geänderten Assets zurück. |
| `modifiedAtEnd` | Zeichenfolge | Gibt Assets zurück, die am oder vor diesem Zeitstempel geändert wurden. |
| `name` | Zeichenfolge | Filtert Ergebnisse nach E-Mail-Vorlagennamen. |
| `sortKey` | Zeichenfolge | Wählt das Feld für die Sortierung der Ergebnisse aus. |
| `sortOrder` | Zeichenfolge | Legt die Sortierrichtung fest: `ASC` oder `DESC`. |
| `isCreatedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die vom aktuellen Benutzer erstellt wurden. |
| `isModifiedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die zuletzt vom aktuellen Benutzer geändert wurden. |
| `scriptEngine` | Zeichenfolge | Filtert die Ergebnisse nach der Konfiguration des Skriptmoduls. |
| `isValueNonNullable` | Zeichenfolge | Filtert danach, ob der Wert nicht null werden kann. |
| `includeArchived` | boolean | Schließt archivierte Assets in die Ergebnisse ein. |

Um eine Vorlage nach Namen zu suchen, verwenden Sie den Parameter `name`.

#### Anfrage

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Antwort

`result` ist ein Seitenobjekt, das `totalItems`, `pageSize`, `currentPage` und ein `items`-Array von [E-Mail-Vorlagenobjekten](#email-template-object) enthält. Elemente enthalten keine `data`.

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Erstellen

Um eine E-Mail-Vorlage zu erstellen, senden Sie eine JSON-Payload. `name` und `appData` sind erforderlich. `appData` muss mindestens eines von `folderId` oder `workspaceId` enthalten.

### Erstellen von Feldern

Die Anfrage akzeptiert die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `name` | Zeichenfolge | Erforderlich. Name der E-Mail-Vorlage. |
| `description` | Zeichenfolge | Beschreibung der E-Mail-Vorlage. |
| `appData` | object | Erforderlich. Speicherort und Art der Bearbeitung der Vorlage: `editorType`, `folderId`, `workspaceId`. |
| `data` | object | Inhalt der E-Mail-Vorlage: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | object | Editor-Kontext: `dynamicContent`. |

### Anfrage

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### Antwort

Gibt die erstellte E-Mail-Vorlage als [E-Mail-Vorlagenobjekt](#email-template-object) im selben Format wie [Nach ID](#by-id) zurück.

## Update

Um eine Vorlage zu aktualisieren, geben Sie ihre Asset-ID an und senden Sie die Felder, die Sie ändern möchten. Alle Eigenschaften sind optional. Die Anfrage akzeptiert die folgenden Felder, wie in [Erstellen](#create) beschrieben:

* `name`
* `description`
* `data`
* `editorContext`

### Anfrage

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### Antwort

Gibt die aktualisierte E-Mail-Vorlage als [E-Mail-Vorlagenobjekt](#email-template-object) im selben Format wie [Nach ID](#by-id) zurück.

## Status verwalten

E-Mail-Vorlagen verwenden einen Entwurfs- und einen genehmigten Lebenszyklus. Um den Genehmigungsstatus einer Vorlage zu ändern, verwenden Sie den Endpunkt für die Statusübergabe. `contentId` und `action` sind erforderlich.

Gültige `action`-Werte sind:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Anfrage

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### Antwort

Gibt die E-Mail-Vorlage nach der Transition als [E-Mail-Vorlagenobjekt](#email-template-object) im selben Format wie [Nach ID](#by-id) zurück.

## Klon

Verwenden Sie den Klon-Endpunkt, um eine Kopie einer vorhandenen Vorlage zu erstellen. `assetId`, `newAsset.name` und `newAsset.appData` sind erforderlich. `newAsset.description` ist optional.

`newAsset.appData` identifiziert den Zielordner oder Arbeitsbereich. Es muss mindestens eines der folgenden Elemente enthalten: `folderId` oder `workspaceId`. Wenn beide angegeben sind, muss `workspaceId` mit dem Arbeitsbereich des Ordners übereinstimmen.

### Anfrage

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### Antwort

Gibt die neue E-Mail-Vorlage als [E-Mail-Vorlagenobjekt](#email-template-object) im selben Format wie [Nach ID](#by-id) zurück.

## Löschen

Um eine Vorlage zu löschen, geben Sie ihre Asset-ID an.

### Anfrage

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Dieser Endpunkt übernimmt die Vorlagen-ID im Pfad und definiert keinen Anfragetext.

### Antwort

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### Massenlöschung

Löscht mehrere E-Mail-Vorlagen nach ID in einer einzigen Anfrage. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

Um Assets zu löschen, selbst wenn andere Assets darauf verweisen, setzen Sie `ignoreUsedBy` auf `true`.

#### Anfrage

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## Verwendet von

Um Assets abzurufen, die auf eine Vorlage verweisen, verwenden Sie den Endpunkt `usedby`. `assetId` ist erforderlich. `pageIndex`, `pageSize` und `type` sind optional.

### Anfrage

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### Antwort

`result` ist ein Array von referenzierenden Assets. Jeder Eintrag enthält die folgenden Felder:

* `id`
* `name`
* `appData`, enthält `editorType`, `folderId` und `workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails` enthält `totalItems`, `pageSize` und `currentPage`.

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Massenverwendung durch

Gibt zurück, ob jede angegebene E-Mail-Vorlage verwendet wird, und die Anzahl der Orte, an denen sie verwendet wird (`count`). Es gibt nicht die referenzierenden Assets selbst zurück. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 50 Assets.

#### Anfrage

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Hinweise

* Für Massenabruf und Massenlöschung können maximal 20 Assets pro Anfrage akzeptiert werden. Die von verwendete Masse akzeptiert maximal 50.
* Der `pageSize` des Filter-Endpunkts hat einen maximalen Wert von 50.
* Verwenden Sie die [Endpunkt-Referenz](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) für das vollständige Schema der verfügbaren Felder.
