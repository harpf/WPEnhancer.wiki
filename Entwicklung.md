# 🛠️ WPEnhancer – Entwicklung

Diese Seite beschreibt, wie du das WPEnhancer-Plugin erweitern, testen oder debuggen kannst.

---

## 📁 Projektstruktur

```
WPEnhancer/
├── includes/
│   ├── class-wpenhancer-core.php       # Zentrale Initialisierung, Shortcodes, Hooks
│   ├── class-wpenhancer-admin.php      # Admin-Menü & Kompatibilitätsprüfung
│   ├── class-wpenhancer-api.php        # REST API & API-Key-Logik
│   └── class-wpenhancer-usermeta.php   # Benutzerdefinierte Felder (z. B. Juror ID)
├── WPEnhancer.php                      # Haupt-Plugin-Datei (Ladepunkt)
├── docs/                               # Markdown-Dokus (optional)
└── ...
```

---

## 🧱 Strukturprinzip

- **WPEnhancer.php**: Einstiegspunkt, lädt alles
- **Init-Klasse (optional)**: Dient zur Aktivierung/Deaktivierung
- **Core**: Registriert Shortcodes, lädt Admin/API/UserMeta-Module
- **Shortcodes**: Als definierte Map in `WPEnhancer_Core::register_shortcodes()`
- **REST API**: Vollständig gekapselt in `class-wpenhancer-api.php`

---

## 🔄 Shortcodes definieren

Shortcodes werden zentral registriert:

```php
$shortcodes = [
    'my_shortcode' => [],
    'custom_field_display' => [],
    'juror_id' => ['field' => 'juror_id', 'label' => 'Deine Juror ID'],
];
```

Jeder Eintrag wird automatisch an den gemeinsamen Callback übergeben. Damit ist die Erweiterung einfach.

---

## 🧪 Entwicklung & Debug

Aktiviere WP_DEBUG in deiner wp-config.php:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```

Fehler findest du in:
```
wp-content/debug.log
```

---

## 🔐 API-Handling

Die REST API ist modular ausgelagert in `class-wpenhancer-api.php` und nutzt `register_rest_route()` mit Token-Check. Du kannst neue Routen ergänzen oder erweitern.
