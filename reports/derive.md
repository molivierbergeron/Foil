# Dérive des modèles — journal des recalibrages

Chaque semaine, des poids candidats sont calculés sur la fenêtre
glissante (saison courante pesant double) et comparés aux poids
courants sur les 60 derniers jours (validation temporelle, RMSE de
l'ensemble corrigé-pondéré, en nds). Ils ne sont appliqués que
s'ils font au moins aussi bien. Une dérive soudaine d'un modèle
(changement de version chez le fournisseur) se verra ici.

| Date | RMSE courant (24/48/96 h) | RMSE candidat | Décision |
|---|---|---|---|
| 2026-07-15 | 0.76/0.93/1.40 | 0.76/0.93/1.40 | **conservé** (candidat moins bon) |
| 2026-07-20 | 0.82/1.01/1.48 | 0.82/1.01/1.48 | **conservé** (candidat moins bon) |
| 2026-07-27 | 0.83/1.04/1.57 | 0.83/1.05/1.58 | **conservé** (candidat moins bon) |
| 2026-08-03 | 0.82/1.06/1.49 | 0.82/1.06/1.49 | **conservé** (candidat moins bon) |
| 2026-08-10 | 0.91/1.08/1.49 | 0.91/1.08/1.50 | **conservé** (candidat moins bon) |
| 2026-08-17 | 0.89/1.05/1.48 | 0.89/1.05/1.49 | **conservé** (candidat moins bon) |
| 2026-08-24 | 0.88/1.02/1.46 | 0.88/1.02/1.46 | appliqué → `v2-2026-08-24` |
| 2026-08-31 | 0.87/1.02/1.43 | 0.87/1.02/1.44 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-09-07 | 0.87/1.03/1.46 | 0.87/1.03/1.46 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-09-14 | 0.87/1.03/1.48 | 0.87/1.03/1.49 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-09-21 | 0.80/0.91/1.31 | 0.79/0.91/1.31 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-09-28 | 0.79/0.89/1.26 | 0.79/0.89/1.27 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-10-05 | 0.66/0.82/1.17 | 0.66/0.82/1.17 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-10-12 | 0.66/0.82/1.20 | 0.66/0.82/1.20 | **conservé** (candidat moins bon) — `v2-2026-08-24` reste active |
| 2026-10-19 | 0.67/0.83/1.27 | 0.67/0.83/1.27 | appliqué → `v11-2026-10-19` |
| 2026-10-26 | 0.65/0.82/1.32 | 0.65/0.82/1.32 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-11-02 | 0.63/0.78/1.26 | 0.63/0.78/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-11-09 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-11-16 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-11-23 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-11-30 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-12-08 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-12-15 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-12-21 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
| 2026-12-28 | 0.63/0.78/1.26 | 0.64/0.79/1.26 | **conservé** (candidat moins bon) — `v11-2026-10-19` reste active |
