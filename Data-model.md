## Diagram
The complete data model of the Digitaal Omgevingsbeleid can be viewed [here](https://dbdiagram.io/d/61a6491d8c901501c0d9c725)

## Tables
### Ambitie

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | Ja |
| Weblink | Text | | Ja |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |


### Belangen

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| Type | Keuze | 'Nationaal Belang', 'Wettelijke Taak & Bevoegdheid' | Ja |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

### Beleidsregel

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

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
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

### Doel

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

### Gebruikers

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| UUID | UUID | | Ja |
| Gebruikersnaam | Text | | Ja |
| Wachtwoord | Text | | Ja |
| Rol | Text | | ? |
| Email | Text | | ? |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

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
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

### Opgaven

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |

### Themas

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Titel | Text | | Ja |
| Omschrijving | Text | | ? |
| Weblink | Text | | ? |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |
 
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
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |
 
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
 
### Beleidsbeslissing

| Veldnaam | Type | Opmerking | Verplicht |
| --- | --- | --- | --- |
| Eigenaar_1 | UUID | Lijst van Eigenaren | Nee (Tenzij status X) |
| Eigenaar_2 | UUID | Lijst van Eigenaren | Nee (Tenzij status X) |
| Portefeuillehouder_1 | UUID | Lijst van Portefeuillehouders | Nee (Tenzij status X) |
| Portefeuillehouder_2 | UUID | Lijst van Portefeuillehouders | Nee (Tenzij status X) |
| Opdrachtgever | UUID | Lijst van opdrachtgevers | Nee (Tenzij status X) |
| Status | Keuze | (selectie van statussen) | Ja |
| Titel | Text | | Ja |
| Omschrijving_Keuze | Text | | ? |
| Omschrijving_Werking | Text | | ? |
| Aanleiding | Text | | ? |
| Afweging | Text | | ? |
| Provinciaal_Belang | Text | | ? |
| Weblink | Text | | ? |
| Besluitnummer | Text | | ? |
| Tags | Text | | ? |
| WerkingsGebieden | Lijst van koppelingen | | ? |
| BeleidsRegels | Lijst van koppelingen | | ? |
| Verordening | Lijst van koppelingen | | ? |
| Maatregelen | Lijst van koppelingen | | ? |
| Themas | Lijst van koppelingen | | ? |
| Ambities | Lijst van koppelingen | | ? |
| Doelen | Lijst van koppelingen | | ? |
| Belangen | Lijst van koppelingen | | ? |
| Opgaven | Lijst van koppelingen | | ? |
| Begin_Geldigheid | DateTime | | Ja |
| Eind_Geldigheid | DateTime | | Ja |
| *Onderstaande velden worden niet getoond in muteerscherm* | - | - | - |
| ID | Int | | Ja |
| UUID | UUID | | Ja |
| Created_By | Text | | Ja |
| Created_Date | DateTime | | Ja |
| Modified_By | Text | | Ja |
| Modified_Date | DateTime | | Ja |
