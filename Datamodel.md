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

### Opgaven

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |

### Themas

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
 
### Verordening

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Inhoud | Text | | ? |
| Status | Keuze | (selectie van statussen) | Ja |
| Type | Keuze | 'Hoofdstuk', 'Afdeling', 'Paragraaf', 'Artikel' | Ja |
| Volgnummer | Text | | Ja |
| Werkingsgebied | UUID | | ? |
| Weblink | Text | | ? |
| Eigenaar_1 | UUID | Lijst van Eigenaren | Nee (Tenzij status X) |
| Eigenaar_2 | UUID | Lijst van Eigenaren | Nee (Tenzij status X) |
| Portefeuillehouder_1 | UUID | Lijst van Portefeuillehouders | Nee (Tenzij status X) |
| Portefeuillehouder_2 | UUID | Lijst van Portefeuillehouders | Nee (Tenzij status X) |
| Opdrachtgever | UUID | Lijst van opdrachtgevers | Nee (Tenzij status X) |
 
### Werkingsgebied

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| UUID | UUID | | Ja |
| OBJECTID | Getal | | Ja |
| Werkingsgebied | Text | | Ja |
| PRIMA | Getal | | ? |
| FID | Getal | | ? |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |
 