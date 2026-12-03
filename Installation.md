# Installation

⚠️ Mach vor jeder Installation und vor jedem Update eine Sicherung von Shop und Datenbank. Probiere Neues zuerst in einem Test-Shop.

Du brauchst: JTL-Shop ab 5.8.0 und das Template NOVA. Geprüft in einem Demo-Shop mit JTL-Shop 5.8.2.

## Welche Datei?

| Datei | Wofür |
|---|---|
| `MichaThemeV5-plugin-2.4.0.zip` ([Release v2.4.0](https://github.com/MichaelGahnDESIGN/MichaThemeV5_JTL-Shop-5/releases/tag/v2.4.0)) | **Empfohlen.** Begleit-Plugin mit komplettem Template. |
| `michatheme-v5-jtl5-2.4.0.zip` (gleiches Release) | Zum Kopieren von Hand: Template, Begleit-Plugin, Notification Center. |
| `michatheme-v5-jtl-template-2.4.0.zip` ([Release template-v2.4.0](https://github.com/MichaelGahnDESIGN/MichaThemeV5_JTL-Shop-5/releases/tag/template-v2.4.0)) | Nur das Template. |

Zu jeder ZIP-Datei gibt es eine Datei mit der Endung `.sha256` (Prüfsumme). So prüfst du auf dem Mac im Terminal, ob die Datei unverändert ist:

```
shasum -a 256 -c MichaThemeV5-plugin-2.4.0.zip.sha256
```

Es muss `OK` erscheinen.

## Schritt für Schritt (mit Plugin)

1. JTL-Admin: **Plugins, Pluginverwaltung, Hochladen**. ZIP wählen, installieren, aktivieren.
2. Im Plugin den Reiter **Info** öffnen, Karte **Template einrichten**.
3. Haken „Ich habe ein Backup“ setzen, **Template kopieren**, bestätigen. Ein altes Template wird vorher gesichert.
4. **Darstellung, Template, MichaThemeV5** aktivieren. Das machst du selbst.
5. Shop-Cache leeren.

Das Kopieren darf nur der Hauptadministrator.

## Von Hand

ZIP entpacken, Ordner `templates/MichaThemeV5` in `<dein Shop>/templates/` kopieren, Template aktivieren, Cache leeren.
