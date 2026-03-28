Il template può essere utilizzato comodamente online o sul tuo computer. Il file principale da compilare è sempre `UniboMain.tex`. 

## Utilizzo su Overleaf (metodo consigliato)
Overleaf è un editor LaTeX online che non richiede alcuna installazione sul tuo computer.

1. Scarica il codice di questo progetto cliccando su "Code" > "Download ZIP" nella pagina principale di GitHub.
2. Accedi a Overleaf e clicca su "New Project" > "Upload Project". Seleziona il file ZIP appena scaricato.
3. Apri il menu principale di Overleaf (l'icona con la "M" in alto a sinistra).
4. Alla voce "Compiler", cambia l'impostazione da pdfLaTeX a **XeLaTeX** o **LuaLaTeX** (fondamentale per evitare errori).
5. Clicca su "Recompile" per generare la tua tesi.

## Utilizzo in locale
Se preferisci lavorare offline, avrai bisogno di una distribuzione LaTeX installata.

1. Installa **TeX Live** (Windows/Linux) o **MacTeX** (macOS).
2. Scarica o clona il repository sul tuo computer.
3. Apri la cartella del progetto con il tuo editor preferito (es. TeXstudio, VS Code con estensione LaTeX Workshop).
4. Assicurati di impostare il compilatore predefinito su **XeLaTeX** o **LuaLaTeX** nelle impostazioni del tuo editor.
5. Avvia la compilazione sul file `UniboMain.tex`.