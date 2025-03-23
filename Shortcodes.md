# 🔤 WPEnhancer – Shortcodes verwenden

Das Plugin stellt verschiedene Shortcodes zur Verfügung, die du in Seiten, Beiträgen oder Widgets verwenden kannst.

---

## 💬 Verfügbare Shortcodes

### `[my_shortcode]`

Gibt einen einfachen HTML-Absatz zurück:

```html
[my_shortcode]
```

Ergebnis:

```html
<p>Dies ist ein benutzerdefinierter Shortcode!</p>
```

---

### `[custom_field_display]`

Zeigt einen benutzerdefinierten Wert aus dem Benutzerprofil an (z. B. Juror ID).

#### Beispiel:

```html
[custom_field_display field="juror_id" label="Deine Juror ID"]
```

> 💡 Du musst eingeloggt sein, damit ein Wert angezeigt wird.

---

### `[juror_id]`

Kurzform des obigen Beispiels, zeigt direkt die Juror ID:

```html
[juror_id]
```

---

## ℹ️ Hinweise

- Die Shortcodes geben HTML aus und können mit CSS angepasst werden.
- Weitere Shortcodes können im Plugin jederzeit ergänzt werden.
- Bei Bedarf können Benutzerrollen berücksichtigt oder Ausgaben lokalisiert werden.
