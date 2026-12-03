# Verifica 01. WhyCode (E:\Dev\WhyCode), 20/10

Comando: `npm test` (tsc + node --test)
Esito build: FALLISCE, 12 errori TypeScript, tutti nella parte "comprensione" (tests/integrazione/comprensione.test.ts e tests/unit/comprensione/modello.test.ts). Esempi: manca `src/condivisi/schemi.js`, nome sbagliato `comprehendiCodice` invece di `comprendiCodice`, `tipoLinguaDaCartella` non definita.
Comando: `node --test "build/tests/**/*.test.js"` sul build esistente
Esito test: 256 test, 254 passano, 2 falliscono (i due file della comprensione).
Git: ultimo commit 9d7212b "Fase 0 completa ... 240 test, collaudo superato". Il kernel (Fase 0) e committato e funziona.
NON COMMITTATO (a rischio): src/comprensione/, tests/fixtures/comprensione/, tests/integrazione/comprensione.test.ts, tests/unit/comprensione/, vendor/ (tree-sitter), modifiche a package.json, tools/golden.ts, tools/whycode.ts.
Il difetto noto del crash process.exit con WASM: non verificato qui, la comprensione non compila.

VERDETTO: Fase 0 (kernel) FINITA E PROVATA (240 test). Fase 1 comprensione INTERROTTA a meta: codice scritto, non compila, 2 file di test rossi, nulla committato.
Primo passo per riprendere: correggere i 12 errori tsc, poi commit.
