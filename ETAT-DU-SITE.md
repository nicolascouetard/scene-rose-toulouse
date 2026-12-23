# État du site — Scène Rose

> Fichier généré automatiquement à chaque synchronisation. Ne pas éditer.
> Dernière mise à jour : **23/12/2026 18:59** (heure de Paris)

## Résumé

- Concerts à l'affiche : **476** (horizon 2028-09-21)
- Salles joignables : **16/17**
- Affiches hébergées localement : **476**
- Salles à surveiller : L'Arena
- Chutes anormales détectées : aucune
- Baisses confirmées (programmation réellement réduite) : aucune

## Détail par salle

| Salle | État | Dates | Vérifiée le | Échecs consécutifs | Note |
|---|---|---|---|---|---|
| Le Bikini | ✅ OK | 112 | 23/12/2026 18:59 | — | Agenda complet scanné (+1 nouvelle date) |
| Zénith | ✅ OK | 73 | 23/12/2026 18:59 | — | 75 dates vérifiées en direct (agenda complet) |
| Le Metronum | ✅ OK | 30 | 23/12/2026 18:59 | — | 31 dates vérifiées en direct (agenda complet) |
| Interference | ✅ OK | 46 | 23/12/2026 18:59 | — | Agenda complet scanné (+1 nouvelle date) |
| Le Rex | ✅ OK | 46 | 23/12/2026 18:59 | — | 46 dates vérifiées en direct (agenda complet) |
| La Cabane | ✅ OK | 44 | 23/12/2026 18:59 | — | 44 dates vérifiées en direct (agenda complet) |
| Halle aux Grains | ✅ OK | 23 | 23/12/2026 18:59 | — | 21 dates vérifiées en direct (agenda complet) |
| Le Taquin | ✅ OK | 19 | 23/12/2026 18:59 | — | 19 dates vérifiées en direct (agenda complet) |
| Le Bijou | ✅ OK | 0 | 23/12/2026 18:59 | — | Page joignable (HTTP 200) — statuts synchronisés |
| Casino Barrière | ✅ OK | 0 | 23/12/2026 18:59 | — | Page joignable (HTTP 200) — statuts synchronisés |
| Cri de la Mouette | ✅ OK | 1 | 23/12/2026 18:59 | — | Mur anti-robot Shotgun — aucune donnée lue (dates du catalogue conservées) · Shotgun indisponible (Défi anti-robot actif) · secours : 1 date(s) lues, 1 déjà connue(s) |
| Opéra Capitole | ✅ OK | 16 | 23/12/2026 18:59 | — | 16 dates vérifiées en direct (agenda complet) |
| St-Pierre-des-Cuisines | ✅ OK | 34 | 23/12/2026 18:59 | — | 22 dates vérifiées en direct (agenda complet) |
| Salle Nougaro | ✅ OK | 12 | 23/12/2026 18:59 | — | 12 dates vérifiées en direct (agenda complet) |
| Odyssud | ✅ OK | 8 | 23/12/2026 18:59 | — | 8 dates vérifiées en direct (agenda complet) |
| Labo des Arts | ✅ OK | 5 | 23/12/2026 18:59 | — | 5 dates vérifiées en direct (agenda complet) |
| L'Arena | 🚨 à réparer | 7 | 23/12/2026 18:59 | 120 échec(s) | Mur anti-robot Shotgun — aucune donnée lue (dates du catalogue conservées) · Shotgun indisponible (Défi anti-robot actif) |

## Que faire en cas d'alerte

1. **🚨 à réparer** → ouvrir le site de la salle, vérifier que la page existe toujours.
   Si la structure a changé, ajuster le lecteur correspondant dans `scripts/sync-concerts.mjs`.
2. **⚠️ instable** → rien à faire, la salle rate parfois une synchronisation.
   On intervient seulement après plusieurs jours consécutifs.
3. **Chute anormale** → même chose que « à réparer » : le site répond mais son contenu
   n'est plus reconnu.

Le job GitHub Actions échoue volontairement dans ces cas : un e-mail est envoyé
automatiquement au propriétaire du dépôt.
