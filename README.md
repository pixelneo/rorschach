# Rorschachův evaluační systém pro Claude Desktop

Profesionální systém promptů pro vyhodnocování Rorschachových protokolů pomocí Exnerova komplexního systému. Určeno pro vyškolené klinické pracovníky.

## Rychlý start

### 1. Připravte soubor s odpověďmi pacienta

Vytvořte textový soubor s odpověďmi pacienta uspořádanými podle tabulí. Viz formát v `examples/example-responses.txt`.

Základní formát:
```
TABULE I
Odpověď 1: [Doslovná odpověď pacienta]
Odpověď 2: [Doslovná odpověď pacienta]

TABULE II
Odpověď 1: [Doslovná odpověď pacienta]
...
```

### 2. Zvolte režim práce

**Automatický režim** (Doporučeno pro přímočaré případy)
- Rychlé, dávkové zpracování
- Kompletní vyhodnocení najednou
- Použijte `rorschach-workflow-auto.md`

**Interaktivní režim** (Pro komplexní/nejednoznačné případy)
- Krok za krokem s upřesňujícími otázkami
- Společné rozhodování o skórování
- Použijte `rorschach-workflow-interactive.md`

### 3. Spusťte vyhodnocení v Claude Desktop

1. Otevřete Claude Desktop
2. Začněte novou konverzaci
3. Zkopírujte a vložte obsah:
   - `rorschach-evaluator-prompt.md` (základní znalostní báze)
   - Vámi zvoleného workflow souboru (auto nebo interaktivní)
4. Poskytněte soubor s odpověďmi pacienta
5. Claude vygeneruje kompletní vyhodnocení

### 4. Uložení výsledků

Vyhodnocení se automaticky ukládají do adresáře `evaluations/` ve formátu:
- Název souboru: `evaluation_[id-pacienta]_[datum].md`
- Obsahuje: Všechny skórovací kódy, strukturní souhrn, konstelace, interpretaci

## Komponenty systému

### Základní soubory
- **rorschach-evaluator-prompt.md** - Znalostní báze Exnerova komplexního systému
- **rorschach-workflow-auto.md** - Automatizovaný workflow vyhodnocení
- **rorschach-workflow-interactive.md** - Interaktivní workflow vyhodnocení

### Příklady
- **examples/example-responses.txt** - Ukázkový protokol pacienta
- **examples/example-evaluation.md** - Ukázkové kompletní vyhodnocení

## Formát vstupního souboru

Každá tabule by měla být jasně označena (TABULE I až TABULE X) s odpověďmi očíslovanými postupně. Uveďte doslovná vyjádření pacienta.

Volitelné informace, které můžete zahrnout:
- Upřesnění lokalizace odpovědí
- Poznámky z dotazování
- Časové údaje
- Pozice karty (vzpřímená/obrácená/otočená)

## Obsah výstupu

Každé vyhodnocení zahrnuje:

1. **Sekvence skórů** - Individuální skórování každé odpovědi
2. **Strukturní souhrn** - Kvantitativní datová tabulka se všemi proměnnými
3. **Konsteláční indexy** - PTI, SCZI, DEPI, CDI, HVI, OBS, S-CON
4. **Interpretační souhrn** - Klinická interpretace uspořádaná podle domén

## Tipy pro nejlepší výsledky

- Poskytněte doslovné odpovědi, když je to možné
- Zahrňte informace z dotazování, jsou-li k dispozici
- Poznamenejte jakékoli neobvyklé testovací podmínky
- Pro nejednoznačné odpovědi použijte interaktivní režim
- Zkontrolujte skórovací rozhodnutí pro zajištění kvality

## Soubory a adresáře

```
rorschach/
├── README.md                            # Tento soubor
├── rorschach-evaluator-prompt.md       # Základní Exnerova znalostní báze
├── rorschach-workflow-auto.md          # Automatizovaný workflow
├── rorschach-workflow-interactive.md   # Interaktivní workflow
├── examples/
│   ├── example-responses.txt           # Ukázkový vstup
│   └── example-evaluation.md           # Ukázkový výstup
└── evaluations/                        # Vaše uložená vyhodnocení
```

## Poznámky pro profesionální použití

Tento systém je určen pro klinické pracovníky vyškolené v administraci Rorschachova testu a Exnerově komplexním systému. Pomáhá se skórováním a interpretací, ale nenahrazuje klinický úsudek. Vždy zkontrolujte vygenerovaná vyhodnocení z hlediska přesnosti a vhodnosti pro klinický kontext.

## Verze

Prvotní vydání - Exnerův komplexní systém (CS)
