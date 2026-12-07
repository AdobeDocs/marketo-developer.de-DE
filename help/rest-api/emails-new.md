---
title: E-Mails
feature: REST API
description: Verwenden Sie die Marketo Asset REST-API, um E-Mails abzurufen, ihren Inhalt und Genehmigungsstatus zu verwalten und Abhängigkeiten zu überprüfen.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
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
source-wordcount: '1631'
ht-degree: 10%
---
# E-Mails

E-Mails sind Asset-Datensätze, die Metadaten von Nachrichten und die Inhaltskonfiguration definieren. Sie definieren auch Einstellungen und den Genehmigungsstatus.

Das vollständige API-Schema finden Sie in der [E-Mail-Endpunkt-Referenz](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)).

Mit dem neuen E-Mail-Designer erstellte E-Mails können in E-Mail-Endpunktantworten der Version 1 angezeigt werden, z. B. [E-Mails abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`). Einige Felder sind möglicherweise null oder unvollständig. Verwenden Sie die Endpunkte in diesem Artikel, um vollständige Asset-Details zu erhalten. Um E-Mails aufzulisten, verwenden Sie den [Filter-Endpunkt](#filter) (`GET /rest/asset/v2/email/filter`).

E-Mails werden anhand ihrer Marketo-E-Mail-ID identifiziert (z. B. `146`). Verwenden Sie diese ID im Pfad und in den folgenden Feldern:

* `contentId`
* `assetId`
* `assetIds`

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
| [E-Mail nach ID abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | Schreibgeschütztes Assets oder Assets mit Lese-/Schreibzugriff im E-Mail-Arbeitsbereich |
| [Massen-E-Mails abrufen](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff im Arbeitsbereich jeder E-Mail |
| [E-Mails auflisten](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | Schreibgeschützter Assets oder Assets mit Lese-/Schreibzugriff im angeforderten Arbeitsbereich (oder im Arbeitsbereich von `folderId`) |
| [E-Mail erstellen](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | Assets mit Lese-/Schreibzugriff im Zielarbeitsbereich |
| [E-Mail aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | Assets mit Lese- und Schreibzugriff im E-Mail-Arbeitsbereich |
| [E-Mail klonen](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | Assets mit Lese-/Schreibzugriff sowohl im Arbeitsbereich der Quell-E-Mail als auch im Zielarbeitsbereich |
| [E-Mail-Status aktualisieren](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | Assets mit Lese- und Schreibzugriff im E-Mail-Arbeitsbereich |
| [E-Mail löschen](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | Assets mit Lese- und Schreibzugriff im E-Mail-Arbeitsbereich |
| [Massen-Löschungs-E-Mails](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | Assets mit Lese-/Schreibzugriff im Arbeitsbereich jeder E-Mail |
| [E-Mail abrufen, die von](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) verwendet wird | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |
| [Massen-E-Mails abrufen, die von](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) verwendet werden | Schreibgeschütztes Assets oder Assets mit Lese- und Schreibzugriff |

Wenn eine Anfrage `workspaceId` zusammen mit einer `folderId` oder `programId` bereitstellt, muss die `workspaceId` mit dem Arbeitsbereich dieses Ordners oder Programms übereinstimmen.

## Antworten

Erfolgreiche Antworten enthalten `success`, `requestId` und für die meisten Endpunkte eine `result`. Die meisten Endpunkte geben `result` als Array von [E-Mail-Objekten](#email-object) zurück. Der Filterendpunkt gibt stattdessen ein [Seitenobjekt](#filter) zurück, und die Löschendpunkte geben keine `result` zurück.

### E-Mail-Objekt

E-Mail-Objekte enthalten die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `id` | Zeichenfolge | Marketo-ID der E-Mail. |
| `name` | Zeichenfolge | E-Mail-Name. |
| `description` | Zeichenfolge | E-Mail-Beschreibung |
| `appType` | Zeichenfolge | Anwendungstyp des Assets. |
| `headers` | object | Nachrichten-Header. Siehe [Kopfzeilen](#headers). |
| `metadata` | object | Audit-Informationen für das Asset. Siehe [Metadaten](#metadata). |
| `settings` | object | E-Mail-Einstellungen. Siehe [Einstellungen](#settings). |
| `status` | Zeichenfolge | Status der E-Mail. |
| `state` | Zeichenfolge | Status dieser E-Mail-Version. |
| `virtualId` | Zeichenfolge | Von allen E-Mail-Versionen freigegebene Kennung. |
| `associatedStates` | array | Versionen/Status des Assets (z. B. Entwurf oder Genehmigt). Jeder Eintrag enthält `contentId`, `externalId` und `state`. |
| `appData` | object | Speicherort und Programmkontext der E-Mail. Siehe [App-Daten](#app-data). |
| `templateId` | Zeichenfolge | ID der E-Mail-Vorlage, auf der die E-Mail basiert. |
| `externalId` | Zeichenfolge | Externe E-Mail-Kennung. |
| `editorContext` | object | Editor-Kontext. Enthält `dynamicContent` (Objekt). |
| `scriptEngine` | Zeichenfolge | Für die E-Mail verwendete Skript-Engine. |
| `data` | object | E-Mail-Inhalt. Enthält `html.body` (Zeichenfolge), `text.body` (Zeichenfolge) und `text.syncFromHtml` (Boolesch). Zurückgegeben von:<ul><li>Nach ID abrufen</li><li>Massenabruf</li><li>Erstellen</li><li>Update</li><li>Klon</li><li>E-Mail-Status aktualisieren</li></ul>Nicht vom Filter zurückgegeben. |

#### Kopfzeilen

Nachrichten-Header enthalten die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `subject` | Zeichenfolge | E-Mail-Betreff Erforderlich bei der Erstellung. |
| `fromName` | Zeichenfolge | Name des Absenders. |
| `fromEmail` | Zeichenfolge | Absender-E-Mail-Adresse. |
| `replyEmail` | Zeichenfolge | E-Mail-Adresse für Antwort. |
| `preheader` | Zeichenfolge | Preheader-Text. |
| `ccEmails` | Zeichenfolgen-Array | CC-Empfänger. |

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

#### Einstellungen

Die folgende Tabelle zeigt, welche Einstellungen in Anfragen akzeptiert und in Antworten zurückgegeben werden:

| Feld | Typ | Anfrage | Antwort |
| --- | --- | --- | --- |
| `isOperational` | boolean | Ja | Ja |
| `isTextOnly` | boolean | Ja | Ja |
| `isWebPageView` | boolean | Ja | Ja |
| `enableUrlTracking` | boolean | Ja | Ja |
| `brandedDomain` | Zeichenfolge | Ja | Ja |
| `dedicatedIp` | Zeichenfolge | Ja | Nein |
| `disableOpenTracking` | boolean | Nein | Ja |

#### App-Daten

App-Daten beschreiben den Standort und den Programmkontext der E-Mail:

| Feld | Typ | Anfrage | Antwort | Beschreibung |
| --- | --- | --- | --- | --- |
| `editorType` | Zeichenfolge | Ja | Ja | Editor-Typ. |
| `workspaceId` | Zeichenfolge | Ja | Ja | Workspace-ID. |
| `folderId` | Zeichenfolge | Ja | Ja | Ordner-ID. |
| `programId` | Zeichenfolge | Ja | Ja | Programm-ID In Antworten nur vorhanden, wenn die E-Mail unter einem Programm liegt. |
| `programName` | Zeichenfolge | Nein | Ja | Programmname. Nur vorhanden, wenn die E-Mail in einem Programm enthalten ist. |
| `programType` | Zeichenfolge | Nein | Ja | Programmtyp. Nur vorhanden, wenn die E-Mail in einem Programm enthalten ist. |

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

Abrufen von E-Mail-Metadaten nach Marketo-E-Mail-ID, nach einer Liste von IDs oder mit dem Filterendpunkt.

### Nach ID

Gibt eine einzelne E-Mail einschließlich ihres Inhalts zurück.

#### Anfrage

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### Antwort

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Massenabruf

Ruft mehrere E-Mails nach ID in einer einzigen Anfrage ab, einschließlich ihres Inhalts. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

#### Anfrage

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Antwort

Die Antwort hat dasselbe Format wie [Nach ID](#by-id), mit einem [E-Mail-Objekt](#email-object) pro Asset in `result`.

### Filter

Der Filterendpunkt sucht innerhalb eines Arbeitsbereichs und unterstützt zusätzliche Abfrageparameter. `workspaceId` ist erforderlich.

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| `workspaceId` | Zeichenfolge | Erforderlich. Für die Filteranfrage verwendete Workspace-Kennung. |
| `folderId` | Zeichenfolge | Filtert Ergebnisse in einen einzelnen Ordner oder ein Programm. |
| `folderType` | Zeichenfolge | Typ von `folderId`: `Folder` oder `Program`. |
| `status` | Zeichenfolgen-Array | Parameter, der nach einem oder mehreren E-Mail-Status filtert. |
| `pageIndex` | integer | Nullbasierter Seitenindex für paginierte Ergebnisse. |
| `pageSize` | integer | Maximale Anzahl an zurückzugebenden Ergebnissen pro Seite Der Höchstwert ist 50. |
| `createdAtStart` | Zeichenfolge | Gibt Assets zurück, die am oder nach diesem Zeitstempel erstellt wurden. |
| `createdAtEnd` | Zeichenfolge | Gibt Assets zurück, die am oder vor diesem Zeitstempel erstellt wurden. |
| `modifiedAtStart` | Zeichenfolge | Gibt die am oder nach diesem Zeitstempel geänderten Assets zurück. |
| `modifiedAtEnd` | Zeichenfolge | Gibt Assets zurück, die am oder vor diesem Zeitstempel geändert wurden. |
| `name` | Zeichenfolge | Filtert Ergebnisse nach E-Mail-Namen. |
| `sortKey` | Zeichenfolge | Wählt das Feld für die Sortierung der Ergebnisse aus. |
| `sortOrder` | Zeichenfolge | Legt die Sortierrichtung fest: `ASC` oder `DESC`. |
| `isCreatedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die vom aktuellen Benutzer erstellt wurden. |
| `isModifiedByMe` | boolean | Beschränkt Ergebnisse auf Assets, die zuletzt vom aktuellen Benutzer geändert wurden. |
| `templateId` | Zeichenfolge | Filtert Ergebnisse nach Vorlagenkennung. |
| `scriptEngine` | Zeichenfolge | Filtert die Ergebnisse nach der Konfiguration des Skriptmoduls. |
| `isValueNonNullable` | Zeichenfolge | Filtert danach, ob der Wert nicht null werden kann. |
| `includeArchived` | boolean | Schließt archivierte Assets in die Ergebnisse ein. |

Um eine E-Mail nach Namen zu finden, verwenden Sie den Parameter `name`.

#### Anfrage

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Antwort

`result` ist ein Seitenobjekt, das `totalItems`, `pageSize`, `currentPage` und ein `items`-Array von [E-Mail-Objekten](#email-object) enthält. Elemente enthalten keine `data`.

Die `totalItems`-Anzahl umfasst A/B-Testvarianten. Die E-Mails der A/B-Testvariante selbst werden jedoch nicht in `items` zurückgegeben.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Erstellen

Um eine E-Mail zu erstellen, senden Sie eine JSON-Payload. `name`, `appData` und `headers` sind erforderlich. `headers.subject` ist erforderlich und `appData` muss mindestens eines von `folderId`, `workspaceId` oder `programId` enthalten.

### Erstellen von Feldern

Die Anfrage akzeptiert die folgenden Felder:

| Feld | Typ | Beschreibung |
| --- | --- | --- |
| `name` | Zeichenfolge | Erforderlich. E-Mail-Name. |
| `description` | Zeichenfolge | E-Mail-Beschreibung |
| `appData` | object | Erforderlich. Wo die E-Mail erstellt und wie sie bearbeitet wird. Siehe [App-Daten](#app-data) für Anfragefelder. |
| `headers` | object | Erforderlich. Nachrichten-Header. `subject` ist erforderlich. Felder finden Sie unter [Kopfzeilen](#headers). |
| `settings` | object | E-Mail-Einstellungen. Siehe [Einstellungen](#settings) für Anfragefelder. |
| `data` | object | E-Mail-Inhalt: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | object | Editor-Kontext: `dynamicContent`. |
| `templateId` | Zeichenfolge | ID der E-Mail-Vorlage, aus der die E-Mail erstellt werden soll. Wenn angegeben, überschreibt der Inhalt der Vorlage alle `data`, die in der Anfrage gesendet werden. |

### Anfrage

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### Antwort

Gibt die erstellte E-Mail als [E-Mail-Objekt](#email-object) im selben Format wie [Nach ID](#by-id) zurück.

## Update

Um eine E-Mail zu aktualisieren, geben Sie ihre Marketo-E-Mail-ID an und senden Sie die Felder, die Sie ändern möchten. Alle Eigenschaften sind optional und es ist kein Kopfzeilenfeld erforderlich. Die Anfrage akzeptiert die folgenden Felder, wie in [Erstellen](#create) beschrieben:

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

Wenn `templateId` angegeben wird, überschreibt der Inhalt der Vorlage sowohl den vorhandenen Inhalt der E-Mail als auch alle `data`, die in der Anfrage gesendet werden.

### Anfrage

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### Antwort

Gibt die aktualisierte E-Mail als [E-Mail-Objekt](#email-object) im Format [Nach ID](#by-id) zurück.

## Status verwalten

E-Mails verwenden einen Entwurfs- und einen genehmigten Lebenszyklus. Um den Genehmigungsstatus einer E-Mail zu ändern, verwenden Sie den Endpunkt für die Statusübergabe. `contentId` und `action` sind erforderlich.

Gültige `action`-Werte sind:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Anfrage

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### Antwort

Gibt die E-Mail nach der Transition als [E-Mail-Objekt](#email-object) im selben Format wie [Nach ID](#by-id) zurück.

## Klon

Um eine Kopie einer vorhandenen E-Mail zu erstellen, verwenden Sie den Klon-Endpunkt . `assetId`, `newAsset.name` und `newAsset.appData` sind erforderlich. `newAsset.description` ist optional.

`newAsset.appData` identifiziert den Zielordner, das Programm oder den Arbeitsbereich. Es muss mindestens eines der folgenden Elemente enthalten: `folderId`, `workspaceId` oder `programId`. Wenn `workspaceId` zusammen mit `folderId` oder `programId` bereitgestellt wird, muss es mit dem Arbeitsbereich dieses Ordners oder Programms übereinstimmen.

### Anfrage

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### Antwort

Gibt die neue E-Mail als [E-Mail-Objekt](#email-object) im Format [Nach ID](#by-id) zurück.

## Löschen

Um eine E-Mail zu löschen, geben Sie ihre Marketo-E-Mail-ID an.

### Anfrage

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Dieser Endpunkt nimmt das Asset `id` im Pfad und definiert keinen Anfragetext.

### Antwort

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### Massenlöschung

Löscht mehrere E-Mails nach ID in einer einzigen Anfrage. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 20 Assets.

Um Assets zu löschen, selbst wenn andere Assets darauf verweisen, setzen Sie `ignoreUsedBy` auf `true`.

#### Anfrage

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## Verwendet von

Um Assets abzurufen, die auf eine E-Mail verweisen, verwenden Sie den Endpunkt `usedby`. `assetId` ist erforderlich. `pageIndex`, `pageSize` und `type` sind optional.

### Anfrage

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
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

Die folgende Antwort gilt für eine E-Mail, auf die kein anderes Asset verweist:

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Massenverwendung durch

Gibt zurück, ob jede angegebene E-Mail verwendet wird, und die Anzahl der Orte, an denen sie verwendet wird (`count`). Es gibt nicht die referenzierenden Assets selbst zurück. `assetIds` ist erforderlich. Jede Anfrage akzeptiert maximal 50 Assets.

#### Anfrage

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Antwort

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Hinweise

* Für Massenabruf und Massenlöschung können maximal 20 Assets pro Anfrage akzeptiert werden. Die von verwendete Masse akzeptiert maximal 50.
* Der `pageSize` des Filter-Endpunkts hat einen maximalen Wert von 50.
* Verwenden Sie die [Endpunkt-Referenz](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) für das vollständige Schema der verfügbaren Felder.
