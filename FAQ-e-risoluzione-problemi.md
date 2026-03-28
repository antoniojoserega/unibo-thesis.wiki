**Errore: "Fatal Package fontspec Error: The fontspec package requires either XeTeX or LuaTeX"**
Questo è l'errore più comune. Significa che stai usando pdfLaTeX. Su Overleaf, apri il menu principale in alto a sinistra e cambia la voce "Compiler" in **XeLaTeX** o **LuaLaTeX**.

**I riferimenti bibliografici appaiono come [?]**
Significa che la bibliografia non è stata compilata. Su Overleaf questo passaggio avviene in automatico; se stai lavorando in locale, assicurati che il tuo editor sia configurato per eseguire Biber (non BibTeX) dopo la prima esecuzione di XeLaTeX, e poi lancia nuovamente la compilazione del documento.

**Il documento ci mette troppo a compilare su Overleaf (Timeout)**
Se hai inserito moltissime immagini ad alta risoluzione o grafici TikZ particolarmente complessi, l'account gratuito di Overleaf potrebbe andare in timeout. Ti consigliamo di usare immagini in formato PDF già vettorializzate, comprimere i file JPG/PNG, oppure di compilare la tesi in locale sul tuo computer.

**L'indice delle figure o delle tabelle risulta vuoto**
In LaTeX, affinché gli indici catturino i nuovi elementi e si aggiornino correttamente, è necessario eseguire la compilazione due volte consecutive. Clicca semplicemente di nuovo su "Recompile".