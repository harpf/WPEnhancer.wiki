# 🧩 WPEnhancer – WordPress Snippets & Shortcodes Plugin

Willkommen zur offiziellen **Dokumentation von WPEnhancer** – deinem WordPress-Plugin für benutzerdefinierte Snippets, Shortcodes und REST-APIs. Dieses Wiki begleitet dich durch die Installation, Nutzung und Erweiterung des Plugins.

---

## 📌 Überblick

**WPEnhancer** ist ein leistungsstarkes WordPress-Plugin, das:

- benutzerdefinierte **PHP-Snippets**
- eigene **Shortcodes**
- eine **REST API mit API-Key**
- sowie eine **Kompatibilitätsprüfung** für Plugins wie Elementor & Simple Membership

bereitstellt – alles über ein zentrales Admin-Menü steuerbar.

---

## ✨ Hauptfunktionen

✅ Eigene PHP-Funktionen (Snippets) einbinden  
✅ Eigene Shortcodes verwenden  
✅ GUI zur Snippet/Shortcode-Verwaltung  
✅ REST API mit Token-Absicherung  
✅ Kompatibilitäts-Checks für:

- Elementor (ab Version 3.0.0)
- Simple Membership (ab Version 4.0.0)

---

## 🚀 Schnellstart

👉 **Installation & Aktivierung**  
→ siehe [Installation](Installation)

👉 **Shortcodes nutzen**  
→ siehe [Shortcodes verwenden](Shortcodes)

👉 **Snippets im Code verwenden**  
→ siehe [Snippets verwenden](Snippets)

👉 **REST API (z. B. für Power Automate)**  
→ siehe [API-Dokumentation](API-Dokumentation)

---

## 🔐 API Key generieren

Du kannst direkt im **WPEnhancer Admin-Menü** einen **API-Key generieren**, mit dem du deine REST-API-Calls autorisieren kannst (z. B. in PowerShell, Power Automate oder anderen Tools).  
→ Mehr dazu unter [API-Dokumentation](API-Dokumentation)

---

## 🧰 Entwicklung & Erweiterung

Für Entwickler:innen, die das Plugin anpassen oder erweitern möchten:

- Hauptlogik: `class-wpenhancer.php`
- REST API: `check_api_token()` und `handle_jurorid_submission()`
- Admin GUI: `admin_page()`

→ Mehr Infos in [Entwicklung](Entwicklung)

---

## 🛣 Roadmap

- [ ] Verwaltung benutzerdefinierter Snippets im WP-Admin
- [ ] Snippets pro Benutzerrolle
- [ ] WooCommerce-Integration
- [ ] API Key pro Benutzer

---

## 🤝 Mitwirken

Du möchtest Feedback geben, Funktionen vorschlagen oder direkt zum Code beitragen?  
Eröffne ein **Issue** oder schick einen **Pull Request**.  
→ [Zum GitHub-Repository](https://github.com/dein-username/WPEnhancer)

---

## 👤 Autor

**Jonas Zauner**  
🌐 [swissbarbecue.ch](https://swissbarbecue.ch)  
📄 Lizenz: MIT
