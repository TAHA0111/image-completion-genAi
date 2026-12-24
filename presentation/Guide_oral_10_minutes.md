# Soutenance de restauration du zellige marocain

La [présentation en onze diapositives](Soutenance_Zellige_Marocain.pdf) accompagne la démonstration de dix minutes. La [vidéo locale](../demo/demo_tp01.mp4) reprend le parcours de l’application lorsque la démo en direct est indisponible.

| Temps | Diapositive | Points à expliquer |
| --- | --- | --- |
| 0:00–0:40 | 1. Restauration du zellige marocain | Présenter la question. Comment évaluer une zone dont on ignore le dessin d’origine ? |
| 0:40–1:25 | 2. Le centre de la rosace | Montrer le carré noir puis la référence. L’étoile orange servira de repère pendant la comparaison. |
| 1:25–2:15 | 3. Corpus | Distinguer une photographie d’un extrait. Expliquer pourquoi les recadrages d’un même site restent dans la même partition. |
| 2:15–3:00 | 4. Masques | Décrire les neuf combinaisons. Chaque méthode reçoit les 1 323 mêmes entrées et les mêmes masques. |
| 3:00–4:00 | 5. Architecture | Suivre les trois chemins sur le [schéma agrandissable](../docs/architecture/architecture_zellige.pdf). Montrer où les pixels visibles sont recopiés. |
| 4:00–5:00 | 6. Apprentissage | Le GAN travaille directement sur les pixels. Le VQ-VAE apprend une grille de codes, puis PixelCNN apprend à compléter la grille avec le contexte visible. |
| 5:00–6:00 | 7. Résultats | Expliquer le PSNR et sa baisse avec la taille de la lacune. Telea reste en tête sur les trois couvertures et atteint une moyenne de 13,23 dB. |
| 6:00–6:55 | 8. Rosace reconstruite | Montrer la limite du meilleur score moyen. Les trois méthodes perdent le centre orange sur cet exemple. |
| 6:55–8:10 | 9. Démo | Importer une photo, peindre le masque et lancer les quatre propositions. Comparer les deux tirages de PixelCNN et enregistrer un PNG. |
| 8:10–9:00 | 10. Colab | Préciser que les 561 Mio correspondent à l’usage maximal de la carte relevé toutes les 100 ms. Expliquer le recours aux fichiers vérifiés du cache. |
| 9:00–10:00 | 11. Conclusion | Telea arrive en tête pour la fidélité moyenne, le GAN pour la vitesse médiane locale. Le poids du site de Fès dans le test et la simulation des dommages limitent la généralisation. Conserver la photo, le masque et les hypothèses pour l’examen patrimonial. |

## Questions du jury

**Pourquoi Telea dépasse-t-il les réseaux ?** La propagation locale exploite directement les bords et fonctionne bien sur les petites lacunes du jeu étudié. Le corpus comporte seulement 45 photos d’apprentissage. Une étude sur davantage de sites permettrait de tester cette explication.

**Pourquoi quatre résultats pour trois méthodes ?** Le décodeur discret permet deux tirages successifs du PixelCNN. Le test chiffré retient un seul tirage par entrée pour cette méthode.

**Comment éviter qu’un modèle ne voie la réponse ?** Nous regroupons les clichés par site, effaçons les pixels cachés et gardons la référence pour le calcul des erreurs. Le programme contrôle les pixels hors masque.

**D’où vient la photographie de la rosace ?** La source figure dans le [manifeste](../data/zellige_final.csv). Le crédit, la licence et les modifications accompagnent les exemples du rapport.
