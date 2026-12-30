# Style guide — La Clessidra

> Documento interno. Non va online, non va linkato da nessuna pagina pubblica.

## Identità del progetto

Sito personale di divulgazione culturale. Ogni pagina risponde a una domanda precisa — su scienze, ambiente, economia, società, storia, filosofia, letteratura, o qualsiasi altro tema. Nessun limite tematico. Tono chiaro e accessibile (livello liceo scientifico come riferimento di semplicità), mai banale — come un bravo professore che racconta, non che recita.

## Standard di riferimento

`economia-contanti-negoziante.html` è il modello da seguire per **ogni** nuova pillola (scelto da Padrone il 26/12/2026). Prima di scrivere, rileggilo (testo e markup) e usalo come metro.

- **Un racconto, non una scheda.** Come in un buon libro di scuola, il pezzo è un piccolo percorso narrativo: parte da una scena della vita quotidiana in cui il lettore si riconosce (il barista che storce il naso davanti alla carta), fa emergere un nodo da sciogliere (ha ragione o no?) e lo scioglie passo dopo passo, con i dati. Mai un'apertura secca con il numero o la definizione.
- **Terra terra.** Esempi concreti e vicini (il caffè da 1,30 euro, la spesa da 20 euro), il lettore chiamato in causa ("tu, dall'altra parte del bancone"), parole semplici. I dettagli precisi (nomi, date, cifre, citazioni) restano, ma servono la storia.
- **Ogni dubbio che il lettore si farebbe trova risposta nel testo** (nel modello: quali sono davvero le spese del contante, che ruolo ha il nero), anche a costo di allungare un po'.
- **Fonti nominate e circostanziate**: titolo, autore o ente, data e link.

## Formato delle pillole

Ogni pagina è una **pillola** che si legge in **5-6 minuti**. Il testo porta il racconto, le applet danno un colpo d'occhio sui concetti che il testo sta passando.

Struttura, in quest'ordine:

1. **La domanda** — titolo in forma di domanda diretta
2. **La risposta breve** — 3-5 frasi nel riquadro, chiare e senza tecnicismi (risposta-box)
3. **Testo** — blocchi di 1-3 paragrafi brevi, separati dalle applet. Ogni paragrafo porta avanti la storia e contiene almeno un fatto concreto
4. **Applet** — **3 o 4**, una per ogni passaggio chiave del racconto
5. **Una frase da portarsi a casa** — chiude il pezzo e riprende la scena iniziale (frase-finale)
6. **Fonti** — puntuali, in fondo (sezione "Fonti dei dati", MAI assente)

## Applet interattive — regole tecniche

**Regola d'oro: chi sta leggendo si ferma un secondo sull'applet e capisce subito, senza perdere il filo.** L'applet dà un'idea visiva e immediata del concetto che il paragrafo appena letto ha spiegato. Non è un gioco da esplorare.

- **Al massimo una scelta** (due o tre pulsanti) oppure nessuna: un grafico fermo va benissimo
- **Pochi elementi**: due o tre barre, una o due curve, al massimo cinque punti. Niente pannelli di testo lunghi dentro l'applet, niente timeline da sfogliare, niente opzioni annidate
- Titolo breve, istruzione di una riga, una frase di commento che cambia con la scelta, didascalia con la fonte
- Solo HTML + CSS + JavaScript vanilla, barre in CSS o grafici in SVG disegnati a mano; niente librerie esterne
- Modelli già pronti nel file di riferimento: `.scelta-riga`/`.scelta-btn` (pulsanti), `.barre`/`.barra-riga` (barre orizzontali), `.curve-svg` (curve in SVG su pannelli sovrapposti con lo stesso asse degli anni)
- Due grandezze messe a confronto devono essere omogenee: entrambe in valori assoluti o entrambe in percentuale, mai un assoluto contro un relativo (Padrone lo considera un inganno). Se sono percentuali, stessa scala nello stesso grafico; se sono grandezze diverse, due pannelli separati, mai due assi sovrapposti. Se due curve vanno in direzioni opposte, il testo dice se una spiega l'altra oppure no

## Stile visivo

- **Sfondo**: bianco `#ffffff`, riquadri delle applet `#f1f4f7` — **testo**: blu notte `#1d2433`, testo secondario `#4a5263` (mai grigio chiaro)
- **Font**: Bricolage Grotesque per titoli e frase finale, Outfit per tutto il resto, da Google Fonts. Niente caratteri con grazie
- **Foglio comune**: ogni pagina carica `clessidra.css` subito prima di `</head>` (dopo il proprio `<style>`), più la favicon `simbolo.svg`. È quel foglio a dare l'aspetto della testata: non duplicarne le regole nella pagina
- **Logo**: `logo.svg` (marchio con scritta) e `simbolo.svg` (solo la clessidra). In cima a ogni articolo il link alla home è `<a href="index.html" class="home-link"><img class="mini-logo" src="logo.svg" alt="La Clessidra"></a>`
- **Icona dell'articolo**: ogni pillola ha un'icona vettoriale propria in `icone/<nome-file-senza-.html>.svg`, 64×64, che rappresenta il contenuto (non la categoria). Stile: illustrazione piatta e geometrica a tinte piene, senza contorni, volume con taglio netto luce/ombra, fondo quadrato arrotondato (rx 10) nel colore della categoria, crema `#fbf3e4`/`#e6d3b3` al posto del bianco, accento `#f2b33d`/`#d4902a`. L'icona compare nel tag in testa all'articolo (`<div class="tag"><img class="icona-tema" src="icone/….svg" alt="">Categoria</div>`) e nella card in home (`<img class="icona" …>`)
- **Layout**: max-width 700px negli articoli

### Tratti da evitare (fanno riconoscere un sito generato da un'IA)

Sfondi crema o color avena, titoli serif grandi o in corsivo, etichette in maiuscoletto o maiuscolo spaziato sopra i titoli ("eyebrow"), numerazioni decorative (01, 02…), bordi colorati sul lato sinistro dei box, testo centrato, separatori a puntini (·), testo grigio chiaro, emoji al posto delle icone, frecce decorative, gradienti viola/indaco, effetti vetro e bagliori. Nelle frasi: niente trattini lunghi (—) usati come pausa, niente formule "non è X, è Y", niente slogan a frasi brevi.

### Registro colori per categoria

Riusa sempre lo stesso colore per la stessa categoria: è il colore del fondo dell'icona, del filetto sopra la card in home, del nome della categoria e di `--accent` nell'articolo (con `--accent-light` = colore schiarito all'85%). Se una pillola introduce una categoria nuova, scegli un colore ben distinto da questi, poi **aggiungi la riga a questa tabella** (nel commit della pillola).

| Categoria | Colore |
|---|---|
| Storia | `#b5452f` |
| Società | `#d07a2c` |
| Lingua | `#c4951c` |
| Economia | `#2f5f9e` |
| Scienze | `#1f8a7a` |
| Ambiente | `#4f8a3a` |
| Fisica | `#2f9db5` |
| Salute | `#b2456e` |
| Neuroscienze | `#7458b0` |
| Demografia | `#8a5f3c` |

## Cosa NON fare

- **Niente muri di testo** — nessun blocco supera 3 paragrafi di fila senza un'applet
- **Niente paragrafi di puro raccordo** — ogni paragrafo deve contenere almeno un fatto, nome, data o citazione specifica; se dice solo "ora vediamo un altro aspetto", va riscritto o tolto
- **Niente applet intercambiabili** — se togliendo il titolo un'applet potrebbe appartenere a qualsiasi altra pillola del sito, non è abbastanza su misura
- **Niente elenchi puntati** come sostituto delle applet — se è una lista di dati, diventa un grafico o un esploratore cliccabile
- **Niente dati senza fonte citata puntualmente** (autore/titolo/anno, non solo il nome dell'ente) — mai, nessuna eccezione
- **Niente animazioni decorative** — ogni applet illustra un concetto preciso del testo
- **Niente applet complicate** — se servono più di pochi secondi per capirla, va semplificata
- **Niente articoli oltre i 6-7 minuti** — se l'argomento è troppo grande, si divide in due pillole

## Processo di produzione (versione automatizzata)

Questo processo gira senza supervisione umana (attività notturna schedulata), quindi il passaggio manuale Gemini Deep Research + NotebookLM è sostituito da ricerca autonoma:

1. **L'argomento** arriva dalla prima riga di `coda-argomenti.txt`.
2. **Ricerca**: fai sempre ricerca web autonoma prima di scrivere, anche per argomenti che sembrano "noti" — è la ricerca che fornisce i dettagli concreti (nomi, date, citazioni dirette) richiesti dallo standard di riferimento sopra, non solo i numeri. Usa più fonti quando possibile, preferisci fonti primarie/autorevoli (istituzioni, riviste scientifiche, enti statistici, testi originali quando reperibili), e riporta sempre la fonte puntuale (autore/titolo/anno) per ogni dato o citazione usata.
3. **Scrittura**: produci l'HTML completo della pillola seguendo la struttura fissa, le regole tecniche e lo standard di riferimento sopra. Prima di committare, rileggi il pezzo chiedendoti: "questa applet potrebbe stare pari pari in un'altra pillola?" — se sì, ripensala.

## Gestione del sito

File da mantenere nel repo:
- `index.html` — home page con tutte le pillole
- `giochi.html` — sezione Giochi, con una card per ogni gioco
- `articoli.json` — metadati di ogni pillola (domanda, risposta breve, sommario per la home, categoria, nome file, data)
- `coda-argomenti.txt` — coda degli argomenti ancora da pubblicare, uno per riga, in ordine
- `style-guide.md` — questo documento, non va online

**Naming convention file pillola:** `categoria-domanda-breve.html` (categoria in minuscolo, poche parole chiave della domanda separate da trattino, senza accenti). Esempi: `scienze-quando-vita.html`, `economia-cos-e-inflazione.html`.

**Formato di `coda-argomenti.txt`:** una riga per argomento, campi separati da `|`: `Categoria|Domanda|Suggerimento`. Il terzo campo (suggerimento) è opzionale e può essere vuoto (`Categoria|Domanda|`): quando presente è una traccia di risposta o un punto di partenza per la ricerca fornito dall'utente, da verificare e approfondire comunque con ricerca autonoma, non da copiare così com'è. La categoria nella coda è quella da usare: se non è già nella tabella colori qui sopra, scegli un colore coerente e aggiungi la riga. Se una riga della coda fosse in un formato vecchio (solo testo, senza `|`), trattala come domanda con categoria da dedurre tu.

**Home page (`index.html`):** lista di tutte le pillole in ordine cronologico inverso (la più recente in cima), un unico flusso senza sezioni per categoria. Ogni voce mostra: domanda, sommario di una riga (campo `sommario` di `articoli.json`, 15-20 parole, non la risposta breve intera), categoria (tag colorato), data, tempo di lettura, link al file.

**Ricerca e filtri in home:** la home ha una barra di ricerca e filtri per tematica e per autore, generati in automatico dalle card. Ogni card deve quindi avere gli attributi `data-categoria` (uguale al testo del tag, senza `#`) e `data-autore` (nome dell'autore che firma, vuoto se non firmata). Il filtro per autore compare da solo quando almeno una card ha `data-autore` compilato. Non ci sono sezioni per tematica: un'eventuale divisione futura sarà per tipo di contenuto (articoli, applet, libri).

**Sezione Giochi:** la home e `giochi.html` hanno sotto la testata la stessa barra `.sezioni` (Articoli, Giochi), da non toccare quando si pubblica una pillola. Ogni gioco è una pagina autonoma `gioco-<nome>.html`, con grafica propria e un link a `giochi.html` in alto, un'icona in `icone/gioco-<nome>.svg` e una card in cima alla griglia di `giochi.html` (colore `#5f6b1e`). I giochi non sono pillole: non vanno in `articoli.json`, nel conteggio degli articoli né tra le card della home, e le regole sulle fonti e sulle applet non si applicano.

**Firma:** ogni nuova voce di `articoli.json` ha anche il campo `"autore"`. La pagina `redazione.html` elenca gli autori (fittizi, dichiarati tali): quando nasce un autore, aggiungi la sua scheda `.autore` lì.

**Link alla home:** in ogni pillola il link in alto è il logo (vedi Stile visivo).

**Checklist prima di fare commit di una nuova pillola:**
- Il pezzo parte da una scena quotidiana e scioglie un nodo, come il modello `economia-contanti-negoziante.html`
- 3 o 4 applet semplici, ognuna leggibile in pochi secondi
- Ogni paragrafo porta avanti il racconto con almeno un fatto concreto, mai riempitivo
- La sezione "Fonti dei dati" è presente, compilata, con autore/titolo/anno puntuali — se manca un dato reale, non pubblicare l'applet corrispondente
- `index.html` aggiornato con la nuova card in cima (con `style="--c:<colore categoria>"`, `data-categoria`, `data-autore`, `<img class="icona" src="icone/….svg">`, tag senza `#` colorato con `style="color:…"`) e contatore articoli incrementato
- `articoli.json` aggiornato con la nuova voce, campo `autore` compreso
- Icona vettoriale dell'articolo creata in `icone/` e usata sia nell'articolo sia nella card in home
- Nome file coerente con la naming convention e non duplicato
- Coerenza stilistica verificata con `economia-contanti-negoziante.html` (classi CSS di base riusate, `clessidra.css` caricato)
