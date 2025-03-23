# 🧩 WPEnhancer – Snippets verwenden

WPEnhancer erlaubt dir, eigene PHP-Snippets in dein WordPress-Projekt einzubinden und wiederzuverwenden.

---

## ✨ Eingebaute Snippets

### `WPEnhancer_Core::my_custom_snippet()`

Ein einfacher Beispielsnippet, der einen Text zurückgibt:

```php
<?php echo WPEnhancer_Core::my_custom_snippet(); ?>
```

Ausgabe:

```
Dies ist ein benutzerdefiniertes Snippet!
```

---

## ⚙️ Eigene Snippets hinzufügen

Füge neue statische Methoden in `class-wpenhancer-core.php` hinzu, z. B.:

```php
public static function my_second_snippet() {
    return "Hallo von einem neuen Snippet!";
}
```

Dann kannst du es im Theme oder Plugin verwenden:

```php
<?php echo WPEnhancer_Core::my_second_snippet(); ?>
```

---

## 🧠 Best Practices

- Verwende statische Methoden (`public static function`)
- Gib die Daten als `string` zurück
- Nutze die Klasse `WPEnhancer_Core` als zentralen Ort
