---
title: Datenaufnahme
feature: REST API, Dynamic Content, Static Lists
description: Verwenden Sie die Marketo-Datenaufnahme-API für die Aufnahme von Personen, benutzerdefinierten Objekten, Unternehmen, Programmmitgliedern und Listen mit hohem Volumen und geringer Latenz.
exl-id: 1d501916-53ac-42d8-a804-abb4ab01c7e8
TQID: 'https://experienceleague.adobe.com/xby7hs-CSLrVzy-FXEBi1FeU1-ca7vI4kB85BYJ9snk'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c56e5f8f-221f-55c2-8170-b1a9e10687cb
    internal-label: Static Lists
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
  - id: cdd4e0f6-e87e-453f-88ee-2ee54a7de272
    internal-label: Dynamic content
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 5620f050ba834be3f6648650b5cc7d781ea394bf
workflow-type: tm+mt
source-wordcount: '2153'
ht-degree: 17%
---
# Datenaufnahme-API

Die Datenaufnahme-API ist ein Service mit hohem Volumen und geringer Latenz, der sehr stark verfügbar ist. Verwenden Sie sie, um große Mengen an Personen- und personenbezogenen Daten mit minimaler Verzögerung aufzunehmen.

Datenaufnahmeanfragen werden asynchron ausgeführt. Um den Anfragestatus abzurufen, abonnieren Sie Ereignisse aus dem [Marketo Observability Data Stream](https://developer.adobe.com/events/docs/guides/using/marketo/marketo-observability-data-stream-setup).

Die -API stellt Schnittstellen für fünf Objekttypen bereit:

- Personen, benutzerdefinierte Objekte und Unternehmen unterstützen Vorgänge zum „Einfügen oder Aktualisieren“.
- Programmteilnehmer unterstützen „Einfüge- oder Aktualisierungs“- und Löschvorgänge.
- Listen (statische Listen) unterstützen das Hinzufügen und Entfernen von Vorgängen.

Lesen Sie die Dokumentation zur Datenerfassungs-API [.](https://developer.adobe.com/marketo-apis/api/data-ingestion)

>[!NOTE]
>
>Der Zugriff auf die Datenaufnahme-API erfordert eine Berechtigung für das Paket [Marketo Engage-Leistungsstufe](https://nation.marketo.com/t5/product-documents/marketo-engage-performance-tiers/ta-p/328835).

## Authentifizierung

Die Datenaufnahme-API verwendet dieselbe OAuth 2.0-Authentifizierungsmethode wie die Marketo REST-API, um ein Zugriffstoken zu generieren. Übergeben Sie das Zugriffstoken in der HTTP-Kopfzeile `X-Mkto-User-Token`. Sie können sie nicht als Abfrageparameter übergeben.

Im folgenden Beispiel wird ein Zugriffs-Token in der -Kopfzeile übergeben:

`X-Mkto-User-Token: 11606815-aa7a-405a-80a1-f9683efa528b:ab`

## Berechtigungen

Die Datenaufnahme verwendet das Marketo REST-API-Berechtigungsmodell und erfordert keine zusätzlichen Berechtigungen. Für jeden Endpunkt ist eine bestimmte vorhandene Berechtigung erforderlich, wie in der folgenden Tabelle dargestellt.

| Endpunkt | Berechtigung |
| --- | --- |
| Personen | Lead mit Lese-/Schreibzugriff |
| Benutzerdefinierte Objekte | Objekt mit Lese-/Schreibzugriff |
| Firmen | Unternehmen mit Lese-/Schreibzugriff |
| Programm-Mitglieder | Lead mit Lese-/Schreibzugriff |
| Listen | Lead mit Lese-/Schreibzugriff |

## Unterstützte Objekttypen

| Objekttyp | Unterstützte Vorgänge |
| --- | --- |
| Personen | Upsert (einfügen oder aktualisieren) |
| Benutzerdefinierte Objekte | Upsert (einfügen oder aktualisieren) |
| Firmen | Synchronisieren (`createOnly`, `updateOnly`, `createOrUpdate`) |
| Programm-Mitglieder | Synchronisieren (Upsert-Status), Löschen (aus Programm entfernen) |
| Listen | Zur Liste hinzufügen, aus Liste entfernen |

## Kopfzeilen

Die Datenaufnahme unterstützt die folgenden benutzerdefinierten HTTP-Kopfzeilen.

### Anfrage

| Schlüssel | Wert | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| `X-Correlation-Id` | Beliebige Zeichenfolge (maximale Länge 255 Zeichen). | Nein | Kann verwendet werden, um Anfragen über das System nachzuverfolgen. Siehe Marketo Observability Data Stream |
| `X-Request-Source` | Beliebige Zeichenfolge (maximale Länge 50 Zeichen). | Nein | Kann verwendet werden, um die Anfragequelle über das System zurückzuverfolgen. Siehe Marketo Observability Data Stream |

### Antwort

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| `X-Request-Id` | Eindeutige Anfrage-ID. | Ja |

## Anfragen

Senden von Daten an den Server mit der HTTP-POST-Methode.

Schließen Sie die Daten als application/json in den Anfragetext ein.

Domain `mkto-ingestion-api.adobe.io` verwenden.

Der Pfad beginnt mit `/subscriptions/MunchkinId`, wobei MunchkinId spezifisch für Ihre Marketo-Instanz ist. Suchen Sie Ihre Munchkin-ID in der Marketo Engage-Benutzeroberfläche unter **Admin** > **Mein Konto** > **Support-Informationen**. Der Rest des Pfads gibt die Ressource an.

Beispiel-URL für Personen:

`https://mkto-ingestion-api.adobe.io/subscriptions/556-RJS-213/persons`

Beispiel-URL für benutzerdefinierte Objekte:

`https://mkto-ingestion-api.adobe.io/subscriptions/556-RJS-213/customobjects/purchases`

Beispiel-URL für Unternehmen:

`https://mkto-ingestion-api.adobe.io/subscriptions/556-RJS-213/companies`

Beispiel-URL für Programmmitglieder:

`https://mkto-ingestion-api.adobe.io/subscriptions/556-RJS-213/programmembers`

Beispiel-URL für Listen:

`https://mkto-ingestion-api.adobe.io/subscriptions/556-RJS-213/lists`

### Antworten

Jede Antwort gibt eine eindeutige Anforderungs-ID in der Kopfzeile `X-Request-Id` zurück.

Beispiel einer Anfrage-ID über den Header:

`X-Request-Id: WOUBf3fHJNU6sTmJqLL281lOmAEpMZFw`

### Erfolgreich

Ein erfolgreicher Aufruf gibt den Status 202 und keinen Antworttext zurück.

Beispiel für eine erfolgreiche Antwort:

```http
HTTP/1.1 202 Accepted
X-Request-Id: e3d92152-0fb1-444a-8f8f-29d5a2338598
Content-Length: 0
Date: Wed, 18 Oct 2023 18:56:49 GMT
```

### Fehler

Wenn ein Aufruf fehlschlägt, wird ein Nicht-202-Status und ein Antworttext mit Fehlerdetails zurückgegeben. Der `application/json`-Antworttext enthält ein Objekt mit `error_code` und `message` Mitgliedern.

Die folgenden Fehler-Codes werden vom Adobe Developer-Gateway wiederverwendet.

| HTTP-Status-Code | error_code | Nachricht |
| --- | --- | --- |
| 401 | 401013 | OAuth-Token ist ungültig |
| 403 | 403010 | OAuth-Token fehlt |
| 404 | 404040 | Ressource nicht gefunden |
| 429 | 429001 | Service-Nutzungsbeschränkung erreicht |

Datenaufnahme-API-spezifische Fehler-Codes enthalten drei Segmente: den dreistelligen Status, der vom Adobe Developer-Gateway zurückgegeben wird, eine Null „0“ und drei zusätzliche Ziffern.

| HTTP-Status-Code | error_code | Nachricht |
| --- | --- | --- |
| 400 | 4000801 | Ungültige Anfrage |
| 400 | 4000802 | Ungültige Daten |
| 403 | 4030801 | Nicht autorisiert |
| 429 | 4290801 | Tägliches Kontingent erreicht |
| 500 | 5000801 | Interner Server-Fehler |

## Weitere Zustellversuche

Wenn der Service einen vorübergehenden Fehler erkennt, versucht er den Vorgang erneut. Ein erneuter Versuch erfolgt in erster Linie, wenn für einen abhängigen Dienst eine Zeitüberschreitung eintritt oder er vorübergehend nicht verfügbar ist.

Der Service verwendet die folgenden Wiederholungsintervalle:

- Anfänglicher Vorgang zum ersten erneuten Versuch: 5 Minuten
- Erster Versuch zum zweiten Versuch: 15 Minuten
- Zweiter Versuch zum dritten Versuch: 20 Minuten
- Dritter Versuch zum vierten Versuch: 20 Minuten
- Vierter Versuch bis fünfter Versuch: 2 Stunden
- Nach dem fünften erneuten Versuch: 3 Stunden

## Endpunkte

Aufnahme-Endpunkte sind für Personen, benutzerdefinierte Objekte, Unternehmen, Programmmitglieder und Listen verfügbar. Jeder Endpunktabschnitt definiert die Anfrage und bietet ein Beispiel.

### Personen

Verwenden Sie diesen Endpunkt, um Personendatensätze zu upsertieren.

| Methode | Pfad |
| --- | --- |
| POST | /subscriptions/{munchkinId}/persons |

#### Kopfzeilen

| Schlüssel | Wert |
| --- | --- |
| `Content-Type` | application/json |
| `X-Mkto-User-Token` | {accessToken} |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| `priority` | Zeichenfolge | Nein | Priorität der Anfrage: normal oder hoch | Normal |
| `partitionName` | Zeichenfolge | Nein | Name der Personenpartition | Standard |
| `dedupeFields` | Objekt | Nein | Zu deduplizierende Attribute. Ein oder zwei Attributnamen sind zulässig. <br/> In einem AND-Vorgang werden zwei Attribute verwendet. Wenn beispielsweise sowohl `email` als auch `firstName` angegeben sind, werden sie beide verwendet, um eine Person mithilfe des AND-Vorgangs nachzuschlagen. <br/>Unterstützte Attribute sind: `id`, `email`, `sfdcAccountId`, `sfdcContactId`, `sfdcLeadId` `sfdcLeadOwnerId`, benutzerdefinierte Attribute (nur Typ „String“ und „Integer„), `email` |  |
| `persons` | Array von Objekten | Ja | Liste der Name-Wert-Paare für das Attribut der Person | – |

Erforderliche Berechtigungen sind `Read-Write Lead`.

### Beispiel für Personen

#### Anfrage

`POST /subscriptions/{munchkinId}/persons`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "priority": "high",
   "partitionName": "EMEA",
   "dedupeFields": {
      "field1": "email",
      "field2": "firstName"
   },
   "persons":[
      {
         "email": "brooklyn.parker@karnv.com",
         "firstName": "Brooklyn",
         "lastName": "Parker",
         "company": "Karnv"
      },
      {
         "email": "johnny.neal@yvu30.com",
         "firstName": "Johnny",
         "lastName": "Neal",
         "company": "Acme Inc"
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: WOUBf3fHJNU6sTmJqLL281lOmAEpMZFw`

### Benutzerdefinierte Objekte

Verwenden Sie diesen Endpunkt, um benutzerdefinierte Objektdatensätze zu upsertieren.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/customobjects/{customObjectAPIName}` |

#### Kopfzeilen

| Schlüssel | Wert |
| --- | --- |
| `Content-Type` | application/json |
| `X-Mkto-User-Token` | {accessToken} |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| `priority` | Zeichenfolge | Nein | Priorität der Anfrage: normal, hoch | Normal |
| `dedupeBy` | Zeichenfolge | Nein | Zu deduplizierende Attribute für: dedupeFields, marketoGUID | deduplizierte Felder |
| `customObjects` | Array von Objekten | Ja | Liste der Name-Wert-Paare für das Attribut des Objekts. | – |

Erforderliche Berechtigungen sind `Read-Write Custom Object`.

Wenn in der Anfrage ein Verknüpfungsfeld zu einer Person angegeben ist und diese Person nicht vorhanden ist, werden mehrere weitere Zustellversuche unternommen. Wenn diese Person während des Wiederholungsfensters (65 Minuten) hinzugefügt wird, ist die Aktualisierung erfolgreich. Wenn beispielsweise das Verknüpfungsfeld `email` für Person lautet und Person nicht vorhanden ist, werden weitere Zustellversuche unternommen.

### Beispiel für benutzerdefinierte Objekte

#### Anfrage

`POST /subscriptions/{munchkinId}/customobjects/{customObjectAPIName}`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "dedupeBy": "dedupeFields",
   "priority": "high",
   "customObjects": [
      {
         "email": "brooklyn.parker@karnv.com",
         "vin": "20UYA31581L000000",
         "make": "BMW",
         "model": "3-Series 330i",
         "year": 2003
      },
      {
         "email": "johnny.neal@yvu30.com",
         "vin": "19UYA31581L000000",
         "make": "BMW",
         "model": "3-Series 325i",
         "year": 1989
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: WOUBf3fHJNU6sTmJqLL281lOmAEpMZFw`

### Firmen

Verwenden Sie diesen Endpunkt, um Firmendatensätze zu synchronisieren. Es unterstützt Vorgänge zum Erstellen, Aktualisieren und Aktualisieren mit Deduplizierung nach externer Unternehmens-ID oder interner Marketo-ID.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/companies` |

#### Kopfzeilen

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| `Content-Type` | application/json | Ja |
| `X-Mkto-User-Token` | {accessToken} | Ja |
| `X-Correlation-Id` | Beliebige Zeichenfolge (maximale Länge 255 Zeichen) | Nein |
| `X-Request-Source` | Beliebige Zeichenfolge (maximale Länge 50 Zeichen) | Nein |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| `action` | Zeichenfolge | Nein | Synchronisierungsaktion: `createOnly`, `updateOnly` oder `createOrUpdate` | `createOrUpdate` |
| `dedupeBy` | Zeichenfolge | Nein | Feld für Deduplizierung: `dedupeFields` oder `idField` (Groß-/Kleinschreibung wird nicht beachtet). Für `createOnly` und `createOrUpdate` ist nur `dedupeFields` zulässig. Für `updateOnly` sind beide zulässig. | `dedupeFields` |
| `input` | Array von Objekten | Ja | Liste der Name-Wert-Paare für Firmenattribute. Akzeptiert den JSON-Schlüssel `input` oder `companies`. | – |

Jedes Unternehmensobjekt im Array `input` unterstützt die folgenden Felder:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| `externalCompanyId` | Zeichenfolge | bedingt | Externe Unternehmenskennung. Erforderlich, wenn `dedupeBy` `dedupeFields` ist. Nicht zulässig, wenn `dedupeBy` `idField` ist. |
| `id` | Lang | bedingt | Interne Marketo-Unternehmens-ID. Erforderlich, wenn `dedupeBy` `idField` und `action` `updateOnly` ist. Nicht zulässig, wenn `dedupeBy` `dedupeFields` ist. |
| `company` | Zeichenfolge | Nein | Firmenname. |
| (beliebiges Feld) | Beliebig | Nein | Zusätzliche standardmäßige oder benutzerdefinierte Unternehmensfelder gemäß Definition von [Firmen beschreiben](companies.md). Bei Feldnamen wird nicht zwischen Groß- und Kleinschreibung unterschieden. |

Erforderliche Berechtigungen sind `Read-Write Company`.

### Beispiel für Unternehmen

#### Anfrage

`POST /subscriptions/{munchkinId}/companies`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "action": "createOrUpdate",
   "dedupeBy": "dedupeFields",
   "input": [
      {
         "externalCompanyId": "ext-company-001",
         "company": "Acme Corporation",
         "industry": "Technology",
         "numberOfEmployees": 5000,
         "annualRevenue": 100000000
      },
      {
         "externalCompanyId": "ext-company-002",
         "company": "Globex Industries",
         "industry": "Manufacturing",
         "numberOfEmployees": 1200
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: WOUBf3fHJNU6sTmJqLL281lOmAEpMZFw`

### Beispiel für eine Aktualisierung nach ID durch Unternehmen

```json
{
   "action": "updateOnly",
   "dedupeBy": "idField",
   "input": [
      {
         "id": 12345,
         "company": "Acme Corporation (Renamed)",
         "numberOfEmployees": 5500
      }
   ]
}
```

### Validierungsregeln für Unternehmen

| Regel | Detail |
| --- | --- |
| Aktion | Muss eines der folgenden sein: `createOnly`, `updateOnly`, `createOrUpdate`. Von Schreibweise abhängig. |
| deduplizieren nach | Muss `dedupeFields` oder `idField` sein (Groß-/Kleinschreibung wird nicht beachtet). Die Standardeinstellung ist `dedupeFields`. |
| deduplizierenNach + Aktion | `createOnly` und `createOrUpdate` lassen nur `dedupeFields` zu. `updateOnly` erlaubt sowohl `dedupeFields` als auch `idField`. |
| Wenn `dedupeBy=dedupeFields` | Jede Firma muss über `externalCompanyId` verfügen. Feld `id` darf nicht vorhanden sein. |
| Wenn `dedupeBy=idField` | Jede Firma muss über `id` verfügen. Feld `externalCompanyId` darf nicht vorhanden sein. |
| `input` / `companies` | Darf nicht null oder leer sein. |
| Max. Objekte pro Anfrage | 1,000 |

### Programmmitglieder (synchronisieren)

Endpunkt, der zum Synchronisieren des Programmmitgliedsstatus, Hinzufügen von Leads zu Programmen oder Aktualisieren ihres Programmstatus verwendet wird.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/programmembers` |

#### Kopfzeilen

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| Inhaltstyp | application/json | Ja |
| x-moto-user-token | {accessToken} | Ja |
| x-correlation-id | Beliebige Zeichenfolge (maximale Länge 255 Zeichen) | Nein |
| x-request-Source | Beliebige Zeichenfolge (maximale Länge 50 Zeichen) | Nein |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| Programme | Array von Objekten | Ja | Liste der Programmvorgänge. Jeder gibt ein Programm, einen Zielstatus und die Leads zur Synchronisierung an. | – |

Jedes Objekt im Array `programs` enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| programId | Lang | Ja | Die Marketo-Programm-ID. Muss eine positive Ganzzahl sein. |
| status | Zeichenfolge | Ja | Der festzulegende Status des Programmmitglieds, z. B. `"Member"` oder `"Influenced"`. Akzeptiert den JSON-Schlüssel `statusName` oder `status`. Der Wert darf nicht `"Not in Program"` sein. Verwenden Sie stattdessen den Löschendpunkt . |
| Mitglieder | Array von Objekten | Ja | Liste der Lead-Verweise, die dem Programm hinzugefügt oder aktualisiert werden sollen. Akzeptiert den JSON-Schlüssel `input` oder `members`. |

Jedes Objekt im Array `members` enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| leadId | Lang | Ja | Die Marketo Lead-ID. |
| (beliebiges Feld) | Beliebig | Nein | Zusätzliche benutzerdefinierte Programmteilnehmerfelder. Bei Feldnamen wird nicht zwischen Groß- und Kleinschreibung unterschieden. |

Erforderliche Berechtigungen sind `Read-Write Lead`.

### Beispiel für die Synchronisierung von Programmmitgliedern

#### Anfrage

`POST /subscriptions/{munchkinId}/programmembers`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "programs": [
      {
         "programId": 1001,
         "status": "Member",
         "members": [
            {
               "leadId": 10001
            },
            {
               "leadId": 10002
            }
         ]
      },
      {
         "programId": 1002,
         "status": "Influenced",
         "members": [
            {
               "leadId": 10003
            }
         ]
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: e3d92152-0fb1-444a-8f8f-29d5a2338598`

### Programmmitglieder synchronisieren Validierungsregeln

| Regel | Detail |
| --- | --- |
| Programme | Darf nicht null oder leer sein. |
| programId | Erforderlich. Muss eine positive Ganzzahl sein. |
| status | Erforderlich. Darf nicht leer sein. Darf nicht `"Not in Program"` sein (ignoriert Groß-/Kleinschreibung). Verwenden Sie stattdessen den Endpunkt „delete“. |
| Mitglieder | Darf nicht null oder leer sein. |
| leadId | Erforderlich für jedes Element im Eingabe-Array. |
| Max. Leads pro Anfrage | Insgesamt 1.000 Mitglieder in allen Programmen. |

### Programmmitglieder (Löschen)

Endpunkt zum Entfernen von Leads aus Programmen. Dadurch wird der Mitgliedschaftsstatus des Leads auf `"Not in Program"` gesetzt und das Mitglied aus diesem Programm entfernt.

>[!NOTE]
>
>Dieser Endpunkt verwendet POST anstelle von DELETE, da die Anfrage einen JSON-Hauptteil mit strukturierten Daten erfordert.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/programmembers/delete` |

#### Kopfzeilen

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| Inhaltstyp | application/json | Ja |
| x-moto-user-token | {accessToken} | Ja |
| x-correlation-id | Beliebige Zeichenfolge (maximale Länge 255 Zeichen) | Nein |
| x-request-Source | Beliebige Zeichenfolge (maximale Länge 50 Zeichen) | Nein |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| Programme | Array von Objekten | Ja | Liste der Vorgänge zum Löschen von Programmen. Jeder gibt ein Programm und die zu entfernenden Leads an. | – |

Jedes Objekt im Array `programs` enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| programId | Lang | Ja | Die Marketo-Programm-ID. Muss eine positive Ganzzahl sein. |
| Mitglieder | Array von Objekten | Ja | Liste der Lead-Referenzen, die aus dem Programm entfernt werden sollen. Akzeptiert den JSON-Schlüssel `input` oder `members`. |

Jedes Objekt im Array `members` enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| leadId | Lang | Ja | Die Marketo Lead-ID. |

Erforderliche Berechtigungen sind `Read-Write Lead`.

### Beispiel zum Löschen von Programmmitgliedern

#### Anfrage

`POST /subscriptions/{munchkinId}/programmembers/delete`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "programs": [
      {
         "programId": 1001,
         "members": [
            {
               "leadId": 10001
            },
            {
               "leadId": 10002
            }
         ]
      },
      {
         "programId": 1002,
         "members": [
            {
               "leadId": 10003
            }
         ]
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890`

### Programmmitglieder löschen Validierungsregeln

| Regel | Detail |
| --- | --- |
| Programme | Darf nicht null oder leer sein. |
| programId | Erforderlich. Muss eine positive Ganzzahl sein. |
| Mitglieder | Darf nicht null oder leer sein. |
| leadId | Erforderlich für jedes Element im Eingabe-Array. |
| Max. Leads pro Anfrage | Insgesamt 1.000 Mitglieder in allen Programmen. |

### Listen (zu Liste hinzufügen)

Endpunkt zum Hinzufügen von Leads zu einer statischen Liste. Leads werden anhand ihrer Marketo-Lead-ID identifiziert.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/lists` |

#### Kopfzeilen

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| `Content-Type` | application/json | Ja |
| `X-Mkto-User-Token` | {accessToken} | Ja |
| `X-Correlation-Id` | Beliebige Zeichenfolge (maximale Länge 255 Zeichen) | Nein |
| `X-Request-Source` | Beliebige Zeichenfolge (maximale Länge 50 Zeichen) | Nein |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| `listId` | Lang | Ja | Die statische Marketo-Listen-ID. Muss eine positive Ganzzahl sein. | – |
| `leads` | Array von Objekten | Ja | Liste der Lead-Verweise, die der Liste hinzugefügt werden sollen. Akzeptiert den JSON-Schlüssel `input` oder `leads`. | – |

Jedes Objekt im Eingabe-Array enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| `leadId` | Lang | Ja | Die Marketo Lead-ID. Akzeptiert den JSON-Schlüssel `leadId` oder `id`. |

Erforderliche Berechtigungen sind `Read-Write Lead`.

### Beispiel für Listen, die zu einer Liste hinzugefügt werden

#### Anfrage

`POST /subscriptions/{munchkinId}/lists`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "listId": 1001,
   "leads": [
      {
         "leadId": 10001
      },
      {
         "leadId": 10002
      },
      {
         "leadId": 10003
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: WOUBf3fHJNU6sTmJqLL281lOmAEpMZFw`

### Listen zu Validierungsregeln für Listen hinzufügen

| Regel | Detail |
| --- | --- |
| listId | Erforderlich. Muss eine positive Ganzzahl sein (> 0). |
| Leads | Erforderlich. Darf nicht null oder leer sein. |
| leadId | Erforderlich für jeden Lead im Eingabe-Array. |
| Max. Leads pro Anfrage | Insgesamt 1.000 Leads im Eingabe-Array. |

### Listen (aus Liste entfernen)

Endpunkt zum Entfernen von Leads aus einer statischen Liste. Leads werden anhand ihrer Marketo-Lead-ID identifiziert.

>[!NOTE]
>
>Dieser Endpunkt verwendet POST anstelle von DELETE, da die Anfrage einen JSON-Hauptteil mit strukturierten Daten erfordert.

| Methode | Pfad |
| --- | --- |
| POST | `/subscriptions/{munchkinId}/lists/remove` |

#### Kopfzeilen

| Schlüssel | Wert | Erforderlich |
| --- | --- | --- |
| `Content-Type` | application/json | Ja |
| `X-Mkto-User-Token` | {accessToken} | Ja |
| `X-Correlation-Id` | Beliebige Zeichenfolge (maximale Länge 255 Zeichen) | Nein |
| `X-Request-Source` | Beliebige Zeichenfolge (maximale Länge 50 Zeichen) | Nein |

#### Anfragetext

| Schlüssel | Datentyp | Erforderlich | Wert | Standardwert |
| --- | --- | --- | --- | --- |
| `listId` | Lang | Ja | Die statische Marketo-Listen-ID. Muss eine positive Ganzzahl sein. | – |
| `leads` | Array von Objekten | Ja | Liste der Lead-Referenzen, die aus der Liste entfernt werden sollen. Akzeptiert den JSON-Schlüssel `input` oder `leads`. | – |

Jedes Objekt im Eingabe-Array enthält:

| Schlüssel | Datentyp | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| `leadId` | Lang | Ja | Die Marketo Lead-ID. Akzeptiert den JSON-Schlüssel `leadId` oder `id`. |

Erforderliche Berechtigungen sind `Read-Write Lead`.

### Beispiel für das Entfernen von Listen aus einer Liste

#### Anfrage

`POST /subscriptions/{munchkinId}/lists/remove`

#### Kopfzeilen

`Content-Type: application/json`
`X-Mkto-User-Token: {accessToken}`

#### Textkörper

```json
{
   "listId": 1001,
   "leads": [
      {
         "leadId": 10001
      },
      {
         "leadId": 10002
      }
   ]
}
```

#### Antwort

`HTTP/1.1 202`
`X-Request-ID: e3d92152-0fb1-444a-8f8f-29d5a2338598`

### Listen werden aus den Regeln für die Listenvalidierung entfernt

| Regel | Detail |
| --- | --- |
| listId | Erforderlich. Muss eine positive Ganzzahl sein (> 0). |
| Leads | Erforderlich. Darf nicht null oder leer sein. |
| leadId | Erforderlich für jeden Lead im Eingabe-Array. |
| Max. Leads pro Anfrage | Insgesamt 1.000 Leads im Eingabe-Array. |

## Beschränkungen

Die Datenaufnahme-API hat die folgenden Leitplanken:

- Maximale Anfragengröße: 1 MB
- Maximale Anzahl von Objekten pro Anfrage für jeden Objekttyp: 1.000
- Maximale Anforderungen pro Sekunde für jede Client-ID: 5.000
- Maximale Anzahl an Objekten pro Tag: 10.000.000

Diese Beschränkungen gelten einheitlich für Personen, benutzerdefinierte Objekte, Unternehmen, Programmmitglieder und Listen. Für Programmteilnehmer ist „Objekte pro Anfrage“ die Gesamtzahl der Lead-Referenzen in allen Programmen in einer einzigen Anfrage. Bei Listen ist „Objekte pro Anfrage“ die Anzahl der Lead-Referenzen im Eingabe-Array.

## Datenaufnahme-API und REST-API im Vergleich

Die Datenaufnahme-API unterscheidet sich von anderen Marketo-REST-APIs wie folgt:

- Übergeben Sie das Zugriffstoken in der Kopfzeile `X-Mkto-User-Token`.
- `mkto-ingestion-api.adobe.io`-Domain verwenden.
- URL-Pfad mit `/subscriptions/MunchkinId` beginnen.
- Verwenden Sie keine Abfrageparameter.
- Ein erfolgreicher Aufruf gibt den Status 202 und einen leeren Antworttext zurück.
- Ein fehlgeschlagener Aufruf gibt einen Nicht-202-Status und einen Antworttext zurück, der `{ "error_code" : "Error Code", "message" : "Message" }` enthält.
- Die Kopfzeile `X-Request-Id` gibt die Anfrage-ID zurück.
