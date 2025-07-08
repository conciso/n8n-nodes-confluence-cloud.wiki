# Confluence Cloud API Credentials

Schritt-für-Schritt Anleitung zur Einrichtung der Authentifizierung für die Confluence Cloud Node.

## 📋 Voraussetzungen

- Confluence Cloud Account
- Admin-Berechtigung oder API-Token-Erstellung möglich

## 🔑 API Token erstellen (Empfohlen)

### Schritt 1: API Token generieren
1. Gehen Sie zu [Atlassian Account Settings](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Klicken Sie auf **"Create API token"**
3. Vergeben Sie einen Namen: `n8n-confluence-integration`
4. Kopieren Sie den generierten Token (⚠️ nur einmal sichtbar!)

### Schritt 2: In n8n konfigurieren
1. In n8n: **Credentials** → **Add credential** → **Confluence Cloud API**
2. Füllen Sie aus:
   - **Domain**: `https://ihr-unternehmen.atlassian.net`
   - **Email**: Ihre Atlassian Account E-Mail
   - **API Token**: Den kopierten Token einfügen

### Schritt 3: Testen
- Klicken Sie auf **"Test"** um die Verbindung zu prüfen
- ✅ Bei Erfolg: Credentials sind bereit zur Nutzung

## 🔧 Troubleshooting

### ❌ "Unauthorized" Fehler
- **Ursache**: Falsche Credentials
- **Lösung**: 
  - E-Mail-Adresse prüfen (muss mit Atlassian Account übereinstimmen)
  - API Token neu generieren
  - Domain-Format prüfen (mit `https://`)

### ❌ "Forbidden" Fehler
- **Ursache**: Fehlende Berechtigungen
- **Lösung**:
  - Confluence-Zugriff prüfen
  - Space-Berechtigungen vom Admin erfragen
  - Account-Status prüfen

### ❌ "Not Found" Fehler
- **Ursache**: Falsche Domain oder API-Version
- **Lösung**:
  - Domain-URL doppelt prüfen
  - Confluence Cloud (nicht Server) verwenden
  - Netzwerk-Connectivity prüfen

## 🔒 Sicherheits-Tipps

- ✅ API Tokens statt Passwörter verwenden
- ✅ Tokens regelmäßig rotieren (alle 90 Tage)
- ✅ Separate Service-Accounts für Automatisierung
- ✅ Minimale erforderliche Berechtigungen vergeben

## 💡 Erweiterte Konfiguration

### API-Rate-Limits
- Standard: 300 Requests/Minute
- Bei Überschreitung: Automatisches Retry mit Backoff
- Optimierung: Batch-Operationen verwenden

### Legacy Basic Auth
Für ältere Setups möglich, aber API Tokens sind stark empfohlen.