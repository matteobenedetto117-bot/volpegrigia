# Style guide — La Clessidra

> Documento interno. Non va online, non va linkato da nessuna pagina pubblica.

## Identità del progetto

Sito personale di divulgazione culturale. Ogni pagina risponde a una domanda precisa — su scienze, ambiente, economia, società, storia, filosofia, letteratura, o qualsiasi altro tema. Nessun limite tematico. Tono chiaro e accessibile (livello liceo scientifico come riferimento di semplicità), mai banale — come un bravo professore che racconta, non che recita.

## Standard di riferimento

`lingua-al-verde-origine.html` è il livello di qualità da eguagliare o superare per **ogni** nuova pillola, non un'eccezione. Prima di scrivere, riletti quel file (testo e markup, non solo l'anteprima) e usalo come metro:

- **4 applet, tutte diverse tra loro e cucite su misura sull'argomento**: una scena SVG animata e cliccabile (la candela dell'asta), un esploratore di ipotesi con una barra di "solidità documentaria" che cambia a ogni selezione, una timeline narrativa con dettaglio ricco per ogni tappa, un confronto multilingua con traduzione letterale. Nessuna di queste è "un grafico a barre" o "uno slider" generico: ognuna racconta una parte diversa della risposta con un meccanismo diverso.
- **Testo denso di dettagli concreti**: nomi di persone, titoli di opere, anni precisi, citazioni dirette virgolettate («la candela è al verde», «nel tempo che abbrucia una piccolissima candela di cera tinta da piede di color verde»). Non frasi di raccordo generiche — ogni paragrafo aggiunge un fatto specifico che altrove non c'è.
- **Fonti nominate e circostanziate**, non solo "Treccani" o "FAO" ma titolo dell'articolo/libro, autore, anno, e quando possibile la citazione esatta che la fonte riporta.

Pagine come `ambiente-meccanizzazione-agricola.html` (applet: un grafico a barre, un confronto a barre orizzontali, uno slider — tutti variazioni dello stesso schema, testo che introduce ma non approfondisce) sono l'esempio di cosa NON ripetere. Non vanno riscritte retroattivamente, ma segnano lo standard precedente da abbandonare.

## Formato delle pillole

Ogni pagina è una **pillola**: si legge in **3-4 minuti** (raramente 5 se l'argomento lo richiede davvero), e la maggior parte del contenuto è visiva e interattiva. Il testo introduce, collega e **approfondisce con dettagli concreti** — le applet mostrano, il testo racconta ciò che l'applet non può mostrare (aneddoti, contesto, citazioni, implicazioni).

Struttura fissa, in quest'ordine:

1. **La domanda** — titolo in forma di domanda diretta
2. **La risposta in 2 righe** — evidenziata, subito visibile (risposta-box)
3. **Testo** — non un minimo indistinto: **5-8 paragrafi brevi in tutto l'articolo** (non 3-4), ognuno max 3-4 righe, mai due consecutivi (sempre separati da almeno un'applet). Più paragrafi = più fatti concreti distribuiti nel pezzo, non riempitivo: se un paragrafo non aggiunge un'informazione nuova, va tolto, non allungato.
4. **Applet / grafici / linee del tempo** — **almeno 3, idealmente 4**, di tipi diversi tra loro e pensate apposta per l'argomento (vedi sezione "Standard di riferimento"), sono il corpo principale
5. **Una frase da portarsi a casa** — chiude il pezzo, in corsivo (frase-finale)
6. **Fonti** — puntuali, con autore/titolo/anno, in fondo (sezione "Fonti dei dati", MAI assente)

**Regola aurea:** se una cosa si può mostrare con un'applet, non si spiega a parole. Ma il testo che resta deve valere la lettura, non essere solo collante.

## Applet interattive — regole tecniche

Sono il cuore di ogni pillola. Ogni pillola ne ha **almeno 3, idealmente 4**, di tipi diversi tra loro e non intercambiabili.

- Solo HTML + CSS + JavaScript vanilla (nessuna libreria esterna tranne Chart.js per i grafici, caricato da CDN come nelle pillole esistenti)
- Canvas API e SVG animato/interattivo sono ammessi e incoraggiati per le simulazioni — non solo Chart.js
- **Prima di scegliere il tipo di applet, chiediti: "qual è il meccanismo concreto di questo argomento, e come lo rendo manipolabile?"** (la candela che brucia, non solo la sua durata media in un grafico). Progetta l'interazione sull'argomento specifico, non pescando da una lista di template intercambiabili.
- Tipi possibili (elenco di ispirazione, non un menù a caselle da riempire meccanicamente):
  - **Scene animate/cliccabili in SVG** — un oggetto o processo concreto che l'utente aziona (accendere una candela, ruotare un pallone, far crollare una diga) con stati visivi che cambiano
  - **Esploratori di ipotesi/opzioni** — l'utente seleziona un'ipotesi tra varie e vede argomenti a favore/contro e un indicatore di quanto è solida (con criterio esplicitato in didascalia)
  - **Linee del tempo narrative** — non solo punti su un asse: ogni tappa ha un dettaglio specifico che si legge cliccandola
  - **Grafici dinamici** — Chart.js con dati reali, fonte sempre citata sotto
  - **Confronti multipli** — toggle o selettori che cambiano l'intera visualizzazione (es. confronto tra lingue, tra epoche, tra paesi), non solo due stati
  - **Calcolatori** — l'utente inserisce un valore e vede il risultato in tempo reale, con confronto ad altri valori noti
- Ogni applet ha: titolo, istruzione breve che invita all'azione ("Accendi la candela e prova a...", "Seleziona un'ipotesi per..."), didascalia con fonte puntuale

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

- **Niente muri di testo** — nessun blocco di testo supera 4 righe consecutive
- **Niente paragrafi di puro raccordo** — ogni paragrafo deve contenere almeno un fatto, nome, data o citazione specifica; se dice solo "ora vediamo un altro aspetto", va riscritto o tolto
- **Niente applet intercambiabili** — se togliendo il titolo un'applet potrebbe appartenere a qualsiasi altra pillola del sito, non è abbastanza su misura
- **Niente elenchi puntati** come sostituto delle applet — se è una lista di dati, diventa un grafico o un esploratore cliccabile
- **Niente dati senza fonte citata puntualmente** (autore/titolo/anno, non solo il nome dell'ente) — mai, nessuna eccezione
- **Niente animazioni decorative** — ogni applet illustra un meccanismo preciso
- **Niente articoli oltre i 4-5 minuti** — se l'argomento è troppo grande, si divide in due pillole (segnalalo nel commit invece di forzare tutto in una pagina)

## Processo di produzione (versione automatizzata)

Questo processo gira senza supervisione umana (attività notturna schedulata), quindi il passaggio manuale Gemini Deep Research + NotebookLM è sostituito da ricerca autonoma:

1. **L'argomento** arriva dalla prima riga di `coda-argomenti.txt`.
2. **Ricerca**: fai sempre ricerca web autonoma prima di scrivere, anche per argomenti che sembrano "noti" — è la ricerca che fornisce i dettagli concreti (nomi, date, citazioni dirette) richiesti dallo standard di riferimento sopra, non solo i numeri. Usa più fonti quando possibile, preferisci fonti primarie/autorevoli (istituzioni, riviste scientifiche, enti statistici, testi originali quando reperibili), e riporta sempre la fonte puntuale (autore/titolo/anno) per ogni dato o citazione usata.
3. **Scrittura**: produci l'HTML completo della pillola seguendo la struttura fissa, le regole tecniche e lo standard di riferimento sopra. Prima di committare, rileggi il pezzo chiedendoti: "questa applet potrebbe stare pari pari in un'altra pillola?" — se sì, ripensala.

## Gestione del sito

File da mantenere nel repo:
- `index.html` — home page con tutte le pillole
- `articoli.json` — metadati di ogni pillola (domanda, risposta breve, sommario per la home, categoria, nome file, data)
- `coda-argomenti.txt` — coda degli argomenti ancora da pubblicare, uno per riga, in ordine
- `style-guide.md` — questo documento, non va online

**Naming convention file pillola:** `categoria-domanda-breve.html` (categoria in minuscolo, poche parole chiave della domanda separate da trattino, senza accenti). Esempi: `scienze-quando-vita.html`, `economia-cos-e-inflazione.html`.

**Formato di `coda-argomenti.txt`:** una riga per argomento, campi separati da `|`: `Categoria|Domanda|Suggerimento`. Il terzo campo (suggerimento) è opzionale e può essere vuoto (`Categoria|Domanda|`): quando presente è una traccia di risposta o un punto di partenza per la ricerca fornito dall'utente, da verificare e approfondire comunque con ricerca autonoma, non da copiare così com'è. La categoria nella coda è quella da usare: se non è già nella tabella colori qui sopra, scegli un colore coerente e aggiungi la riga. Se una riga della coda fosse in un formato vecchio (solo testo, senza `|`), trattala come domanda con categoria da dedurre tu.

**Home page (`index.html`):** lista di tutte le pillole in ordine cronologico inverso (la più recente in cima), un unico flusso senza sezioni per categoria. Ogni voce mostra: domanda, sommario di una riga (campo `sommario` di `articoli.json`, 15-20 parole, non la risposta breve intera), categoria (tag colorato), data, tempo di lettura, link al file.

**Ricerca e filtri in home:** la home ha una barra di ricerca e filtri per tematica e per autore, generati in automatico dalle card. Ogni card deve quindi avere gli attributi `data-categoria` (uguale al testo del tag, senza `#`) e `data-autore` (nome dell'autore che firma, vuoto se non firmata). Il filtro per autore compare da solo quando almeno una card ha `data-autore` compilato. Non ci sono sezioni per tematica: un'eventuale divisione futura sarà per tipo di contenuto (articoli, applet, libri).

**Firma:** ogni nuova voce di `articoli.json` ha anche il campo `"autore"`. La pagina `redazione.html` elenca gli autori (fittizi, dichiarati tali): quando nasce un autore, aggiungi la sua scheda `.autore` lì.

**Link alla home:** in ogni pillola il link in alto è il logo (vedi Stile visivo).

**Checklist prima di fare commit di una nuova pillola:**
- Almeno 3 applet (idealmente 4), tutte di tipo diverso e pensate su misura per l'argomento — nessuna sarebbe intercambiabile con un'altra pillola
- Il testo ha 5-8 paragrafi brevi, ognuno con almeno un fatto/nome/data/citazione concreta, mai riempitivo
- La sezione "Fonti dei dati" è presente, compilata, con autore/titolo/anno puntuali — se manca un dato reale, non pubblicare l'applet corrispondente
- `index.html` aggiornato con la nuova card in cima (con `style="--c:<colore categoria>"`, `data-categoria`, `data-autore`, `<img class="icona" src="icone/….svg">`, tag senza `#` colorato con `style="color:…"`) e contatore articoli incrementato
- `articoli.json` aggiornato con la nuova voce, campo `autore` compreso
- Icona vettoriale dell'articolo creata in `icone/` e usata sia nell'articolo sia nella card in home
- Nome file coerente con la naming convention e non duplicato
- Coerenza stilistica verificata con `lingua-al-verde-origine.html` (classi CSS di base riusate, stesso impianto visivo)
