# Better Slavic: Slavic Empire

Europa Universalis IV addon with new Slavic nations to form, from a united Belarus up to an empire of all Slavs.

Requires **Better Slavic** (the core mod). Built for EU4 1.37.5.

## Nations

| Nation | Who can form it | Needs (provinces as owned cores) |
|---|---|---|
| Belarus | Belarusian countries | admin tech 13; Minsk, Pinsk, Polotsk, Mstislav, Mazyr, Turov, Ula |
| West Slavic Union | Polish, Czech, Slovak, Silesian, Kashubian | admin tech 14; Warszawa, Poznan, Danzig, Breslau, Prague, Plsen, Brno, Pozsony, Zemplen |
| East Slavic Union | Russian, Novgorodian, Ryazanian, Belarusian, Ruthenian | admin tech 14; 21 provinces from Minsk and Kharkov to Pskov, Karelia and Ustyug |
| South Slavic Union | Serbian, Bosnian, Croatian, Albanian, Bulgarian | admin tech 14; Lika, Belovar, Syrmia, Sarajevo, Ragusa, Kosovo, Durres, Vidin, Plovdiv, Silistria |
| Slavic Empire | any of the cultures above | admin tech 20; all of the Poland, Ruthenia and Russia regions, plus Prague, Plsen, Hradecko, Pozsony, Trencin, Hont, Zemplen and eight Balkan provinces from Lika to Durres |

Each nation has its own national ideas, flag, colours and ruler, general and ship names. Forming one changes your primary culture and accepts the others in the union; the Slavic Empire accepts all of them and becomes an empire.

Forming does **not** replace your missions. Poland that forms the West Slavic Union and then the Slavic Empire keeps the Polish mission tree. Missions that check for the original tag (for example `tag = POL`) can no longer be completed.

## AI

The AI targets a union only once it has admin tech 12 and ten cities, and the Slavic Empire only once it is one of the unions with admin tech 18. Before that, Slavic neighbours do not see each other as rivals, so early alliances such as Bohemia and Slovakia or Croatia and Serbia still happen.

## Install

Not on the Steam Workshop. Copy the folder to `.../Europa Universalis IV/mod/bsnewcountries`, add a `bsnewcountries.mod` with the contents of `descriptor.mod` plus a `path="..."` line, and enable it in the launcher together with Better Slavic.

## Compatibility

Replaces the vanilla `decisions/PolishNation.txt`, `RussianNation.txt` and `RuthenianNation.txt`. The only changes are that the Slavic Empire cannot form Poland, Russia or Ruthenia, and that Danzig can form Poland. Mods that edit these decisions will conflict; after a patch, copy the new vanilla files and reapply those two changes.

Everything else lives in new files (`bs_*` prefix) and does not override vanilla.
