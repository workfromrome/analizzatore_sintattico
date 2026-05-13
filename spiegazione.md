

Ciao Roberto,

scusa il ritardo della risposta, ma ho avuto tempo di stare al pc solo adesso e non volevo dare una risposta non completa.

Allora, la logica sarebbe che secondo l'esercitazione:  
  

 L’insieme P delle produzioni (la sintassi) del linguaggio Lsw  è:

  

a  <articolo> ::= il | un

b  <sostantivo> ::= padawan | maestro

c  <soggetto> ::= <articolo> <sostantivo>

d  <oggetto> ::= <articolo> <sostantivo>

e <verbo> ::= ha

f  <gruppo verbale> ::= <verbo> <oggetto>

g  <frase> ::= <soggetto> <gruppo\_verbale>

Ciò costituisce un albero strutturale, come riportato dal testo dell'esercitazione:  
  

<frase>

<soggetto>

      <articolo> ➜ il

      <sostantivo> ➜ padawan

   <gruppo verbale>

       <verbo> ➜ ha

       <oggetto>

             <articolo> ➜ un

            <sostantivo> ➜ maestro

Quindi l'obiettivo per come l'ho visto io sarebbe un dizionario innestato:  
  

```
{'FRASE': {  
    'SOGGETTO':   
        {'ARTICOLO': 'il',  
         'SOSTANTIVO': 'maestro'  
         },  
         'GRUPPO_VERBALE': {  
            'VERBO': 'ha',  
             'OGGETTO': {  
                        'ARTICOLO': 'un',  
                         'SOSTANTIVO': 'padawan'  
                         }  
         }  
    }  
}
```

La logica di analizza\_frase segue il percorso   

```
Frase  → ha un soggetto → ha un articolo e un sostantivo  
       → ha un gruppo verbale → ha un verbo  
                              → ha un oggetto → ha un articolo e un sostantivo
```

Ogni "gruppo" di analisi ha la sua funzione, ossia analizza\_frase che lancia analizza\_soggetto\_oggetto e analizza\_gruppo\_verbale, quest'ultimo lancia analizza\_soggetto\_oggetto.

La funzione analizza\_oggetto\_soggetto è unificata perché sia oggetto che soggetto sono costituiti dalla stessa cosa: Articolo il | un e Sostantivo padawan | maestro.

Il percorso è Lexer che ha il suo dizionario (con dentro scritto quale token ha quale descrizione):  
  

```
def __init__(self):  
    self.dizionario = {  
        "il": "ARTICOLO",  
        "un": "ARTICOLO",  
        "ha": "VERBO",  
        "padawan": "SOSTANTIVO",  
        "maestro": "SOSTANTIVO"  
    }
```

 e prova questo loop:  
  

```
analisi = []  
for parola in frase:  
    parola = parola.lower()  
    try:  
        analisi.append((self.dizionario[parola], parola))  
    except KeyError:  
        raise ErroreLessicale(f"Token sconosciuto: {parola}")  
return analisi
```

Quindi:  
1. Riceve una lista di parole come parametro (Es: ['un', 'padawan', 'ha', 'il', 'maestro']);

2. Per ogni parola prova a fare un append in una lista di una tupla, costituita da due valori: la chiave del dizionario del lexer e la parola (in questo caso ' ARTICOLO
' e 'un');

3. Cosa succede se la parola che sta analizzando non è presente nel dizionario interno? Prova a fare l'append in 'analisi' di ad esempio 'una' e self.dizionario['una]'  → errore di chiave

4. L'errore di chiave viene catturato come ErroreLessicale

5. Se invece l'analisi sintattica è corretta restituisce una lista di tuple, ognuna costituita da due elementi, la parola e la descrizione:  
  
[('ARTICOLO', 'un'), ('SOSTANTIVO', 'padawan'), ('VERBO', 'ha'), ('ARTICOLO', 'il'), ('SOSTANTIVO', 'maestro')]

Quindi questa lista di tuple 'analisi' viene presa dal parser che:

1) Vede se la lunghezza della lista rispecchia quella della struttura (che a quanto ho capito dall'esercizio deve essere di 5):  
  

```
if len(analisi) != len(struttura):  
    raise ErroreSintattico(f"Numero di token non valido: attesi {len(struttura)}, ricevuti {len(analisi)}")
```

2)Vede se la struttura della lista 'analisi' rispecchia quella della struttura. La struttura per forza di cose deve essere:

```
"ARTICOLO", "SOSTANTIVO", "VERBO", "ARTICOLO", "SOSTANTIVO"
```

E non accetta altre combinazioni come corrette. Questo è l'aspetto su cui ho avuto più dubbi
, perché cattura tutti gli errori sintattici: Se una frase per essere corretta del linguaggio deve rispecchiare questa struttura, questa e solo questa sarà corretta, perciò non importa per lo script se Soggetto e Gruppo Verbale e altri "rami" siano situati correttamente, perché giudica la struttura sopra come la sola corretta che per forza di cose rispecchierà l'albero strutturale riportato sopra.

3) Una volta che la lista di tuple viene accettata come valida, analizza\_frase si preoccupa di lanciare le funzioni analizza per costruire l'albero strutturale, di base con dei return di dizionari, quindi molto semplice ad es:  
  

```
return {"ARTICOLO": token[0][1], "SOSTANTIVO": token[1][1]}
```

Dove "token" è un pezzo della lista di tuple. Quindi token[0] sarebbe la prima tupla, token[0][0] sarebbe ad esempio "ARTICOLO".

Per quanto riguarda il Riconoscitore e il flag is\_logging, quello è un booleano che si preoccupa di questa parte dell'esercitazione:

a) continuare il processo di analisi del file fino alla fine generando un log degli errori sintattici; 

b) interrompere il processo di analisi del file al primo errore sintattico riscontrato.

   Le soluzioni a) e b) sono esclusive.

is\_logging di default è True, in questo caso seguirà la direttiva a): Quando trova un errore, aggiunge a una lista l'errore, il tipo di errore e la riga dove compare. Al termine dell'analisi scriverà quella lista sul file ./log.txt

Se invece gli viene passato is\_logging = False seguirà la direttiva b): Al primo errore fa un raise dell'errore riscontrato e ferma l'analisi.

È un modo per fare entrambi i modi, ma tenerli esclusivi: o va uno, o va l'altro. Per la logica che gli ho dato fa le stesse cose sia se l'errore viene riscontrato dal Lexer che dal Parser, mentre l'esercizio parla solo di parser, quindi magari può non essere il modo corretto, ma mi sembrava il più intuitivo e semplice (dei blocchi try/except innestati).

Ieri dopo aver caricato il file sul drive ho fatto qualche modifica al mio codice, quindi chiedo scusa se magari il codice che ha è diverso da quello qua sopra. Ad esempio ho unificato il loop per le due metodologie in modo un pò più pulito:  
  

```
for i, frase in enumerate(frasi_da_analizzare):  
  
    try:  
        analisi = self.lexer.analisi_lessicale(frase)  
        self.parser.analisi_sintattica(analisi)  
  
    except (ErroreLessicale, ErroreSintattico) as e:  
        frase_errata = " ".join(frase)  
        if not is_logging:  
            raise Exception(f"Errore alla riga {i + 1}: {frase_errata} | {type(e).__name__}: {e}")  
        log.append(f"{type(e).__name__} alla riga {i + 1}: {frase_errata} | {e}\n")  
  
with open("./log.txt", "w", encoding="utf-8") as log_file:  
    if log:  
        log_file.writelines(log)  
    else:  
        log_file.write("Nessun errore riscontrato.")
```

In questo modo se ha la direttiva di fermarsi si ferma subito, altrimenti scrive sul log. Come prima, ma usando meno righe.

Ho provveduto a riaggiornare il file che ho caricato. Qualsiasi altro dubbio o idea o qualsiasi altra cosa, possiamo parlarne qui o direttamente la prossima volta.

Buon finesettimana

Ciasco Tiziano

