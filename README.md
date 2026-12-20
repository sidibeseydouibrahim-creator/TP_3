# TP 03 -- Méthodes numériques 2 (Différences finies)

Institut 2iE -- S4 -- 2026-2027 -- Dr Babacar LEYE -- Groupe 12

## Membres et contributions
- **SIDIBE Seydou Ibrahim (20240789)** : assemblage et résolution de `poisson1d`,
  tests indépendants (bords affine/quadratique, transfert Q2), script et figure
  de convergence Poisson (Q1-Q4), rédaction du rapport et du README
- **KASSOUM SOULEYMAN MOUNKORO (20240860)** : implémentation de `chaleurFTCS`,
  étude de stabilité (r=0.4 vs r=0.6), script de convergence chaleur, profils
  de diffusion à plusieurs temps (Q5-Q9), figures 2 et 3
- **MARIKO Zoulcarnain (20240973)** : implémentation de `ondes1d`, script de
  convergence ondes, impulsion à deux fronts, contre-exemple d'instabilité CFL
  (Q11-Q14), figures ondes 1 à 3

Chaque membre a vérifié indépendamment son résultat par comparaison aux
valeurs de référence du CM03, et relu l'ensemble du rapport final.

## Version Scilab
- Scilab 2025.1.0

## Fichiers
- `TP_03_Differences_finies_depart.sce` : squelette complété (poisson1d, chaleurFTCS, ondes1d)
- `test_transfert_q2.sce` : test de transfert sur u=1+2x+sin(2*pi*x) (Q2)
- `convergence_poisson.sce` : tableau et figure de convergence Poisson (Q3-Q4)
- `convergence_chaleur.sce` : tableau de convergence + comparaison stable/instable chaleur (Q7-Q9)
- `profils_chaleur.sce` : profils de diffusion à plusieurs temps (figure 3)
- `convergence_ondes.sce` : tableau et figure de convergence ondes (Q12)
- `impulsion_ondes.sce` : impulsion à deux fronts, comparaison d'Alembert (Q13)
- `contre_exemple_ondes.sce` : contre-exemple d'instabilité CFL (Q14)
- `figures` : les 6 figures exportées en .png
- `resultats` : les 7 tableaux/historiques exportés en .csv
- `rapport_TP03.tex` : rapport complet avec tableaux, figures et conclusion

## Commande de relance
Dans Scilab, se placer dans ce dossier (`cd("chemin/vers/tp_3")`), puis exécuter dans l'ordre :
\`\`\`
exec("TP_03_Differences_finies_depart.sce",-1);
exec("test_transfert_q2.sce",-1);
exec("convergence_poisson.sce",-1);
exec("convergence_chaleur.sce",-1);
exec("profils_chaleur.sce",-1);
exec("convergence_ondes.sce",-1);
exec("impulsion_ondes.sce",-1);
exec("contre_exemple_ondes.sce",-1);
\`\`\`

## Aide reçue
Assistance d'un outil d'IA (Claude, Anthropic) pour la correction syntaxique du
code du squelette étudiant et la structuration des scripts de convergence et
du rapport. Chaque résultat a été vérifié indépendamment par exécution et
comparaison aux valeurs de référence fournies dans le CM03.
