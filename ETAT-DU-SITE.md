# État du site — Scène Rose

> Fichier généré automatiquement à chaque synchronisation. Ne pas éditer.
> Dernière mise à jour : **20/12/2026 22:30** (heure de Paris)

## Résumé

- Concerts à l'affiche : **465** (horizon 2028-09-21)
- Salles joignables : **16/17**
- Affiches hébergées localement : **465**
- Salles à surveiller : L'Arena
- Chutes anormales détectées : aucune
- Baisses confirmées (programmation réellement réduite) : aucune

## Détail par salle

| Salle | État | Dates | Vérifiée le | Échecs consécutifs | Note |
|---|---|---|---|---|---|
| Le Bikini | ✅ OK | 110 | 20/12/2026 22:30 | — | 108 dates vérifiées en direct (agenda complet) |
| Zénith | ✅ OK | 72 | 20/12/2026 22:30 | — | 74 dates vérifiées en direct (agenda complet) |
| Le Metronum | ✅ OK | 29 | 20/12/2026 22:30 | — | 30 dates vérifiées en direct (agenda complet) |
| Interference | ✅ OK | 42 | 20/12/2026 22:30 | — | 42 dates vérifiées en direct (agenda complet) |
| Le Rex | ✅ OK | 41 | 20/12/2026 22:30 | — | 41 dates vérifiées en direct (agenda complet) |
| La Cabane | ✅ OK | 45 | 20/12/2026 22:30 | — | 45 dates vérifiées en direct (agenda complet) |
| Halle aux Grains | ✅ OK | 23 | 20/12/2026 22:30 | — | 21 dates vérifiées en direct (agenda complet) |
| Le Taquin | ✅ OK | 19 | 20/12/2026 22:30 | — | 19 dates vérifiées en direct (agenda complet) |
| Le Bijou | ✅ OK | 0 | 20/12/2026 22:30 | — | Page joignable (HTTP 200) — statuts synchronisés |
| Casino Barrière | ✅ OK | 0 | 20/12/2026 22:30 | — | Page joignable (HTTP 200) — statuts synchronisés |
| Cri de la Mouette | ✅ OK | 1 | 20/12/2026 22:30 | — | Mur anti-robot Shotgun — aucune donnée lue (dates du catalogue conservées) · Shotgun indisponible (Défi anti-robot actif) · secours : 1 date(s) lues, 1 déjà connue(s) |
| Opéra Capitole | ✅ OK | 16 | 20/12/2026 22:30 | — | 16 dates vérifiées en direct (agenda complet) |
| St-Pierre-des-Cuisines | ✅ OK | 34 | 20/12/2026 22:30 | — | 22 dates vérifiées en direct (agenda complet) |
| Salle Nougaro | ✅ OK | 12 | 20/12/2026 22:30 | — | Agenda complet scanné (+3 nouvelles dates) |
| Odyssud | ✅ OK | 8 | 20/12/2026 22:30 | — | 8 dates vérifiées en direct (agenda complet) |
| Labo des Arts | ✅ OK | 5 | 20/12/2026 22:30 | — | 5 dates vérifiées en direct (agenda complet) |
| L'Arena | 🚨 à réparer | 8 | 20/12/2026 22:30 | 109 échec(s) | Mur anti-robot Shotgun — aucune donnée lue (dates du catalogue conservées) · Shotgun indisponible (Défi anti-robot actif) |

## Que faire en cas d'alerte

1. **🚨 à réparer** → ouvrir le site de la salle, vérifier que la page existe toujours.
   Si la structure a changé, ajuster le lecteur correspondant dans `scripts/sync-concerts.mjs`.
2. **⚠️ instable** → rien à faire, la salle rate parfois une synchronisation.
   On intervient seulement après plusieurs jours consécutifs.
3. **Chute anormale** → même chose que « à réparer » : le site répond mais son contenu
   n'est plus reconnu.

Le job GitHub Actions échoue volontairement dans ces cas : un e-mail est envoyé
automatiquement au propriétaire du dépôt.
