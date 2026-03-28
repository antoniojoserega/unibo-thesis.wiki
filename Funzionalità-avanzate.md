Il template supporta pacchetti avanzati già preconfigurati.

**1. Blocchi colorati (block)**
Utili per evidenziare definizioni, teoremi o avvisi importanti nel testo.
```latex
\begin{info}
Questo è un blocco informativo generato tramite l'ambiente personalizzato del template.
\end{info}
```

**2. Immagini vettoriali con TikZ**
Il pacchetto TikZ è già caricato nel sistema. Puoi inserire grafici vettoriali di alta qualità direttamente all'interno dei tuoi capitoli senza dover importare pacchetti aggiuntivi.

**3. Acronimi e glossario**
Il pacchetto glossaries è pronto all'uso. Definisci i tuoi termini in `Matter/Glossary.tex` e richiamali nel testo con il comando `\gls{termine}` o `\acrshort{acronimo}`. L'indice finale verrà generato in automatico durante la compilazione.

**4. Listati di codice**
Per le tesi informatiche o tecniche, puoi usare il pacchetto listings per inserire blocchi di codice formattato e colorato.
```latex
\begin{lstlisting}[language=Python, caption={Esempio di script}]
def ciao_mondo():
    print("Benvenuto in Unibo Thesis")
\end{lstlisting}