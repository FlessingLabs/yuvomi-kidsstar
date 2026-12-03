# Changelog

## 1.0.1 – 2026-12-03

- **Läuft wieder mit Yuvomi ab 2.88:** Seit 2.88 dürfen Module von Yuvomi nur noch `/api.js`, `/i18n.js` und `/utils/html.js` importieren. Der Import von `/utils/page-layout.js` und `/utils/toast-show.js` ließ das Modul nicht laden („error loading dynamically imported module“), danach schaltete Yuvomi es ab. Seitenkopf und Rückmeldungen kommen jetzt aus `module/lib/yuvomi-ui.js` (Toasts weiter über Yuvomis eigene Anzeige). Ein Test verhindert solche Importe künftig. Geprüft mit Yuvomi 2.98.0; ältere Versionen funktionieren weiter.

## 1.0.0 – 2026-12-03

Erste Version, geprüft mit Yuvomi 2.86.0 und 2.98.0.

* Aktionen mit Vorlagen, Wochentagen, Häufigkeit pro Tag und optionaler Elternbestätigung.
* Sterne-Journal mit Gutschrift, Bonus, Korrektur, Reservierung, Einlösung, Freigabe und Rücknahme; kein negativer verfügbarer Stand.
* Sterneshop mit Bildern, Verfügbarkeit und Freigabe je Kind; Wünsche der Kinder; Sparziel.
* Einlösen mit Momentaufnahme von Preis und Titel, Genehmigung, Übergabe.
* Flurtablet „Wer bist du?“: Gerätekopplung und Widerruf, Bildkacheln (Foto oder Symbol), optionaler Bildcode mit Sperre, Profilwechsel, Leerlauf-Timeout.
* Dashboard-Kachel, Einstellungsblatt, Deutsch und Englisch.
* Dienst mit versionierten Migrationen (Schema 2), Sicherung und Wiederherstellung (`src/backup.js`).
