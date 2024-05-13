### Vertretungsplan
Es gibt 2 verschiedene Arten den Vertretungsplan aus dem Schulportal zu erhalten, dessen Verfügbarkeit davon abhängt ab, ob ein "Kompletter Vertretungsplan" Button existiert.

![image](https://github.com/alessioC42/lanis-mobile/assets/84250128/d359a1f1-aec0-498c-88c3-5b831998a250)

#### AJAX (Button existiert)
Wenn der Button existiert, dann ist ein AJAX Endpoint exposed, der die Tabelle mit den neuen Daten versorgt. ([bootstrap-table](https://bootstrap-table.com/) hat eine eingebaute ajax-funktion, die hier verwendet wird)
```http
POST https://start.schulportal.hessen.de/vertretungsplan.php

queryParameters: {"a": "my"},
body: "tag=date&ganzerPlan=<true|false>"   (date: dd.MM.yyyy)
Content-Type: "application/x-www-form-urlencoded; charset=UTF-8",
```

```ts
// interface to handle the vplan entries from the sph client (Lanis JSON response)
interface SPHVplanEntry {
  Tag: string;
  Tag_en: string;
  Vertreter?: string;
  Lehrer?: string;
  Stunde: string;
  Klasse?: string;
  Klasse_alt?: string;
  Fach?: string;
  Fach_alt?: string;
  Raum?: string;
  Raum_alt?: string;
  Hinweis?: string;
  Art?: string;
  Hinweis2?: string;
  Lehrerkuerzel?: string;
  Vertreterkuerzel?: string;
  Lerngruppe?: any; // string?
  _hervorgehoben: any[];
}
```