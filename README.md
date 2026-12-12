# Portau Solver

Unofficial, fan-made solver for **Portau**, the card minigame in Warframe.
It is a single HTML page: it reads the table from a shared screen (or a pasted screenshot) and suggests the best move.

> **Use at your own risk.** This tool is not affiliated with, endorsed by, or approved by Digital Extremes. Digital Extremes states that any external software used alongside Warframe is used at the player's own risk. The author accepts no responsibility for any consequence of using it, including action taken against your account.

*Italiano più sotto.*

## What it does

- Reads the 13 board slots, both hands and whose turn it is, directly from the game image.
- Recommends a move, looking several moves ahead with the cards both players are showing.
- Lists every legal move with its immediate points and expected balance.
- Shows what the opponent can do next, and whether a 1-point card trade is worth it.
- Runs entirely in your browser: no install, no account, no API, nothing is uploaded.

It only looks at the screen. It does not read game memory or files, and it does not play for you.

## How to use it

1. Download `Portau Solver EN.html` (English) or `Portau Solver.html` (Italian).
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

A Joker can go in any empty slot. The opponent can steal it by playing the real card for that slot (no points). A single-card trade costs 1 point, up to 4 times per game.

Rules are taken from a community guide, not from an official source.

## Known limitations

- **Layout:** tuned on 16:9 screenshots at 1920×1080. Other aspect ratios may need the *Box calibration* sliders.
- **Points:** scores are not read from the screen. Type them in if you want to see the gap; the recommended move does not depend on them.
- **Joker ownership:** the screen does not show who placed a Joker, and this decides who can steal it. Click a Joker's diamond to switch owner.
- **Stealing a Joker:** whether it uses up the turn is unclear, so it is an option. The solver also assumes you can only steal the opponent's Joker.
- **Card recognition:** built from a handful of screenshots. Cards or artwork not seen before may be misread the first time; correct them with a click.
- **Trade estimate:** assumes 4 cards per rank and 4 Jokers. The real deck composition is not known.
- **Lookahead:** uses only visible cards. Cards drawn later are unknown, so the expected balance is an estimate.

## Fair play

Please use it only against the in-game opponent. Using a solver against other players is an unfair advantage.

## Credits

Built with the help of [Claude](https://claude.ai) by Anthropic.
Warframe is a trademark of Digital Extremes Ltd. This project contains no game assets.

## License

Add the license you choose here (for example MIT).

---

# Portau Solver (Italiano)

Risolvitore non ufficiale, fatto da un fan, per **Portau**, il minigioco di carte di Warframe.
È una sola pagina HTML: legge il tavolo dallo schermo condiviso (o da uno screenshot incollato) e suggerisce la mossa migliore.

> **Da usare a proprio rischio e pericolo.** Questo strumento non è affiliato a Digital Extremes, né da essa approvato. Digital Extremes dichiara che qualunque software esterno usato insieme a Warframe è a rischio del giocatore. L'autore non si assume alcuna responsabilità per le conseguenze del suo utilizzo, compresi eventuali provvedimenti sull'account.

## Cosa fa

- Legge dall'immagine del gioco i 13 slot del tavolo, le due mani e di chi è il turno.
- Consiglia una mossa guardando diverse mosse avanti con le carte scoperte dei due giocatori.
- Elenca tutte le mosse possibili, con i punti immediati e il bilancio previsto.
- Mostra cosa può fare l'avversario e se conviene lo scambio da 1 punto.
- Funziona tutto nel browser: niente installazione, account o API, nessun dato viene inviato.

Guarda soltanto lo schermo: non legge la memoria o i file del gioco e non gioca al posto tuo.

## Come si usa

1. Scarica `Portau Solver.html` (italiano) o `Portau Solver EN.html` (inglese).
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

Il Jolly va in qualunque slot vuoto. L'avversario può rubarlo giocando la carta vera di quello slot (senza punti). Lo scambio di una carta costa 1 punto, fino a 4 volte a partita.

Le regole vengono da una guida della community, non da una fonte ufficiale.

## Limiti noti

- **Layout:** tarato su screenshot 16:9 a 1920×1080. Con altri formati possono servire i cursori di *Calibrazione riquadri*.
- **Punti:** non vengono letti dallo schermo. Inseriscili a mano se vuoi vedere il distacco; la mossa consigliata non ne dipende.
- **Proprietà dei Jolly:** dallo schermo non si vede chi ha messo un Jolly, e da questo dipende chi può rubarlo. Clicca il rombo del Jolly per cambiare proprietario.
- **Furto del Jolly:** non è chiaro se consumi il turno, quindi è un'opzione. Il solver presume inoltre che si possa rubare solo il Jolly dell'avversario.
- **Riconoscimento delle carte:** costruito su pochi screenshot. Carte o illustrazioni mai viste possono essere lette male la prima volta; basta un clic per correggerle.
- **Stima degli scambi:** ipotizza 4 carte per valore e 4 Jolly. La composizione reale del mazzo non è nota.
- **Previsione:** usa solo le carte visibili. Le carte pescate dopo sono ignote, quindi il bilancio previsto è una stima.

## Correttezza

Usalo solo contro l'avversario del gioco. Usare un solver contro altri giocatori è un vantaggio sleale.

## Crediti

Realizzato con l'aiuto di [Claude](https://claude.ai) di Anthropic.
Warframe è un marchio di Digital Extremes Ltd. Questo progetto non contiene risorse del gioco.
