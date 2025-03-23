# 🔐 WPEnhancer REST API – Juror ID setzen

Diese API ermöglicht es, einem bestehenden WordPress-Benutzer eine Juror ID zuzuweisen – z. B. aus Power Automate, PowerShell oder anderen externen Tools.

---

## 📍 Endpoint

**POST**  
`/wp-json/wpenhancer/v1/set-jurorid`

**Beispiel (Staging):**  
```
https://staging.swissbarbecue.ch/wp-json/wpenhancer/v1/set-jurorid
```

---

## 🛡 Authentifizierung

Du musst einen gültigen **API-Key** im Header mitsenden:  
- Header-Name: `x-api-key`  
- Wert: der über die WPEnhancer-GUI generierte Schlüssel

```http
x-api-key: abcdef123456...
```

---

## 📦 Request Body (JSON)

```json
{
  "email": "max@example.com",
  "juror_id": "JUROR-2025-XYZ"
}
```

| Feld      | Typ     | Beschreibung                  |
|-----------|---------|-------------------------------|
| email     | string  | Benutzer-E-Mail im WordPress  |
| juror_id  | string  | Eindeutige Juror-ID           |

---

## ✅ Erfolgreiche Antwort

```json
{
  "message": "Juror ID gespeichert",
  "user_id": 123,
  "juror_id": "JUROR-2025-XYZ"
}
```

---

## ⚠️ Fehlercodes

| Code | Bedeutung                                 |
|------|-------------------------------------------|
| 400  | Fehlende oder ungültige Daten             |
| 401  | API-Key fehlt oder ist ungültig           |
| 404  | Benutzer mit E-Mail nicht gefunden        |

---

## 🔄 Swagger/OpenAPI

Die API ist auch als **OpenAPI YAML** definiert und kann in Swagger UI oder Postman importiert werden.

👉 Datei: [`WPEnhancer_API_Documentation.yaml`](../raw/main/docs/WPEnhancer_API_Documentation.yaml)

Oder direkt testen via [https://editor.swagger.io](https://editor.swagger.io):

1. Datei öffnen
2. Inhalt aus `WPEnhancer_API_Documentation.yaml` hineinkopieren
3. Live testen & validieren

---

## 📌 Weitere Hinweise

- Du kannst den API-Key im WPEnhancer Admin-Bereich generieren
- Die `juror_id` wird als Custom Field beim Benutzer gespeichert (`user_meta`)
- Die REST-API ist standardmäßig für externe Tools wie Power Automate geeignet

---

## ✉️ Kontakt

Bei Fragen oder Integration: [swissbarbecue.ch](https://swissbarbecue.ch)
