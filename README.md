# Ateliér

Kreslení prémiových kostek 32 × 64 do hry Do-Mi-Oh-YEAH! Funguje na počítači i mobilu, celý je v jednom souboru `index.html`.

- Kostka se ukládá jako kód `DMP1.…`, který čte hra (`public/prem.js`). Základ kódu se nesmí změnit jen na jedné straně.
- Co hra zatím neumí, je v kódu navíc v poli `x` a hra ho přeskočí: `f` nové efekty, `d` pohyb teček, `n` popis funkce teček, `l` 3D věc, `y` poznámka pro Yomika (ukáže se v Hotovo po načtení kódu).
- Fotka se převádí přímo v prohlížeči (32 × 64 bodů, 32 barev), nikam se neposílá.
- Rozkreslená kostka je v prohlížeči pod klíčem `dmp1`, vlastní razítka a nastavení pod `atelier2`.
- Adresa hry je nahoře ve skriptu (`GAME`).
- Napojení na Velké Do-Miss je vypnuté (Karel 29. 12. 2026). Poslední verze s ním je commit b208a77.
- Předchozí mobilní verze je v historii repa (commit 707fd10).
