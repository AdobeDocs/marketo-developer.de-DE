---
title: MCP-Server für Marketo Engage
description: Erfahren Sie, wie Sie einen KI-Assistenten mit dem Marketo Engage MCP-Server verbinden und Client-Anmeldeinformationen konfigurieren.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2622'
ht-degree: 2%
---

# [!DNL Marketo Engage] MCP-Server

Das Model Context Protocol (MCP) ist ein offener Standard, der KI-Tools mit externen Services verbindet. Der MCP-Server [!DNL Marketo Engage] verbindet Ihren KI-Assistenten mit [!DNL Marketo]. Verwenden Sie diese Seite, um die Verbindung zu konfigurieren und zu überprüfen. Informationen zu Tool-Erkennung, Verfügbarkeitsanforderungen und Beispielen für Marketing-Eingabeaufforderungen finden Sie unter [MCP-Vorgänge und Beispiele für Eingabeaufforderungen](mcp-server-operations.md).

Wenn Ihr KI-Tool den MCP-Server aufruft, verwendet der Server die Anmeldeinformationen in dieser Anfrage, um den entsprechenden REST-API-Aufruf auszuführen. Sie müssen keine Server-seitige Software installieren, bereitstellen oder ausführen.

>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- und Zuverlässigkeitsrisiken birgt. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Anwendungsfälle

Eine Eingabeaufforderung für Ihre Rolle finden Sie unter [Beispiele nach Rolle auffordern](mcp-server-operations.md#prompt-examples).

Der Server bietet Zugriff auf [!DNL Marketo] Daten und Vorgänge. Ihr KI-Assistent verwendet die zurückgegebenen Daten, um Ergebnisse zu analysieren oder einen Workflow zu koordinieren. Zu den Beispielen gehören:

| Rolle | Ziel | Beispiel-Workflow |
| ---- | ---- | ---------------- |
| Marketing-Benutzer | Instanz verstehen | Untersuchen Sie Programme, Ordner, Kanäle und aufgezeichnete Aktivitäten eines Leads. |
| Marketing-Benutzer | Analysieren der Leistung | E-Mail-Interaktion über ein definiertes Berichtsfenster vergleichen und herunterladbaren Bericht vorbereiten. |
| Marketing-Benutzer | Marketing-Assets vorbereiten | Erstellen Sie ein Programm, erstellen Sie eine Audience oder bereiten Sie ein Registrierungsformular zur Überprüfung vor. |
| Administrator | Steuern freigegebener Assets | Überprüfen Sie Programm-Tags, regionale Programmkopien und Smart Lists, die von mehreren Kampagnen verwendet werden, bevor Sie sie ändern. |
| Entwickler | Aktualisieren der Kampagnenkonfiguration | Überprüfen Sie Regeln der Smart List oder Einstellungen für Kampagnenflüsse und wenden Sie eine genehmigte Änderung an. |
| Administrator oder Entwickler | Kombinieren von Daten über Systeme hinweg | Marketing-Aktivität mit CRM-Ergebnissen vergleichen oder eine Lead-Zusammenfassung für ein genehmigtes [!DNL Slack]-Ziel vorbereiten. |

Für den CRM-Zugriff, das [!DNL Slack]-Messaging und die Dateigenerierung sind separate Tools und Berechtigungen in Ihrem KI-Assistenten erforderlich. Es handelt sich nicht um Funktionen, die vom MCP-Server [!DNL Marketo] bereitgestellt werden. Entdecken Sie die verfügbaren Tools, bevor Sie einen Workflow starten, und überprüfen Sie Änderungen und Ziele für die Datenfreigabe, bevor Sie sie genehmigen.

## Was [!DNL Marketo Engage] MCP tut und was nicht

Wenn Sie den Umfang von MCP verstehen, können Sie Erwartungen definieren, bevor Sie Ihr KI-Tool verbinden.

Für **MCP gilt:**

* Ermöglichen des Zugriffs auf [!DNL Marketo] Daten und Funktionen über standardmäßige REST-APIs
* Ausführen von API-Aufrufen in Ihrem Namen mit den Anmeldedaten, die Sie bei jeder Anfrage angeben
* Unterstützung mehrerer gleichzeitiger Benutzer, von denen jeder mit seinen eigenen Anmeldeinformationen verbunden ist
* Aktualisierung des OAuth-Tokens automatisch verarbeiten. Sie müssen den Ablauf von Token nicht verwalten
* Arbeiten Sie in Umgebungen, die durch Mandanten isoliert sind, sodass sich Ihre Daten nie mit der Sitzung eines anderen Benutzers überschneiden

**MCP nicht:**

* Verwenden, Hosten oder Ausführen von KI- oder maschinellen Lernmodellen. Ihr KI-Tool führt die gesamte KI-Verarbeitung durch, nicht den MCP
* Trainieren Sie mit beliebigen Daten, einschließlich Ihrer Kundendaten, oder lernen Sie daraus
* Erzeugt Vorhersagen, Empfehlungen oder Entscheidungen. Die Entscheidungsfindung liegt in der Verantwortung des nachgelagerten KI-Tools oder -Benutzers
* Speichern oder Speichern von Anmeldeinformationen, Anfragedaten oder Sitzungsstatus zwischen Anfragen
* Installation, Bereitstellung und Verwaltung von Server-seitiger Software erforderlich

MCP-Anfragen und -Antworten können Daten auf Lead-Ebene und persönliche Informationen enthalten. Fordern Sie nur die für Ihre Aufgabe erforderlichen Felder an und befolgen Sie die Richtlinien Ihrer Organisation, bevor Sie Daten exportieren oder für einen anderen Service freigeben.

## Voraussetzungen

* Eine [!DNL Marketo]-Instanz mit aktiviertem REST-API-Zugriff
* MCP-Zugriff für Ihre Munchkin-Konto-ID aktiviert
* Administratorzugriff zum Erstellen von API-Anmeldeinformationen in [!DNL Marketo] LaunchPoint
* Ein MCP-kompatibler AI-Client, der Streamable HTTP- und benutzerdefinierte Anfragekopfzeilen unterstützt
* Netzwerkzugriff auf die MCP-Server-URL: `https://marketo-mcp.adobe.io/mcp`

## Marketo-Anmeldedaten abrufen

Sie benötigen die folgenden Werte aus Ihrer [!DNL Marketo]-Instanz:

* **Client-ID**
* **Client Secret** (Client-Geheimnis)
* **Munchkin-Konto-ID**

Wenn Sie bereits über diese verfügen, fahren Sie mit [Konfigurieren Ihres KI-Tools](#configure-your-ai-tool) fort.

### Client-ID und Client-Geheimnis

1. Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**.
1. Wählen Sie Ihren API-Service aus. Wenn Sie noch keinen haben, wählen Sie **[!UICONTROL Neuer]** > **[!UICONTROL Neuer Service]**, wählen Sie **[!UICONTROL Benutzerdefiniert]** als Service-Typ aus und weisen Sie einen dedizierten API-Benutzer zu.
1. Wählen Sie **[!UICONTROL Details anzeigen]** aus und kopieren Sie die Werte **[!UICONTROL Client-ID]** und **[!UICONTROL Client-Geheimnis]**.

### Munchkin-Konto-ID

1. Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**.
1. Kopieren Sie die **[!UICONTROL Munchkin-Konto-ID]**. Das Format ist `XXX-XXX-XXX` und entspricht dem Präfix Ihrer Instanz-URL.

## Konfigurieren Ihres KI-Tools

Die Konfigurationen unterscheiden sich je nach Tool geringfügig. In diesem Abschnitt finden Sie Verbindungsbeispiele für gängige Tools.

>[!TIP]
>
>Um eine Verbindung zu mehreren [!DNL Marketo] Instanzen herzustellen, fügen Sie Ihrer MCP-Konfiguration separate Einträge mit eindeutigen Namen hinzu: `marketo-prod` und `marketo-staging`, jeweils mit den entsprechenden Anmeldeinformationen.

>[!BEGINTABS]

>[!TAB Claude Desktop]

### Claude Desktop/Web {#claude-desktop}

Claude stellt eine direkte Verbindung zum gehosteten MCP-Server her. Sie müssen Node.js nicht installieren, eine Brücke herunterladen oder `claude_desktop_config.json` bearbeiten.

1. Navigieren Sie zu **[!UICONTROL Anpassen]** > **[!UICONTROL Connectoren]**.
1. Select **[!UICONTROL Hinzufügen]** > **[!UICONTROL Benutzerdefinierten Connector hinzufügen]**.
1. Geben Sie `https://marketo-mcp.adobe.io/mcp` ein und wählen Sie dann **[!UICONTROL Weiter]**.
1. Geben Sie einen Connector-Namen ein und wählen Sie **[!UICONTROL Keine Anmeldung]** für die Anmeldemethode.
1. Wählen Sie unter **[!UICONTROL Andere Optionen]** die Option **[!UICONTROL Zusätzliche Kopfzeile hinzufügen]**, blättern Sie zu Benutzerdefinierte Kopfzeile… und fügen Sie jede erforderliche Kopfzeile hinzu:

   | Header | Wert |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | Ihre Client-ID |
   | `X-Marketo-Client-Secret` | Ihr Client-Geheimnis |
   | `X-Marketo-Munchkin-Id` | Ihre Munchkin-Konto-ID |

1. Bestätigen Sie die Angaben mithilfe der Schaltfläche **[!UICONTROL Hinzufügen]**.

Bei Team- und Unternehmensplänen muss ein Eigentümer oder autorisierter Administrator den Connector unter **[!UICONTROL Organisationseinstellungen]** > **[!UICONTROL Connectoren]** hinzufügen, damit Mitglieder eine Verbindung herstellen können. Wenn Claude einen benutzerdefinierten Kopfzeilennamen nicht genehmigt, wenden Sie sich an den anthropischen Support, um die Genehmigung anzufordern.

Nachdem Sie den Connector hinzugefügt haben, aktivieren Sie ihn vom Chat-Composer für jedes Gespräch, in dem Sie ihn verwenden möchten. Siehe die Hilfe zum Remote-MCP-Connector von [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}.

>[!TAB Cursor]

### Cursor {#cursor}

Fügen Sie den Eintrag `marketo` unter `mcpServers` in `~/.cursor/mcp.json` für Ihr Benutzerkonto oder `.cursor/mcp.json` in Ihrem Projektverzeichnis hinzu. Vorhandene Server beibehalten und die Platzhalter für Anmeldeinformationen durch Ihre Werte ersetzen:

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

Vergewissern Sie sich, dass der Server in den MCP-Einstellungen Ihres Clients eingeschaltet ist. Siehe MCP-Hilfe des [Cursors](https://docs.grok.com/build/agents-window/mcp){target="_blank"}.

>[!TAB Claude-Code-CLI]

### Claude-Code (CLI) {#claude-code}

Führen Sie den folgenden Befehl an Ihrem Terminal aus und ersetzen Sie dabei Ihre Anmeldeinformationen:

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

Der Befehl fügt den Server für das aktuelle Projekt und Ihr Benutzerkonto hinzu. Um sie projektübergreifend verfügbar zu machen, fügen Sie `--scope user` hinzu. Um die Verbindung im Claude-Code zu überprüfen, führen Sie `/mcp` aus. Siehe MCP-Hilfe von [Claude Code](https://code.claude.com/docs/en/mcp){target="_blank"}.

Der Befehl speichert die angegebenen Header-Werte in der Client-Konfiguration.

>[!TAB OpenAI-Code]

### OpenAI-Code {#codex}

Fügen Sie `~/.codex/config.toml` Folgendes hinzu, wobei eine vorhandene Konfiguration beibehalten wird:

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Legen Sie `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` und `MARKETO_MUNCHKIN_ID` in der Umgebung des Prozesses fest, der den Codex ausführt. Die Werte in `env_http_headers` sind Umgebungsvariablennamen, keine Anmeldeinformationen.

Starten Sie eine neue Codex-Sitzung und führen Sie `/mcp` aus, um die Verbindung zu überprüfen. Siehe die Codex-MCP-Hilfe von [OpenAI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}.

>[!TAB Gemini-CLI]

### Gemini-CLI

Um den [!DNL Marketo Engage] MCP-Server zu Ihrer Benutzerkonfiguration hinzuzufügen, legen Sie `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` und `MARKETO_MUNCHKIN_ID` in Ihrer Shell-Umgebung fest. Führen Sie dann den folgenden Befehl aus:

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

Die gespeicherten Header-Werte sind Anmeldeinformationen, keine Verweise auf Umgebungsvariablen. Schützen Sie die Konfigurationsdatei und übertragen Sie sie nicht in die Versionskontrolle.

Um stattdessen den Server zu einem Projekt hinzuzufügen, lassen Sie `-s user` weg und führen Sie den Befehl im Projektverzeichnis aus. Um den Server manuell zu konfigurieren, fügen Sie dieselben Server- und Kopfzeilenwerte unter `mcpServers` in `.gemini/settings.json` oder `~/.gemini/settings.json` hinzu.

Starten Sie die Sitzung neu und führen Sie `/mcp` aus, um die Verbindung zu überprüfen. Siehe MCP-Hilfe von [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}.

>[!TAB VS-Code mit GitHub-Copilot]

### VS-Code mit GitHub Copilot {#vscode}

So fügen Sie den Server mithilfe der geführten Einrichtung zu Copilot hinzu:

1. Wählen Sie in einer Copilot-Chat-Sitzung die Copilot-Oberfläche aus.
1. Führen Sie den **[!UICONTROL Chat aus: Öffnen Sie die Anpassungen]** und wählen Sie dann **[!UICONTROL MCP-Server]** > **[!UICONTROL Server hinzufügen]** aus.
1. Geben Sie einen Servernamen ein und `https://marketo-mcp.adobe.io/mcp`.
1. Select **[!UICONTROL HTTP]**, und wählen Sie **[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**.
1. Fügen Sie die drei erforderlichen Kopfzeilen hinzu:

   | Header | Wert |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. Legen Sie die drei Umgebungsvariablen in der Umgebung fest, die VS Code oder den Remote-Host ausführt.
1. Speichern Sie die Konfiguration und starten Sie eine neue Copilot-Sitzung.

Überprüfen Sie alle Eingabeaufforderungen zur Serververtrauensstellung. Bitten Sie dann Copilot, die verfügbaren [!DNL Marketo] Kanäle aufzulisten, um die Verbindung zu überprüfen.

Um den Server ohne das geführte Setup zu konfigurieren, fügen Sie diesen Eintrag zu `mcpServers` in `~/.copilot/mcp-config.json` oder in `$COPILOT_HOME/mcp-config.json` hinzu, wenn Sie `COPILOT_HOME` festlegen. Vorhandene Server beibehalten:

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

Die native Copilot-Konfiguration verwendet `mcpServers`- und `${MARKETO_CLIENT_ID}`-Verweise. Vom Editor verwaltete Dateien wie `.vscode/mcp.json` verwenden das separate `servers`-Format und `${env:MARKETO_CLIENT_ID}`-Verweise. Die Copilot-Konfiguration liest diese Dateien nicht direkt, es können nur geeignete Definitionen weitergeleitet werden. Die beiden Formate dürfen nicht gemischt werden. Siehe die MCP-Konfigurationshilfe des [VS-Codes](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}.

>[!TAB CoPilot Studio]

### CoPilot Studio

Aktivieren Sie die generative Orchestrierung für Ihren Agenten, bevor Sie MCP-Tools hinzufügen. Verwenden Sie einen benutzerdefinierten Connector, um alle drei erforderlichen [!DNL Marketo] Kopfzeilen zu definieren. Die Kopfzeile für den einzelnen API-Schlüssel des MCP-Onboarding-Assistenten liefert nicht alle drei Werte.

Wählen Sie auf der Seite **[!UICONTROL Tools]** Ihres Agenten **[!UICONTROL Tool hinzufügen]** > **[!UICONTROL Neues Tool hinzufügen]** > **[!UICONTROL Benutzerdefinierter Connector]**. Erstellen Sie in Power Apps einen benutzerdefinierten Connector und verwenden Sie den **[!UICONTROL Swagger-Editor]**, um die folgende Definition einzugeben:

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

Speichern oder aktualisieren Sie den Connector und kehren Sie dann zu Copilot Studio zurück. Fügen Sie den Connector zu Ihrem Agenten hinzu und öffnen Sie den Abschnitt **[!UICONTROL Eingaben]** des Connectors. Fügen Sie jede Kopfzeile als Eingabe hinzu und geben Sie ihren Wert aus der Verbindung oder einem gesteuerten Power Fx-Ausdruck an. Geben Sie in der OpenAPI-Definition und den Agentenanweisungen keine Anmeldeinformationen an.

Wenn Sie die OpenAPI-Definition eines vorhandenen Connectors aktualisieren, entfernen Sie den Connector und fügen Sie ihn erneut in jedem Agenten hinzu, der ihn verwendet. Der Agent muss seine Connector-Eingaben aktualisieren, bevor die Änderungen verfügbar sind.

>[!IMPORTANT]
>
>Bei der Unterstützung benutzerdefinierter Copilot Studio-Kopfzeilen traten Probleme bei der Weiterleitung von Kopfzeilennamen auf, die mit `X-` beginnen. Stellen Sie sicher, dass alle drei exakten Marketo-Kopfzeilennamen den Server erreichen. Wenn eine Kopfzeile nicht weitergeleitet wird, wenden Sie sich an den Microsoft-Support. Benennen Sie sie nicht um, da der Marketo-MCP-Server diese Namen erfordert.

Siehe die Hilfe von [Microsoft zum Verbinden eines Agenten mit einem vorhandenen MCP-Server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} und [Hinzufügen benutzerdefinierter Kopfzeilen zu MCP-Connectoren in Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}.

>[!TAB Lean]

### sammeln {#glean}

Um `https://marketo-mcp.adobe.io/mcp` hinzuzufügen, folgen Sie der Hilfe zur Einrichtung des MCP-Servers von [Glean](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}. Überprüfen Sie zunächst den **[!UICONTROL Connectoren]**-Katalog. Für einen benutzerdefinierten oder nicht aufgelisteten Server verwenden Sie **[!UICONTROL Admin Console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Tools vom MCP-Server importieren]**.

Das [Glean-Supportteam muss die unten stehenden benutzerdefinierten Kopfzeilen](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"} konfigurieren. Fügen Sie den Server-Namen, die URL und die erforderlichen Kopfzeilennamen in Ihre Support-Anfrage ein und koordinieren Sie die sichere Handhabung der Werte der Anmeldeinformationen. Eine Standard-API-Schlüsselverbindung allein liefert nicht alle drei Kopfzeilen.

| Header | Wert |
| ------ | ----- |
| `X-Marketo-Client-Id` | Ihre Client-ID |
| `X-Marketo-Client-Secret` | Ihr Client-Geheimnis |
| `X-Marketo-Munchkin-Id` | Ihre Munchkin-Konto-ID |

Nachdem Glean bestätigt hat, dass die Header aktiv sind, testen Sie die Verbindung mit einer schreibgeschützten Anfrage, bevor Sie die Tools anderen Benutzern zur Verfügung stellen.

>[!TAB Weitere Tools]

### Weitere Tools {#other-tools}

Adobe hostet den [!DNL Marketo] MCP-Server und stellt ihn unter einer öffentlichen URL bereit. Jeder MCP-Client, der Remote-Server über einen Streamable HTTP-Transport unterstützt, stellt eine Verbindung dazu her.
Clients, die direkte HTTP-Verbindungen unterstützen, benötigen keine Bridge- oder lokal installierte Server-Software. Wenn Ihr Tool oben nicht aufgeführt ist, verwenden Sie die Verbindungsdetails unten, um es manuell zu konfigurieren.

**Verbindungsdetails:**

| Einstellung | Wert |
| ------- | ----- |
| Transport | HTTP (Streamable HTTP) |
| Server-URL | `https://marketo-mcp.adobe.io/mcp` |

**Authentifizierungskopfzeilen:**

Senden Sie bei jeder Anfrage alle drei Header. Wo Sie die Server-URL und die Header eingeben, hängt von Ihrem Tool ab. Konsultieren Sie daher die MCP-Dokumentation.

| Header | Wert |
| ------ | ----- |
| `X-Marketo-Client-Id` | Ihre Client-ID |
| `X-Marketo-Client-Secret` | Ihr Client-Geheimnis |
| `X-Marketo-Munchkin-Id` | Ihre Munchkin-Konto-ID |

Wenn Ihr Tool eine JSON-Konfiguration akzeptiert, beginnen Sie mit den [Cursor](#cursor)- oder [VS Code](#vscode)-Beispielen und passen Sie die Syntax der Schlüssel und Umgebungsvariablen an das Schema Ihres Tools an.

>[!ENDTABS]

Bitten Sie nach dem Verbinden Ihren KI-Assistenten, den [!DNL Marketo] MCP-Server zu verwenden, um verfügbare Kanäle aufzulisten, ohne Daten zu ändern. Überprüfen Sie den Tool-Aufruf und die Antwort, um zu bestätigen, dass die Anfrage den vorgesehenen Server verwendet und Daten ohne Verbindungs- oder Authentifizierungsfehler zurückgibt.

## Verfügbare Vorgänge {#available-operations}

Verwenden Sie Ihren verbundenen Assistenten, um die aktuellen Tools zu ermitteln, anstatt sich auf eine feste Befehlsliste zu verlassen. Siehe [Verfügbare Vorgänge erkunden](mcp-server-operations.md#supported-operations) für Erkennungsaufforderungen und Client-Berechtigungsbeschränkungen.

Aufgabenorientierte Beispiele für Programme, Kampagnen, Zielgruppen, Formulare und Berichte finden Sie unter [Aufforderungsbeispiele](mcp-server-operations.md#prompt-examples).

## Fehlerbehebung

| Fehler | Ursache | Korrigieren |
| ------- | ------- | ----- |
| &quot;Marketo-Anmeldeinformationen nicht bereitgestellt“ | Mindestens ein Element von `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` oder `X-Marketo-Munchkin-Id` fehlt. | Überprüfen Sie, ob alle Kopfzeilen der Client-Anmeldeinformationen für Marketo in Ihrer Konfiguration vorhanden sind. |
| „401 Nicht autorisiert“ | Ihre Anmeldedaten fehlen, sind ungültig oder abgelaufen. Bei Marketo-Client-Anmeldeinformationen ist die Client-ID oder das Client-Geheimnis falsch. Bei einem IMS-Token ist das Token ungültig oder abgelaufen. | Überprüfen Sie die Anmeldeinformationen für Ihre Authentifizierungsmethode. Überprüfen Sie für die Client-Anmeldeinformationen die **[!UICONTROL Client-ID]** und das **[!UICONTROL Client-Geheimnis]** in **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**. Generieren Sie für ein IMS-Token ein neues Token und aktualisieren Sie die Kopfzeile `Authorization`. |
| „403 Verboten“ | Ihre Anmeldedaten sind gültig, aber Ihre [!DNL Marketo]-Instanz ist nicht für den MCP-Zugriff aktiviert. | Wenden Sie sich an Ihren [!DNL Marketo] MCP-Administrator, um den MCP-Zugriff für Ihre Munchkin-Konto-ID zu aktivieren. |
| „Zu viele Anfragen“ (Ratenlimit) | Sie haben zu viele Anfragen innerhalb eines kurzen Zeitraums oder zu viele Anfragen gleichzeitig gesendet und die API-Beschränkungen Ihrer [!DNL Marketo]-Instanz erreicht. | Reduzieren Sie die Häufigkeit und Anzahl der gleichzeitig gesendeten Anfragen und warten Sie eine kurze Zeit, bevor Sie es erneut versuchen. Verwenden Sie einen dedizierten API-Benutzer, um Ihr Kontingent zu verfolgen und zu verwalten. |
| Verbindungs-Timeout oder Zurückgewiesen | Der MCP-Server ist nicht über das Netzwerk erreichbar. | Bestätigen Sie, dass Sie die Server-URL aus Ihrer Umgebung erreichen können. Überprüfen Sie ggf. die VPN-Anforderungen. |
| Tool-Aufrufe geben leere Ergebnisse zurück | Der API-Benutzer verfügt nicht über die erforderlichen Berechtigungen für den angeforderten Asset-Typ. | Bitten Sie Ihren [!DNL Marketo]-Administrator, die Rolle und die Berechtigungen des API-Benutzers zu überprüfen. |

## Sicherheitsüberlegungen

>[!IMPORTANT]
>
>Verwenden Sie einen dedizierten API-Benutzer in [!DNL Marketo], der nur über die für Ihre Arbeit erforderlichen Berechtigungen verfügt. Verwenden Sie keine Administratorberechtigungen für den API-Zugriff erneut.

* **Anmeldeinformationen pro Anfrage.** Bei jeder Anfrage werden die Client-ID, das Client-Geheimnis und die Munchkin-ID in HTTP-Kopfzeilen übertragen. Der Server speichert keine Kundenanmeldeinformationen.
* **Isolierung mehrerer Mandanten.** Jede Anfrage verwendet einen eigenen Satz von Anmeldeinformationen. Ihre Daten überschneiden sich nicht mit der Sitzung eines anderen Benutzers.
* **Munchkin ID-Zulassungsliste.** Der Server akzeptiert nur Anfragen für genehmigte [!DNL Marketo] Instanzen. Anfragen, die eine nicht autorisierte Munchkin-ID verwenden, werden mit einem 403-Fehler zurückgewiesen.
* **API-Ratenbeschränkungen.** Der MCP-Server übernimmt die API-Ratenbeschränkungen Ihrer [!DNL Marketo]-Instanz. Verwenden Sie einen dedizierten API-Benutzer, um die Kontingentnutzung zu verfolgen und zu verwalten.
* **Anmeldeinformationen außerhalb der Versionskontrolle aufbewahren.** Verwenden Sie die unterstützte geheime Behandlung oder Umgebungsvariablensyntax Ihres Clients. Die Syntax unterscheidet sich je nach Client, und die Shell-Erweiterung in einem Setup-Befehl kann weiterhin literale Anmeldeinformationen in einer Konfigurationsdatei speichern. Schützen Sie persönliche Konfigurationsdateien sowie Repository-Dateien.

## Governance und Datenaufbewahrung

### Umgang mit Anmeldeinformationen

* Der Service behält die Kundenanmeldeinformationen nicht bei, und der Client stellt sie pro Anfrage bereit, was dazu beiträgt, die Offenlegung von Anmeldeinformationen innerhalb des Service zu begrenzen.

### API-Interaktionsmodell

* Verwendung durch Agenten: Agenten verwenden den MCP-Server, um unterstützte Marketo-APIs aufzurufen.
* Ausrichtung des Authentifizierungsmodells: Der Service verwendet dasselbe externe API-Authentifizierungsmodell, das auch für Marketo-APIs dokumentiert ist.

### Authentifizierung und Autorisierung

* Geringste Rechte: Effektive Berechtigungen werden von dem Marketo-API-basierten Benutzer übernommen, der dem LaunchPoint-Service des Kunden zugewiesen ist, wodurch die Verwaltung der geringsten Rechte innerhalb der Marketo-Konfiguration des Kunden ermöglicht wird.
* Keine Server-seitige Token-Persistenz: Der Service vermeidet weiterhin die Server-seitige Speicherung von Kunden-Anmeldeinformationen oder Token.  

### Protokollierung und Überwachung

* Sicherheitsprotokollierung: Strukturierte JSON-Protokolle werden über die Flüssig-Bit-API an Splunk weitergeleitet, wobei Masken für vertrauliche Daten sowie zusätzliche Filter zur Unterstützung der Compliance-Anforderungen bereitgestellt werden.
* Audit-Unterstützung: Diese Kontrollen unterstützen die laufende Überwachung der Service-Verfügbarkeit, sicherheitsrelevanter Ereignisse und der Betriebsqualität.
* Kein Server-seitiger geheimer Speicher: Die MCP-Bereitstellung speichert keine Kundenanmeldeinformationen, und Clients müssen sie pro Anfrage bereitstellen.
* Token-Verarbeitung: Zugriffstoken sind kurzlebig, Token-Antworten sind als nicht gespeichert gekennzeichnet, und Token werden über standardmäßige Autorisierungsmechanismen und nicht über die Übertragung von Abfragezeichenfolgen akzeptiert.
* Rollenbasierter betrieblicher Zugriff: Der Zugriff auf die administrative Bereitstellung wird über Adobe-Infrastrukturrollen und gruppenbasierte Steuerelemente gesteuert, während die Berechtigungen für die Datenebene von der Marketo-API-Benutzerkonfiguration des Kunden übernommen werden.
* Audit und Beobachtbarkeit: Die Sicherheitsprotokollierung, -maskierung, -überwachung und -warnungen werden aktiviert, um Ermittlungen, die Verfolgung des Service-Status und Betriebsaufsichten zu unterstützen.
