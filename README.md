# Trenažér zkoušky mediátora

Interaktivní trenažér písemné části zkoušky zapsaného mediátora (zákon č. 202/2012 Sb., vyhláška č. 277/2012 Sb.) a podklady k ústní části.

## Obsah

| Soubor | Co obsahuje |
|---|---|
| `index.html` | Trenažér: procvičování po okruzích, opakování chyb, zkušební test (60 otázek, 2 hodiny, hranice 45 bodů) |
| `q.json` | 511 otázek s odpověďmi a vysvětlením (data pro trenažér) |
| `zkouska-mediatora-odpovedi.md` | Vypracované odpovědi ke všem 511 otázkám s odkazy na předpisy a zdroje |
| `zkouska-mediatora-ustni-cast-plan.md` | Ústní část: průběh, hodnoticí kritéria, scénář simulace, šablona sebereflexe, učební plán |

## Spuštění

Trenažér načítá data ze souboru `q.json`, proto nefunguje otevřením `index.html` přímo z disku (prohlížeč blokuje načtení souboru). Možnosti:

- **GitHub Pages:** Settings → Pages → Source: *Deploy from a branch*, větev `main`, složka `/ (root)`. Trenažér pak poběží na `https://<uživatel>.github.io/trenazer-zkouska-mediatora/`. Na bezplatném účtu musí být repozitář veřejný.
- **Lokálně:** ve složce repozitáře spusťte `python3 -m http.server` a otevřete http://localhost:8000.

Postup (správné a chybné odpovědi) se ukládá jen v prohlížeči (localStorage).

## Zdroje a upozornění

- Otázky: [Testové otázky k písemné části zkoušky mediátora](https://mediace.justice.cz/wp-content/uploads/2023/06/Testove-otazky-k-pisemne-casti-ZK-MEDI.pdf), Ministerstvo spravedlnosti ČR. Ministerstvo je zveřejnilo bez klíče správných odpovědí. Znění otázek vychází z právního stavu k 1. 1. 2014.
- **Odpovědi nejsou oficiální klíč.** Jsou ověřené proti aktuálnímu znění předpisů (stav k 23. 12. 2026, texty ze zakonyprolidi.cz). Otázky z komunikace, psychologie a sociologie jsou ověřené proti veřejným zdrojům. Odpovědi označené „nejisté“ připouštějí i jiný výklad. U otázek označených „změna práva“ by podle stavu k 1. 1. 2014 byla správná jiná odpověď.
- Ministerstvo testové otázky průběžně aktualizuje, takže u zkoušky se může objevit jiné znění.
- Ústní část: [mediace.justice.cz – ústní část](https://mediace.justice.cz/zkousky-1/ustni-cast-jak-zkouska-probiha/), [hodnoticí arch MSp](https://mediace.justice.cz/wp-content/uploads/2023/06/HA_zk-medi_.pdf).
