---
title: Fragmente
feature: REST API
description: Verwenden Sie die Marketo Asset REST-API, um Fragmente abzurufen, ihren Inhalt und Genehmigungsstatus zu verwalten und Abhängigkeiten zu überprüfen.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1401'
ht-degree: 8%
---
# Fragmente

Fragmente sind wiederverwendbare Inhalts-Assets, die von anderen Assets, z. B. E-Mails, referenziert werden können.

Das vollständige API-Schema finden Sie in der [fragment-Endpunktreferenz](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)).

Mit dem neuen E-Mail-Designer erstellte Fragmente können in Endpunktantworten von Ausschnitten der Version 1 angezeigt werden, z. B. [Ausschnitte abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`). Einige Felder sind möglicherweise null oder unvollständig. Verwenden Sie die Endpunkte in diesem Artikel, um vollständige Asset-Details zu erhalten. Um Fragmente aufzulisten, verwenden Sie den [Filter-Endpunkt](#filter) (`GET /rest/asset/v2/fragment/filter`).

Fragmente werden durch ihr Asset `id` identifiziert (z. B. `699d6a06ee4ffd32f6a3604a`). Verwenden Sie diese ID im Pfad und in den folgenden Feldern:

* `contentId`
* `assetId`
* `assetIds`

Die Marketo-ID des Fragments wird in `externalId` zurückgegeben.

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
| [Fragment nach ID abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | Schreibgeschütztes Assets oder Assets mit Lese-/Schreibzugriff im Arbeitsbereich des Fragments |
| [Massenabruf von Fragmenten](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | Schreibgeschütztes Assets oder Assets mit Lese-/Schreibzugriff im Arbeitsbereich jedes Fragments |
| [Fragmente auflisten](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | Schreibgeschützter Assets oder Assets mit Lese-/Schreibzugriff im angeforderten Arbeitsbereich (oder im Arbeitsbereich von `folderId`) |
| [Fragment erstellen](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff im Zielarbeitsbereich |
| [Fragment aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich des Fragments |
| [Fragment klonen](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff sowohl im Arbeitsbereich des Quellfragments als auch im Zielarbeitsbereich |
| [Fragmentstatus aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich des Fragments |
| [Fragment löschen](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich des Fragments |
| [Massenlöschung von Fragmenten](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich jedes Fragments |
| [Fragment abrufen, das von](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) verwendet wird | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |
| [Massenabruf von Fragmenten durch &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment) | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |

Wenn eine Anfrage `workspaceId` zusammen mit einer `folderId` bereitstellt, muss die `workspaceId` mit dem Arbeitsbereich dieses Ordners übereinstimmen.

## Antworten

Erfolgreiche Antworten enthalten `success`, `requestId` und für die meisten Endpunkte eine `result`. Die meisten Endpunkte geben `result` als Array von [Fragment-Objekten](#fragment-object) zurück. Der Filterendpunkt gibt stattdessen ein [Seitenobjekt](#filter) zurück, und die Löschendpunkte geben keine `result` zurück.

### Fragment-Objekt

Fragmentobjekte enthalten die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `id` | Zeichenfolge | Asset-ID des Fragments. |
| `name` | Zeichenfolge | Name des Fragments. |
| `description` | Zeichenfolge | Beschreibung des Fragments. |
| `appType` | Zeichenfolge | Anwendungstyp des Assets. |
| `metadata` | object | Audit-Informationen für das Asset. Siehe [Metadaten](#metadata). |
| `settings` | object | Fragmenteinstellungen. Enthält `fragmentType` (Zeichenfolge), `fragmentSubType` (Zeichenfolge) und `supportedChannels` (Zeichenfolgen-Array). |
| `thumbnail` | object | Enthält `url`: das Miniaturbild, normalerweise ein base64-kodierter Daten-URI. |
| `status` | Zeichenfolge | Status des Fragments. |
| `state` | Zeichenfolge | Status dieser Version des Fragments. |
| `virtualId` | Zeichenfolge | Von allen Fragmentversionen gemeinsam genutzte Kennung. |
| `associatedStates` | array | Versionen/Status des Assets (z. B. Entwurf oder Genehmigt). Jeder Eintrag enthält `contentId`, `externalId` und `state`. |
| `appData` | object | Speicherort des Fragments. Enthält `editorType`, `folderId` und `workspaceId`. |
| `externalId` | Zeichenfolge | Marketo-ID des Fragments. |
| `editorContext` | object | Editor-Kontext. Enthält `dynamicContent` (Objekt). |
| `scriptEngine` | Zeichenfolge | Für das Fragment verwendete Skript-Engine. |
| `themeId` | Zeichenfolge | ID des dem Fragment zugeordneten Designs. |
| `data` | object | Fragmentinhalt Enthält `html.body` (Zeichenfolge), `text.body` (Zeichenfolge) und `text.syncFromHtml` (Boolesch). Zurückgegeben von:<ul><li>Nach ID abrufen</li><li>Massenabruf</li><li>Erstellen</li><li>Update</li><li>Klon</li><li>Fragmentstatus aktualisieren</li></ul>Nicht vom Filter zurückgegeben. |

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

Sie können Fragmentmetadaten nach Asset-ID, nach einer Liste von IDs oder mit dem Filterendpunkt abrufen.

### Nach ID

Gibt ein einzelnes Fragment einschließlich seines Inhalts zurück.

#### Anfrage

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### Antwort

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Massenabruf

Ruft mehrere Fragmente nach ID in einer einzigen Anfrage ab, einschließlich ihres Inhalts. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

#### Anfrage

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Antwort

Die Antwort hat dasselbe Format wie [Nach ID](#by-id), mit einem [Fragment-Objekt](#fragment-object) pro Asset in `result`.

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
| `name` | Zeichenfolge | Filtert Ergebnisse nach Fragmentnamen. |
| `fragmentType` | Zeichenfolge | Filtert Ergebnisse nach Fragmenttyp. |
| `sortKey` | Zeichenfolge | Wählt das Feld für die Sortierung der Ergebnisse aus. |
| `sortOrder` | Zeichenfolge | Legt die Sortierrichtung fest: `ASC` oder `DESC`. |
| `isCreatedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die vom aktuellen Benutzer erstellt wurden. |
| `isModifiedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die zuletzt vom aktuellen Benutzer geändert wurden. |
| `scriptEngine` | Zeichenfolge | Filtert die Ergebnisse nach der Konfiguration des Skriptmoduls. |
| `isValueNonNullable` | Zeichenfolge | Filtert danach, ob der Wert nicht null werden kann. |
| `includeArchived` | boolean | Schließt archivierte Assets in die Ergebnisse ein. |

Um ein Fragment nach Namen zu finden, verwenden Sie den Parameter `name`.

#### Anfrage

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Antwort

`result` ist ein Seitenobjekt, das `totalItems`, `pageSize`, `currentPage` und ein `items`-Array von [Fragmentobjekten](#fragment-object) enthält. Elemente enthalten keine `data`.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Erstellen

Um ein Fragment zu erstellen, senden Sie eine JSON-Payload. `name`, `appData` und `settings` sind erforderlich. `appData` muss mindestens eines von `folderId` oder `workspaceId` enthalten, und `settings` muss `fragmentType` und `supportedChannels` enthalten.

### Erstellen von Feldern

Die Anfrage akzeptiert die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `name` | Zeichenfolge | Erforderlich. Name des Fragments. |
| `description` | Zeichenfolge | Beschreibung des Fragments. |
| `appData` | object | Erforderlich. Speicherort und Art der Bearbeitung des Fragments: `editorType`, `folderId`, `workspaceId`. |
| `settings` | object | Erforderlich. `fragmentType` (Erforderlich) Identifiziert die Fragmentkategorie. `fragmentSubType` definiert das Fragmentformat weiter. `supportedChannels` (Erforderlich) Listet die Kanäle auf, in denen das Fragment verwendet werden kann. |
| `data` | object | Inhaltsfragment: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | object | Editor-Kontext: `dynamicContent`. |

### Anfrage

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### Antwort

Gibt das erstellte Fragment als [Fragment-Objekt](#fragment-object) im selben Format wie [Nach ID](#by-id) zurück.

## Update

Um ein Fragment zu aktualisieren, geben Sie seine Asset-ID an und senden Sie die Felder, die Sie ändern möchten. Alle Eigenschaften sind optional und es ist kein Feld `settings` erforderlich. Die Anfrage akzeptiert die folgenden Felder, wie in [Erstellen](#create) beschrieben:

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### Anfrage

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### Antwort

Gibt das aktualisierte Fragment als [Fragment-Objekt](#fragment-object) im selben Format wie [Nach ID](#by-id) zurück.

## Status verwalten

Fragmente verwenden einen Entwurfs- und einen genehmigten Lebenszyklus. Um den Genehmigungsstatus eines Fragments zu ändern, verwenden Sie den Endpunkt für die Statusübergabe. `contentId` und `action` sind erforderlich.

Gültige `action`-Werte sind:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Anfrage

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### Antwort

Gibt das Fragment nach der Transition als [Fragment-Objekt](#fragment-object) im selben Format wie [Nach ID](#by-id) zurück.

## Klon

Um eine Kopie eines vorhandenen Fragments zu erstellen, verwenden Sie den Klonendpunkt . `assetId`, `newAsset.name` und `newAsset.appData` sind erforderlich. `newAsset.description` ist optional.

`newAsset.appData` identifiziert den Zielordner oder Arbeitsbereich. Es muss mindestens eines der folgenden Elemente enthalten: `folderId` oder `workspaceId`. Wenn beide angegeben sind, muss `workspaceId` mit dem Arbeitsbereich des Ordners übereinstimmen.

### Anfrage

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### Antwort

Gibt das neue Fragment als [Fragment-Objekt](#fragment-object) im selben Format wie [Nach ID](#by-id) zurück.

## Löschen

Um ein Fragment zu löschen, geben Sie seine Asset-ID an.

### Anfrage

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Dieser Endpunkt übernimmt die Fragment-ID im Pfad und definiert keinen Anfragetext.

### Antwort

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### Massenlöschung

Löscht mehrere Fragmente nach ID in einer einzigen Anfrage. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

Um Assets zu löschen, selbst wenn andere Assets darauf verweisen, setzen Sie `ignoreUsedBy` auf `true`.

#### Anfrage

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## Verwendet von

Um Assets abzurufen, die auf ein Fragment verweisen, verwenden Sie den Endpunkt `usedby`. `assetId` ist erforderlich. `pageIndex`, `pageSize` und `type` sind optional.

### Anfrage

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

Gibt zurück, ob jedes angegebene Fragment verwendet wird, und gibt die Anzahl der Orte zurück, an denen es verwendet wird (`count`). Es gibt nicht die referenzierenden Assets selbst zurück. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 50 Assets.

#### Anfrage

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Hinweise

* Für Massenabruf und Massenlöschung können maximal 20 Assets pro Anfrage akzeptiert werden. Die von verwendete Masse akzeptiert maximal 50.
* Der `pageSize` des Filter-Endpunkts hat einen maximalen Wert von 50.
* Verwenden Sie die [Endpunkt-Referenz](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) für das vollständige Schema der verfügbaren Felder.
