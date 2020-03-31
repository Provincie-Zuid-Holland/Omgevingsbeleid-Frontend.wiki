### Ambitie

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | Ja |
| Weblink | Text | | Ja |

### Belangen

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| Type | Keuze | 'Nationaal Belang', 'Wettelijke Taak & Bevoegdheid' | Ja |

### Beleidsregel

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |

### Beleidsrelatie

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Van_Beleidsbeslissing | UUID | | Ja |
| Naar_Beleidsbeslissing | UUID | | Ja |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Status | Keuze | 'Open', 'Akkoord', 'NietAkkoord', 'Verbroken' | Ja |
| Aanvraag_Datum | DateTime | | Ja |
| Datum_Akkoord | DateTime | | Nee |

### Doel

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |

### Gebruikers

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| UUID | UUID | | Ja |
| Gebruikersnaam | Text | | Ja |
| Wachtwoord | Text | | Ja |
| Rol | Text | | ? |
| Email | Text | | ? |

### Maatregelen

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Gebied | UUID | | ? |
| Verplicht_Programma | Keuze | 'Ja', 'Nee' | ? |
| Specifiek_Of_Generiek | Keuze | "Gebiedsspecifiek", "Generiek" | ? |
| Weblink | Text | | ? |
| Tags | Text | | ? |
 


