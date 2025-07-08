# Node Documentation

Vollständige Referenz aller verfügbaren Operationen der Confluence Cloud Node.

## 📋 Unterstützte Operationen

### 📁 Space Operations
| Operation | Beschreibung | API Version |
|-----------|--------------|-------------|
| **Get Spaces** | Alle Spaces abrufen oder suchen | V2 |
| **Get Space** | Details eines spezifischen Space | V2 |
| **Create Space** | Neuen Space erstellen | V2 |
| **Update Space** | Space-Eigenschaften ändern | V2 |
| **Delete Space** | Space löschen | V2 |

### 📄 Page Operations
| Operation | Beschreibung | API Version |
|-----------|--------------|-------------|
| **Get Pages** | Pages mit Filteroptionen auflisten | V2 |
| **Get Page** | Spezifische Page abrufen | V2 |
| **Create Page** | Neue Page erstellen | V2 |
| **Update Page** | Bestehende Page bearbeiten | V2 |
| **Delete Page** | Page löschen | V2 |

### 💬 Comment Operations
| Operation | Beschreibung | API Version |
|-----------|--------------|-------------|
| **Get Comments** | Kommentare für Content abrufen | V2 |
| **Add Comment** | Neuen Kommentar erstellen | V2 |
| **Update Comment** | Bestehenden Kommentar bearbeiten | V2 |
| **Delete Comment** | Kommentar löschen | V2 |

### 🏷️ Label Operations
| Operation | Beschreibung | API Version |
|-----------|--------------|-------------|
| **Get Labels** | Labels für Content abrufen | V2 |
| **Add Labels** | Labels zu Content hinzufügen | V2 |
| **Remove Labels** | Labels von Content entfernen | V2 |

*[Hier würden Sie Ihre vollständige Operations-Tabelle aus der README einfügen]*

## 🔧 API-Kompatibilität

Diese Node unterstützt beide Confluence API-Versionen:

- **V2 API** (bevorzugt) - Moderne, optimierte Endpoints
- **V1 API** (Legacy) - Fallback für ältere Funktionen

Die Node wählt automatisch die beste verfügbare API-Version für jede Operation.

## 💡 Verwendungshinweise

### Batch-Operationen
Für große Datenmengen nutzen Sie Pagination-Parameter:
- `limit`: Anzahl Ergebnisse pro Request
- `cursor`: Für Navigation durch große Resultsets

### Error Handling
Die Node behandelt automatisch:
- Rate Limiting mit exponential Backoff
- Temporäre Verbindungsfehler
- API-Version-Fallbacks

### Content-Formate
- **Storage Format**: Für programmatische Content-Erstellung
- **Atlas Document Format**: Für moderne Confluence-Editoren
- **Wiki Markup**: Legacy-Format (begrenzte Unterstützung)

## 🚫 Nicht unterstützte Operationen?

Falls Sie Confluence API-Endpoints benötigen, die von dieser Node nicht abgedeckt werden:

1. Verwenden Sie die [HTTP Request Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
2. Nutzen Sie Ihre Confluence Cloud API Credentials
3. Referenz: [Confluence Cloud REST API Docs](https://developer.atlassian.com/cloud/confluence/rest/v2/)

## 📚 Weiterführende Ressourcen

- [Workflow Examples](./Workflow-Examples) - Praktische Anwendungsbeispiele
- [Credentials Setup](./Credentials-Setup) - Authentifizierung einrichten
- [Confluence API Dokumentation](https://developer.atlassian.com/cloud/confluence/rest/v2/)