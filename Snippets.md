# 🧩 WPEnhancer – Snippets verwenden

WPEnhancer erlaubt dir, eigene PHP-Snippets in dein WordPress-Projekt einzubinden und wiederzuverwenden.

---

## ✨ Eingebaute Snippets

### `WPEnhancer::my_custom_snippet()`

Ein einfacher Beispielsnippet, der einen Text zurückgibt:

```php
<?php echo WPEnhancer::my_custom_snippet(); ?>
```

Ausgabe:

```
Dies ist ein benutzerdefiniertes Snippet!
```

---

## ⚙️ Eigene Snippets hinzufügen

Du kannst neue Methoden in der Klasse `WPEnhancer` definieren, z. B.:

```php
public static function my_second_snippet() {
    return "Hallo von einem neuen Snippet!";
}
```

Dann kannst du es im Theme oder Plugin verwenden:

```php
<?php echo WPEnhancer::my_second_snippet(); ?>
```

---

## 🧠 Best Practices

- Nutze statische Methoden (`public static function`)
- Verwende sprechende Funktionsnamen
- Rückgabe immer als String (für Templates gedacht)
