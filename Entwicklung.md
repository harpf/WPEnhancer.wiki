# 🛠️ WPEnhancer – Entwicklung

Diese Seite beschreibt, wie du das WPEnhancer-Plugin erweitern, testen oder debuggen kannst.

---

## 📁 Projektstruktur

```
WPEnhancer/
├── includes/
│   └── class-wpenhancer.php        # Hauptlogik
├── WPEnhancer.php                  # Haupt-Plugin-Datei
├── README.md
└── docs/
    └── *.md                        # Dokumentation
```

---

## 💡 Einstiegspunkte

- **`class-wpenhancer.php`** – enthält Hauptklasse `WPEnhancer`
- **`register_shortcodes()`** – hier neue Shortcodes registrieren
- **`admin_page()`** – HTML für das Admin-Menü
- **`check_api_token()`** & `handle_jurorid_submission()` – REST API Endpoints

---

## 🔍 Debugging

Aktiviere `WP_DEBUG` in deiner `wp-config.php`:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```

Fehler findest du dann unter:

```
wp-content/debug.log
```

---

## 🚀 Lokale Entwicklung

1. Klone das Repository
2. Erstelle ggf. Symlinks in `wp-content/plugins/`
3. Arbeite im Branch `dev` oder `feature/...`

---

## 🔄 Deployment

Das Plugin kann per ZIP bereitgestellt oder über GitHub Releases verteilt werden.

---

## ✅ Nützliche Funktionen

- `get_user_meta()`, `update_user_meta()` – zur Arbeit mit Benutzerdaten
- `get_option()`, `update_option()` – Plugin-spezifische Einstellungen
