La personalizzazione della tesi avviene principalmente in due punti: le opzioni della classe nel file principale e i metadati.

## Parametri del documentclass (UniboMain.tex)
Il file `UniboMain.tex` inizia con il comando `\documentclass`, dove puoi definire l'aspetto e il comportamento globale del documento. 

```latex
\documentclass[
    university=unibo,
    language=italian,
    coverstyle=classic,
    chapterstyle=modern,
    docstage=final,
    media=screen,
    bookprint=false,
    aiacknowledgement=false
]{UniboThesis}
```

**Opzioni disponibili:**
* **university**: `unibo` (impostazione predefinita per l'Università di Bologna).
* **language**: `italian` o `english`. Definisce la lingua principale per i titoli automatici (es. "Capitolo" vs "Chapter"). Se gestisci contenuti bilingui nel testo, assicurati di assegnare sempre etichette (`\label{...}`) diverse per il contenuto in italiano e in inglese (es. `\label{abs_it}` e `\label{abs_en}`); assegnare la stessa etichetta causerà il crash della compilazione.
* **coverstyle**: `classic` (frontespizio standard) o `bw` (frontespizio in bianco e nero, ottimizzato per la stampa economica).
* **chapterstyle**: `classic` (sobrio), `fancy` (con dettagli grafici), `modern` (minimalista).
* **docstage**: `working` (mostra il numero di riga e le note provvisorie per le revisioni) o `final` (versione pulita da consegnare).
* **media**: `screen` (link cliccabili e colorati per lettura a schermo) o `paper` (link in nero per la stampa).
* **bookprint**: `true` (margini asimmetrici per rilegatura fronte/retro) o `false` (margini simmetrici per lettura digitale o stampa solo fronte).
* **aiacknowledgement**: `true` o `false`. Se attivato, aggiunge una sezione automatica per dichiarare l'uso di strumenti di intelligenza artificiale, come richiesto da alcuni dipartimenti.

## I metadati (Metadata/Metadata.tex)
Tutti i dati personali, i nomi dei relatori e i titoli vanno inseriti all'interno di questo file. Non è necessario modificare direttamente il codice del frontespizio.

```latex
\title{Sviluppo di un sistema innovativo}
\author{Mario Rossi}
\supervisor{Prof.ssa Maria Bianchi}
\cosupervisor{Dott. Luigi Verdi}
\academicyear{2025/2026}
\degreecourse{Ingegneria Informatica}
```