# Portau Solver

Unofficial, fan-made solver for **Portau**, the card minigame in Warframe.
It is a single HTML page: it reads the table from a shared screen (or a pasted screenshot) and suggests the best move.

> **Use at your own risk.** This tool is not affiliated with, endorsed by, or approved by Digital Extremes. Digital Extremes states that any external software used alongside Warframe is used at the player's own risk. The author accepts no responsibility for any consequence of using it, including action taken against your account.

*Italiano più sotto.*

## What it does

- Reads the 13 board slots, both hands, both scores and whose turn it is, directly from the game image.
- Recommends a move, looking several moves ahead with the cards both players are showing.
- Lists every legal move with its immediate points and expected balance.
- Shows what the opponent can do next, and whether a 1-point card trade is worth it.
- Runs entirely in your browser: no install, no account, no API, nothing is uploaded.

It only looks at the screen. It does not read game memory or files, and it does not play for you.

## How to use it

1. Download `Portau Solver EN.html` (English) or `Portau Solver IT.html` (Italian).
2. Open it in Chrome, Edge or Firefox on a PC.
3. Click **Start screen sharing** and pick the Warframe window, then open a Portau table.
   Alternatively, paste a screenshot with `Ctrl+V`, drop it on the monitor, or upload it.
4. Follow the recommended move. If a card is read wrongly, click it and pick the right one: the page remembers it.

Recommended game settings: borderless windowed mode, 16:9.

## Scoring rules used

| Points | When |
|---|---|
| 2 | The card is not between two occupied slots |
| 4 | The card is between two occupied slots, with unequal gaps on each side |
| 7 | The card is between two occupied slots, with equal gaps on each side |

The deck has 56 cards: 4 suits of 13 plus 4 Jokers. A Joker can go in any empty slot and scores as the correct card would. A player holding the real card for a Joker's slot can swap it for the Joker as their turn (no points; the Joker goes to their hand). A single-card trade costs 1 point, up to 4 times per game, and needs at least 1 point.

Rules follow the [official Portau rules](https://www.warframe.com/en/portau-rules) and the [Warframe wiki](https://wiki.warframe.com/w/Portau).

## Known limitations

- **Layout:** tuned on 16:9 screenshots at 1920×1080. Other aspect ratios may need the *Box calibration* sliders.
- **Points:** read from the screen (tested on a handful of 1080p screenshots). If a score is misread, untick *Read points from the screen* and type it in; the recommended move does not depend on it.
- **Joker swaps:** by default any player holding the right card can swap a Joker, and the swap uses the turn, as the wiki describes. Two options cover other variants (swap does not end the turn; only the opponent's Joker can be swapped). With the second one on, the screen cannot show who placed a Joker, so you set it by clicking its diamond.
- **Stolen Joker:** the solver assumes a swapped Joker goes to the swapper's hand. The published rules do not state this explicitly.
- **Card recognition:** built from a handful of screenshots. Cards or artwork not seen before may be misread the first time; correct them with a click.
- **Trade estimate:** based on the 56-card deck, but cards already traded away are not visible and are not counted.
- **Lookahead:** uses only visible cards. Cards drawn later are unknown, so the expected balance is an estimate.

## Fair play

Please use it only against the in-game opponent. Using a solver against other players is an unfair advantage.

## Credits

Built with the help of [Claude](https://claude.ai) by Anthropic.
Warframe is a trademark of Digital Extremes Ltd. This project contains no game assets.

## License

Released under the MIT License. See the `LICENSE` file.

---

# Portau Solver (Italiano)

Risolvitore non ufficiale, fatto da un fan, per **Portau**, il minigioco di carte di Warframe.
È una sola pagina HTML: legge il tavolo dallo schermo condiviso (o da uno screenshot incollato) e suggerisce la mossa migliore.

> **Da usare a proprio rischio e pericolo.** Questo strumento non è affiliato a Digital Extremes, né da essa approvato. Digital Extremes dichiara che qualunque software esterno usato insieme a Warframe è a rischio del giocatore. L'autore non si assume alcuna responsabilità per le conseguenze del suo utilizzo, compresi eventuali provvedimenti sull'account.

## Cosa fa

- Legge dall'immagine del gioco i 13 slot del tavolo, le due mani, i due punteggi e di chi è il turno.
- Consiglia una mossa guardando diverse mosse avanti con le carte scoperte dei due giocatori.
- Elenca tutte le mosse possibili, con i punti immediati e il bilancio previsto.
- Mostra cosa può fare l'avversario e se conviene lo scambio da 1 punto.
- Funziona tutto nel browser: niente installazione, account o API, nessun dato viene inviato.

Guarda soltanto lo schermo: non legge la memoria o i file del gioco e non gioca al posto tuo.

## Come si usa

1. Scarica `Portau Solver IT.html` (italiano) o `Portau Solver EN.html` (inglese).
2. Aprilo con Chrome, Edge o Firefox su PC.
3. Premi **Avvia condivisione schermo** e scegli la finestra di Warframe, poi apri un tavolo di Portau.
   In alternativa incolla uno screenshot con `Ctrl+V`, trascinalo sul monitor o caricalo.
4. Segui la mossa consigliata. Se una carta è letta male, cliccala e scegli quella giusta: la pagina la memorizza.

Impostazioni consigliate: finestra senza bordi, 16:9.

## Punteggio usato

| Punti | Quando |
|---|---|
| 2 | La carta non sta fra due slot occupati |
| 4 | La carta sta fra due slot occupati, con spazi diversi ai due lati |
| 7 | La carta sta fra due slot occupati, con spazi uguali ai due lati |

Il mazzo ha 56 carte: 4 semi da 13 più 4 Jolly. Il Jolly va in qualunque slot vuoto e fa punti come la carta giusta. Chi ha in mano la carta vera dello slot di un Jolly può scambiarla col Jolly spendendo il turno (senza punti; il Jolly passa in mano a lui). Lo scambio di una carta costa 1 punto, fino a 4 volte a partita, e richiede almeno 1 punto.

Le regole seguono le [regole ufficiali di Portau](https://www.warframe.com/en/portau-rules) e la [wiki di Warframe](https://wiki.warframe.com/w/Portau).

## Limiti noti

- **Layout:** tarato su screenshot 16:9 a 1920×1080. Con altri formati possono servire i cursori di *Calibrazione riquadri*.
- **Punti:** letti dallo schermo (provato su pochi screenshot a 1080p). Se un punteggio è letto male, togli la spunta a *Leggi i punti dallo schermo* e scrivilo a mano; la mossa consigliata non ne dipende.
- **Scambio dei Jolly:** di base chiunque abbia la carta giusta può scambiare un Jolly e lo scambio consuma il turno, come descrive la wiki. Due opzioni coprono le varianti (lo scambio non fa finire il turno; si scambia solo il Jolly dell'avversario). Con la seconda attiva, dallo schermo non si vede chi ha messo un Jolly: lo indichi cliccando il suo rombo.
- **Jolly scambiato:** il solver presume che il Jolly scambiato passi in mano a chi fa lo scambio. Le regole pubblicate non lo dicono esplicitamente.
- **Riconoscimento delle carte:** costruito su pochi screenshot. Carte o illustrazioni mai viste possono essere lette male la prima volta; basta un clic per correggerle.
- **Stima degli scambi:** basata sul mazzo da 56 carte, ma le carte già scambiate non si vedono e non sono contate.
- **Previsione:** usa solo le carte visibili. Le carte pescate dopo sono ignote, quindi il bilancio previsto è una stima.

## Correttezza

Usalo solo contro l'avversario del gioco. Usare un solver contro altri giocatori è un vantaggio sleale.

## Crediti

Realizzato con l'aiuto di [Claude](https://claude.ai) di Anthropic.
Warframe è un marchio di Digital Extremes Ltd. Questo progetto non contiene risorse del gioco.
