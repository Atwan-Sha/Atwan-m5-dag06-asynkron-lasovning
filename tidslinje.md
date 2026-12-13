# Tidslinje: rita vad som händer

Välj snutt 5 och snutt 10. Fyll i tabellerna steg för steg. Skriv vad som ligger i varje del **efter** varje steg.

Förklaring:

- **Anropsstacken** är den kod som körs just nu.
- **Microtask-kön** är promise-callbacks som väntar på att få köra.
- **Task-kön** är timer-callbacks och liknande som väntar på att få köra.
- Regel: när stacken är tom körs först ALLA microtasks, sedan EN task, sedan tomma microtasks igen, och så vidare.

## Snutt 5

| Steg | Vad händer | Stacken | Microtask-kön | Task-kön | Utskrift hittills |
|---|---|---|---|---|---|
| 1 | setTimeout anropas | setTimeout(...) | tom | tom | tom |
| 2 | Promise.resolve().then(...) anropas | Promise.resolve().then(...) |tom | timeout | tom |
| 3 | console.log("sync") | console.log("sync") | promise | timeout | 'sync' |
| 4 | Stacken tom: vad körs först? | console.log("promise") | tom | timeout | 'promise' |
| 5 | Nästa | console.log("timeout") | tom | tom | 'timeout' |

## Snutt 10

| Steg | Vad händer | Stacken | Microtask-kön | Task-kön | Utskrift hittills |
|---|---|---|---|---|---|
| 1 | console.log("1") | console.log("1") | tom | tom | '1' |
| 2 | första setTimeout | setTimeout(...) | tom | tom | tom |
| 3 | Promise.resolve().then(3) | Promise.resolve().then(3) | tom | timeout | tom |
| 4 | andra setTimeout | setTimeout(...) | promise | timeout | tom |
| 5 | console.log("6") | console.log("6") | promise | 2 timeouts | '6' |
| 6 | stacken tom, microtask-kön först | console.log("3") | tom | 2 timeouts | '3' |
| 7 | första tasken | console.log("2") | tom | timeout | '2' |
| 8 | andra tasken |  console.log("4"); Promise.resolve().then(...); | promise | tom | '4' |
| 9 | microtask 5 | console.log("5") | tom | tom | '5' |

## Min förklaring i en mening

Varför kommer en promise-callback före en timer med 0 ms?
För att den är en microtask.
