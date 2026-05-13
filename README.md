# Esercitazione 2 - Analisi sintattica

Questo progetto realizza un semplice analizzatore sintattico per un linguaggio molto ristretto, chiamato `Lsw`, costruito come sottoinsieme della lingua italiana.

Il programma legge un file di testo in cui ogni riga contiene una frase, esegue prima l'analisi lessicale e poi l'analisi sintattica. Se la frase rispetta la grammatica prevista, viene costruito un albero sintattico sotto forma di dizionario innestato. Se invece la frase contiene parole sconosciute o non rispetta la struttura grammaticale, viene generato un errore gestito dal programma.

## Obiettivo dell'esercitazione

L'obiettivo e' simulare il funzionamento base di due componenti tipici di un compilatore:

- `Lexer`: analizzatore lessicale, riconosce le parole e assegna a ciascuna una categoria.
- `Parser`: analizzatore sintattico, controlla che la sequenza di categorie rispetti la grammatica.
- `Riconoscitore`: coordina lexer e parser, leggendo le frasi da file e gestendo eventuali errori.

Il codice non usa librerie esterne e mantiene una struttura semplice e modulare.

## Linguaggio Lsw

Il linguaggio accetta frasi costruite a partire da questa struttura:

```text
<frase> ::= <soggetto> <gruppo_verbale>
```

Una frase valida ha sempre 5 parole:

```text
<articolo> <sostantivo> <verbo> <articolo> <sostantivo>
```

Esempio valido:

```text
il padawan ha un maestro
```

## Grammatica

La grammatica formale del linguaggio e' definita da:

```text
T = {il, un, ha, maestro, padawan}
N = {<articolo>, <sostantivo>, <verbo>, <soggetto>, <oggetto>, <gruppo_verbale>, <frase>}
S = <frase>
```

Le produzioni sono:

```text
<articolo> ::= il | un
<sostantivo> ::= padawan | maestro
<soggetto> ::= <articolo> <sostantivo>
<oggetto> ::= <articolo> <sostantivo>
<verbo> ::= ha
<gruppo_verbale> ::= <verbo> <oggetto>
<frase> ::= <soggetto> <gruppo_verbale>
```

Quindi sono valide solo le frasi che rispettano questa sequenza:

```text
ARTICOLO SOSTANTIVO VERBO ARTICOLO SOSTANTIVO
```

## Struttura dei file

- `esercitazione_2.py`: contiene le classi principali del programma.
- `testo.txt`: contiene le frasi da analizzare, una per riga.
- `spiegazione.md`: contiene la spiegazione ragionata della soluzione.
- `esercitazione_2.docx`: contiene la traccia dell'esercitazione.
- `log.txt`: viene generato dal programma e contiene gli errori trovati.

## Classi principali

### ErroreLessicale

Eccezione personalizzata usata quando una parola non appartiene al lessico del linguaggio.

Esempio:

```text
ciao il padawan ha un maestro
```

La parola `ciao` non e' presente nel dizionario del lexer.

### ErroreSintattico

Eccezione personalizzata usata quando le parole sono note, ma la frase non rispetta la struttura grammaticale.

Esempio:

```text
ha il padawan un maestro
```

Le parole sono valide, ma l'ordine non rispetta la grammatica.

### Lexer

Il lexer contiene un dizionario che associa ogni parola alla sua categoria:

```text
il -> ARTICOLO
un -> ARTICOLO
ha -> VERBO
padawan -> SOSTANTIVO
maestro -> SOSTANTIVO
```

Riceve una frase gia' divisa in parole e restituisce una lista di tuple.

Esempio:

```text
il padawan ha un maestro
```

diventa:

```text
[('ARTICOLO', 'il'), ('SOSTANTIVO', 'padawan'), ('VERBO', 'ha'), ('ARTICOLO', 'un'), ('SOSTANTIVO', 'maestro')]
```

### Parser

Il parser controlla che la lista prodotta dal lexer abbia:

- esattamente 5 token;
- le categorie nell'ordine corretto.

Se la frase e' valida, costruisce un albero sintattico come dizionario innestato.

Esempio di albero:

```text
{
    'FRASE': {
        'SOGGETTO': {
            'ARTICOLO': 'il',
            'SOSTANTIVO': 'padawan'
        },
        'GRUPPO_VERBALE': {
            'VERBO': 'ha',
            'OGGETTO': {
                'ARTICOLO': 'un',
                'SOSTANTIVO': 'maestro'
            }
        }
    }
}
```

### Riconoscitore

Il riconoscitore legge tutte le righe di `testo.txt` e per ciascuna frase:

1. esegue l'analisi lessicale;
2. esegue l'analisi sintattica;
3. stampa a video analisi e albero, se la frase e' corretta;
4. registra gli errori in `log.txt`, se la frase non e' corretta.

## Gestione degli errori

Il programma puo' lavorare in due modalita', controllate dal parametro `is_logging`.

Con `is_logging=True`, modalita' predefinita:

- il programma continua fino alla fine del file;
- gli errori vengono raccolti;
- al termine viene scritto il file `log.txt`.

Con `is_logging=False`:

- il programma si ferma al primo errore;
- viene sollevata un'eccezione con riga, frase e tipo di errore.

Nel file attuale il programma viene avviato cosi':

```text
rick = Riconoscitore()
rick.main()
```

Questa chiamata usa la modalita' con logging attivo.

## Prerequisiti

- Python 3.10 o superiore.
- Nessuna libreria esterna.
- `esercitazione_2.py` e `testo.txt` devono trovarsi nella stessa cartella.

## Come avviare il programma

Aprire il terminale nella cartella dell'esercitazione ed eseguire:

```text
python esercitazione_2.py
```

Il programma stampera' a video le frasi corrette con la relativa analisi e creera' o aggiornera' il file:

```text
log.txt
```

## File di input

Il file `testo.txt` contiene una frase per riga.

Esempi validi:

```text
il padawan ha un maestro
un maestro ha il padawan
```

Esempi non validi:

```text
il padawan ha un maestro sbagliato
ha il padawan un maestro
ciao il padawan ha un maestro
```

## Output atteso

Per le frasi valide il programma mostra:

- la lista dei token generata dal lexer;
- l'albero sintattico costruito dal parser.

Per le frasi non valide il programma scrive in `log.txt` righe simili a:

```text
ErroreSintattico alla riga 18: ha il padawan un maestro | Token non valido alla posizione 1: atteso ARTICOLO, trovato VERBO ('ha')
ErroreLessicale alla riga 23: ciao il padawan ha un maestro | Token sconosciuto: ciao
```

## Nota sulla soluzione

La funzione che analizza soggetto e oggetto e' unica perche' entrambi hanno la stessa struttura:

```text
<articolo> <sostantivo>
```

Questa scelta mantiene il codice piu' semplice e riduce ripetizioni inutili. Il parser verifica prima la sequenza generale dei token e poi costruisce l'albero sintattico dividendo la frase in soggetto, verbo e oggetto.
