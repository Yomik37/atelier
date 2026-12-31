# Do-Mi-No Ateliér

Kreslení prémiových kostek 32 × 64 do hry Do-Mi-Oh-YEAH! Funguje na počítači i mobilu, celý je v jednom souboru `index.html`.

- Kostka se ukládá jako kód `DMP1.…`, který čte hra (`public/prem.js`). Základ kódu se nesmí změnit jen na jedné straně.
- Co hra zatím neumí, je v kódu navíc v poli `x` a hra ho přeskočí: `f` nové efekty, `d` pohyb teček, `n` popis funkce teček, `l` 3D věc, `y` poznámka pro Yomika (ukáže se v Hotovo po načtení kódu).
- Fotka se převádí přímo v prohlížeči (32 × 64 bodů, 32 barev), nikam se neposílá.
- Dvě části (31. 12. 2026): **Soutěž** (Velké Do-Miss, bez fotky, efektů a 3D; odkaz `?dm=1`) a **Prémiovky** (všechno, posílá se Yomikovi). Kód kostky je stejný, soutěžní má efekty vypnuté.
- Rozkreslená prémiovka je v prohlížeči pod klíčem `dmp1`, soutěžní kostka pod `dmp1s`, naposled otevřená část pod `at_cast`, vlastní razítka a nastavení pod `atelier2`.
- Adresa hry je nahoře ve skriptu (`GAME`).
- Předchozí mobilní verze je v historii repa (commit 707fd10).
