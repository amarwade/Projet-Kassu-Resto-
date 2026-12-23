# Kassu Resto 🍽️

Programme en langage C qui simule la prise de commande dans un restaurant : il affiche la carte, enregistre les plats choisis, estime le temps d'attente et affiche le bilan de la commande.

Projet de fin de module d'algorithmique, première année.

## Aperçu

<table>
<tr>
<td width="50%" valign="top"><img src="docs/captures/menu.webp" alt="Carte du restaurant avec entrées, plats de résistance et desserts, et choix d'un premier plat" width="100%"><br><sub>La carte et le choix d'un plat</sub></td>
<td width="50%" valign="top"><img src="docs/captures/bilan.webp" alt="Bilan d'une commande de trois plats avec un temps d'attente de 15 minutes" width="100%"><br><sub>Le bilan de la commande et le temps d'attente</sub></td>
</tr>
</table>

## Fonctionnalités

- Carte en trois parties : entrées, plats de résistance et desserts, avec leurs prix
- Plusieurs plats dans une même commande, avec contrôle du numéro saisi
- Estimation du temps d'attente : 5 minutes par plat
- Bilan de la commande, plats listés dans l'ordre où ils ont été choisis
- Possibilité d'enchaîner une nouvelle commande, numérotée

## Compiler et lancer

Avec GCC (MinGW sous Windows, ou Linux/macOS) :

```bash
gcc -o resto resto.c
./resto
```

Sous Windows, le programme compilé s'appelle `resto.exe`. On peut aussi ouvrir `resto.c` dans Code::Blocks et lancer *Build and run*.

## Notions utilisées

- Entrées et sorties formatées (`printf`, `scanf`)
- Tableau pour mémoriser les plats commandés
- Boucles, `switch` et comparaison de chaînes (`strcasecmp`)
