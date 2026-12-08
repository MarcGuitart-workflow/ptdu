# PTDU — Planificació Turística de Destinos Urbanos

Repositori de treball de l'assignatura **Planificació Turística de Destinos Urbanos** (UdG, curs 2026-27). Recull els materials de classe, el dossier de recerca de l'Exercici 1 i la bibliografia de treball.

No és un projecte de programari: és un espai de documentació acadèmica. L'entrada principal al treball és `exercicis/exercici-1-bones-practiques/recerca/00-index.md`.

## Estructura

```
.
├── materials/                  Lectures, apunts, informes i notes de recerca (PDF i Markdown)
├── sessions/                   Reserva per a notes de sessió (buida)
├── exercicis/
│   ├── exercici-1-bones-practiques/
│   │   ├── Ejercicio de evaluación 26-27- ... .pdf
│   │   └── recerca/            Dossier, matriu de criteris i bibliografia del cas
│   └── exercici-2/             Reserva (buida)
├── references.bib              Bibliografia sobre visitants, excursionisme i Venècia
├── references.bib.blg          Log de Biber (generat; no versionar)
└── export_...csv               Export de Scopus (265 registres, Venècia)
```

## Estat del treball

| Línia | Estat | Notes |
|---|---|---|
| **Exercici 1 — Camagüey** | Dossier de recerca tancat | Guió de 655 paraules; presentació Beamer al repositori `ptdu.presentacio`; el vídeo no és aquí. Termini: 4/11/2026, 15:00. |
| **Exercici 2** | Pendent | La carpeta només conté `.gitkeep`. |
| **Recerca Venècia / visitants** | En curs | Nota conceptual, `references.bib`, export de Scopus, auditoria a `materials/venecia-auditoria-referencies.md` i comentari en PDF a `materials/venecia-actuacions-overtourism.pdf`. Material encara no versionat. |
| **Sessions** | Pendent | La carpeta només conté `.gitkeep`. |

## Exercici 1: Camagüey

El dossier de `exercicis/exercici-1-bones-practiques/recerca/` conté:

| Fitxer | Contingut |
|---|---|
| `00-index.md` | Índex, estat i resum executiu. |
| `01-requisits-exercici.md` | Requisits de l'enunciat, exclusions i implicacions. |
| `02-criteris-de-seleccio.md` | Criteris ponderats, matriu i full de decisió. |
| `03-candidats.md` | Perfils dels candidats i estat de verificació. |
| `04-fonts.md` | Registre de fonts F01-F44 i protocol de verificació. |
| `05-guio-i-presentacio.md` | Guió en castellà, disseny de diapositives i esquelet LaTeX. |
| `06-produccio-calendari-checklist.md` | Producció, calendari, checklist i riscos. |
| `07-revisio-guio.md` | Revisió editorial i factual del guió. |
| `criteris.csv` | Matriu de puntuació en format full de càlcul. |
| `references-camaguey.bib` | Bibliografia específica del cas. |

Convencions de verificació: **VERIFICAT**, **PARCIAL**, **PENDENT** i **NO VERIFICAT**. Cap dada del vídeo o de les diapositives no s'ha de presentar com a fets si no té font identificable.

## Bibliografia

Hi ha dos fitxers amb abasts diferents:

- **`references.bib`** (arrel): terminologia de visitants, excursionisme, *commuters*, overtourism i Venècia. No conté les fonts de Camagüey.
- **`exercicis/exercici-1-bones-practiques/recerca/references-camaguey.bib`**: fonts de l'Exercici 1 (UNESCO, Torrens Amador, Perera Téllez et al., SEGITTUR, ETC/OMT i apunts del Tema 1).

Tots dos són compatibles amb `biblatex`/Biber. Els accents s'escriuen amb comandes LaTeX per maximitzar la compatibilitat.

## Convencions

- **Llengua:** el dossier i les notes són en català; el guió i el vídeo de l'Exercici 1, en castellà.
- **Noms de fitxer:** descriptius i sense barrejar català i castellà. Els PDF de classe conserven el nom original.
- **Dates:** `dd/mm/yyyy` als documents; ISO 8601 als noms de fitxer generats.
- **Cites:** no citar pàgines ni literals que no s'hagin comprovat. Si falta la font, marcar-ho com a pendent.

## Git i fitxers grans

El repositori té poques versions i molt material encara sense seguiment. El `.gitignore` exclou artefactes de LaTeX/Biber, vídeos, fitxers del sistema i temporals. **Els PDF no s'ignoren per defecte**, perquè poden ser material de consulta rellevant.

Si es decideix no versionar les lectures:

1. Descomenta `materials/*.pdf` al `.gitignore`.
2. Tingues en compte que els PDF ja versionats continuaran al historial.

Per versionar el treball nou:

```bash
git add README.md .gitignore references.bib \
        exercicis/exercici-1-bones-practiques/recerca/references-camaguey.bib \
        exercicis/exercici-1-bones-practiques/recerca/07-revisio-guio.md
git commit -m "Documenta el repositori i separa la bibliografia de Camagüey"
```

## Properes passes

1. Versionar el material nou (materials, bibliografia i export de Scopus) o decidir explícitament què queda fora.
2. Confirmar l'estat del lliurament de l'Exercici 1 i, si cal, tancar les tasques obertes de `06-produccio-calendari-checklist.md`.
3. Decidir si la recerca de Venècia es converteix en un treball propi (Exercici 2 o TFM) i separar-la del dossier de Camagüey.
