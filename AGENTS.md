# AGENTS.md – <a projekted neve>

> **Ezt a fájlt neked kell a saját projektedre igazítanod (M0-s issue).** Az ágensek (és az új kollégák) ezt olvassák el először. Rövid, ellenőrizhető szabályok; ha egy szabály sosem számít, töröld. **Az ágens kódja is a tiéd:** a review és a tesztek ugyanúgy kellenek.

## Projekt
- <Mi ez az alkalmazás? Téma, backend címe, szerkezet.>

## Parancsok
- `npm start` – fejlesztői szerver · `npm test` – tesztek · `npm run build` – éles build
- Mielőtt készre jelentesz valamit: **fusson le a teszt és a build**, és a valós eredményt írd le.

## Kódolási szabályok (kiindulás – bővítsd a saját tapasztalatoddal)
- Állapot: `signal`/`computed`/`linkedSignal`; származtatott értéket `computed`-dal állíts elő, nem `effect`-tel.
- Komponens: standalone, `input()`/`output()`/`model()`, `inject()`; sablonban `@if`/`@for` (`track` stabil azonosítóra).
- HTTP: típusos; a `httpResource` `value()`-ja hibaállapotban kivételt dob → `hasValue()`/`error()`. A hibát mutasd meg a felhasználónak.
- Nincs `any`, nincs kézi, egymásba ágyazott `subscribe`; felhasználói tartalmat sosem jelölünk megbízhatónak; token nem `localStorage`-ban.

## Saját szabályaim (legalább 3, valódi tapasztalatból)
1. 
2. 
3. 

## Mit ne csinálj
- Ne telepíts új függőséget kérdés nélkül; ne módosítsd a teszteket csak azért, hogy átmenjenek.
