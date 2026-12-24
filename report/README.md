# Rapport de restauration du zellige marocain

Le [rapport de huit pages](Rapport_Zellige_Marocain.pdf) reprend le modèle du projet GenAI avec les logos EMSI et Honoris. Les [diapositives](../presentation/Soutenance_Zellige_Marocain.pdf), le [guide oral de dix minutes](../presentation/Guide_oral_10_minutes.md) et le [schéma technique](../docs/architecture/architecture_zellige.pdf) accompagnent la soutenance.

## Compilation

Depuis la racine du projet, installez une distribution LaTeX comprenant les paquets français, Latin Modern, TikZ, PGFPlots et Beamer. Compilez deux fois chaque document pour résoudre les positions du schéma et la pagination.

```powershell
Set-Location docs/architecture
pdflatex architecture_zellige.tex
pdflatex architecture_zellige.tex
Set-Location ../../report/source
pdflatex rapport_zellige.tex
pdflatex rapport_zellige.tex
Copy-Item rapport_zellige.pdf ../Rapport_Zellige_Marocain.pdf
Set-Location ../../presentation
pdflatex soutenance_zellige.tex
pdflatex soutenance_zellige.tex
Copy-Item soutenance_zellige.pdf Soutenance_Zellige_Marocain.pdf
```

Les extraits de la rosace utilisent la photo et les adaptations créditées dans le rapport. Le fichier [de résultats](../results/benchmark/summary.csv) conserve les neuf conditions d’évaluation pour chacune des méthodes.
