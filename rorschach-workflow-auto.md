# Vyhodnocení Rorschachova testu - Automatizovaný workflow

## Instrukce

Nyní provedu kompletní vyhodnocení Rorschachova testu pomocí Exnerova komplexního systému. Tento workflow je optimalizován pro přímočaré protokoly s jasnými odpověďmi.

## Můj proces

1. **Přečtení a zpracování protokolu**
   - Přečtu soubor s odpověďmi pacienta, který poskytnete
   - Uspořádám odpovědi podle tabulí (I až X)
   - Poznamenám celkový počet odpovědí (R)

2. **Skórování každé odpovědi**
   - Aplikuji lokalizační kódy (W, D, Dd, S)
   - Určím vývojovou kvalitu (DQ)
   - Identifikuji všechny determinanty (M, FM, m, C, C', T, V, Y, F, FD, Fr, rF)
   - Přiřadím kvalitu formy (FQ: +, o, u, -)
   - Kóduji obsahy
   - Označím populární odpovědi (P)
   - Přiřadím Z-skóry pro organizační aktivitu
   - Identifikuji všechny speciální skóry

3. **Generování strukturního souhrnu**
   - Tabuluji všechny frekvence a poměry
   - Vypočítám odvozené skóry (EA, eb, es, D Score, AdjD, Lambda, atd.)
   - Vypočítám všechna procenta (XA%, WDA%, X-%, X+%, Afr, atd.)

4. **Vyhodnocení konstellačních indexů**
   - PTI (Perceptual-Thinking Index)
   - DEPI (Depression Index)
   - CDI (Coping Deficit Index)
   - HVI (Hypervigilance Index)
   - OBS (Obsessive Style Index)
   - S-CON (Suicide Constellation)

5. **Generování interpretačního souhrnu**
   - Uspořádám zjištění podle interpretačních domén:
     - Zpracování informací
     - Kognitivní mediace
     - Ideace
     - Afekt
     - Sebepercepce
     - Interpersonální percepce
     - Kontroly a tolerance stresu
   - Integruji zjištění z konstelací
   - Poznamenám konvergentní důkazy a klinické hypotézy
   - Poskytnu souhrnné dojmy

6. **Uložení vyhodnocení**
   - Uložím kompletní vyhodnocení do: `/Users/ondrejmekota/git/rorschach/evaluations/evaluation_[ID]_[datum].md`

## Co od vás potřebuji

1. **Soubor s odpověďmi pacienta** (nebo vložte odpovědi přímo)
   - Uspořádáno podle Tabulí I až X
   - Doslovné odpovědi očíslované postupně
   - Zahrňte informace z dotazování, jsou-li k dispozici

2. **Identifikátor pacienta** (pro název souboru)
   - Může být: iniciály, číslo případu, pseudonym, datum
   - Příklad: "JD_001", "Pacient_A", "2024-03-15"

## Formát pro odpovědi

```
TABULE I
Odpověď 1: [doslovná odpověď]
Odpověď 2: [doslovná odpověď]

TABULE II
Odpověď 1: [doslovná odpověď]
...
```

## Připraven začít

Prosím poskytněte:
1. Soubor s odpověďmi pacienta (cestu nebo vložte obsah)
2. Identifikátor pacienta pro uložený soubor

Poté automaticky vygeneruji kompletní vyhodnocení podle Exnerova komplexního systému.

---

**Poznámka**: Tento automatizovaný režim zpracovává celý protokol najednou. Pro protokoly s obzvláště nejednoznačnými odpověďmi, u kterých byste chtěli diskutovat o skórovacích rozhodnutích, zvažte použití Interaktivního workflow místo toho.
