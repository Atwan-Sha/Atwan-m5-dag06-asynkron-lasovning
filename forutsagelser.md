# Förutsägelser: asynkron kod

Regler:

1. Titta på snutten i `snuttar/sNN.js` (eller på sidan `index.html`). **Kör den inte än.**
2. Skriv din gissning i tabellen: utskrifterna i den ordning du tror att de kommer, separerade med ` | `.
3. Kör snutten (knappen *Kör*). Skriv vad som faktiskt skrevs ut.
4. Hade du rätt? Skriv en regel med egna ord för varje snutt du gissade fel på.

| Snutt | Min gissning (i ordning) | Faktisk utskrift | Rätt? | Min regel om jag hade fel |
|---|---|---|---|---|
| 1 | 1: Beställer kaffe<br> 2: Läser tidningen<br> 3: Kaffet är klart | samma | ja | | |
| 2 | A<br>C<br>B<br> | samma | ja | |
| 3 | start<br>noll<br>kort<br>lång | samma | ja | |
| 4 | inuti promise<br>then: klart<br>efter | inuti promise<br>efter<br>then: klart | nej | async-microtask körs efter call stack |
| 5 | sync<br>timeout<br>promise | sync<br>promise<br>timeout | nej | microtask(promise) körs innan macrotask(timeout), promise har företrade |
| 6 | först?<br>6<br>7| samma | ja | |
| 7 | fel: slut på mjölk<br>städar | samma | ja | |
| 8 | beställer<br>sätter mig<br>bullen klar<br>kaffet klart | samma | ja | |
| 9 | väntar på båda<br>kaffe<br>bulle | kaffe/bulle i array | nästan | promise.all väntar på båda i samma ordning oavsett timeout, output är ny array |
| 10 | 1<br>6<br>3<br>2<br>4<br>5 | samma | ja | |
| 11 | c<br>ab<br>a | c<br>ab | nej | carry over med nästa .then, skrivs bara ut i console.log på slutet |

## Tre meningar med egna ord

1. JavaScript väntar inte på `setTimeout`, det körs efter den synkrona huvudtråden.
2. En promise har tre tillstånd: pending, fulfilled, rejected
3. `then` körs alltid efter promisen lösts
