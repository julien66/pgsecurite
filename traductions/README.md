# Traductions

Le livre est traduit en anglais (`en/`), en allemand (`de/`), en espagnol (`es/`), en italien (`it/`), en néerlandais (`nl/`), en bulgare (`bg/`) et en persan (`fa/`). Le français, à la racine du dépôt, reste la version de référence : une traduction suit toujours le texte français, jamais l'inverse.

## Organisation

Chaque langue reprend la structure du livre français :

```
traductions/
  glossaire-terminologique.md   équivalents fixés pour toutes les langues (à lire avant de traduire)
  en/
    metadata.yaml               titre, langue et mise en page pour Pandoc
    chapitres/                  un fichier par chapitre, mêmes noms que chapitres/ en français
    liminaire/                  colophon.md, glossaire.md, remerciements.md
    couverture/                 couverture.svg (titre traduit) et quatrieme.txt
  de/  (idem)
  es/  (idem)
  it/  (idem)
  nl/  (idem, plus liminaire/avertissement.md)
  bg/  (idem, plus liminaire/avertissement.md)
  fa/  (idem, plus fonts/ et deux feuilles de style : voir « Le persan » plus bas)
```

Les fichiers gardent **les mêmes noms qu'en français** (`12-mythe-2.md` reste `12-mythe-2.md` en anglais). On retrouve ainsi tout de suite l'original d'un chapitre, et l'ordre de lecture est le même. Les images sont communes : elles restent dans `images/` à la racine et s'appellent toujours `../images/…`.

## Compiler une traduction

```sh
make pdf LANGUE=en     # build/en/livre.pdf
make epub LANGUE=de    # build/de/livre.epub
make all LANGUE=es     # PDF, EPUB et HTML en espagnol, dans build/es/
make traductions       # toutes les traductions
```

Une traduction en cours se compile quand même : seuls les chapitres déjà présents sont assemblés. Sur GitHub, chaque PR et chaque envoi sur `main` compile aussi les traductions (artefact « livre », un dossier par langue).

## L’italien

La traduction anglaise est l’œuvre de pilotes bénévoles réunis avec l’aide du magazine *Cross Country* (XCMag) : Joseph Ahearne, Judith Mole, Leo Goodwin, John Williams et Scott Barrett, crédités dans `en/liminaire/colophon.md` et sur la page d’accueil. Comme pour l’italien et le persan, elle n’a ni encadré d’avertissement ni message sur le site.

La traduction italienne est l’œuvre de Mario Josè Marescalchi, crédité dans `it/liminaire/colophon.md`. C’est une traduction humaine, complète (glossaire, remerciements et quatrième de couverture compris) : comme pour le persan, elle n’a ni encadré d’avertissement ni message sur le site. Les schémas restent ceux de l’original, dans `images/`.

## Le néerlandais

La traduction néerlandaise est l’œuvre d’Egbert Heuvelman, pilote et membre de la commission de sécurité de la KNVvL (fédération néerlandaise), crédité dans `nl/liminaire/colophon.md` et sur la page d’accueil. Elle a été faite directement depuis le français avec l’aide de l’IA, et elle est en cours de relecture par des pilotes néerlandophones : elle a donc un encadré (`nl/liminaire/avertissement.md`) et un message sur le site, qui le disent et invitent à aider. Les trois schémas ont été traduits par Egbert (`images/nl/`), y compris l’infographie du voyage du héros, avec l’accord de Florent Salem.

## Le bulgare

La traduction bulgare est l’œuvre de Tihomir Ivanov, pilote bulgare, crédité dans `bg/liminaire/colophon.md` et sur la page d’accueil. Une première traduction a été faite depuis le français avec l’aide de l’IA par une autre pilote bulgare, puis Tihomir l’a entièrement retravaillée, en particulier les termes techniques : elle a donc un encadré (`bg/liminaire/avertissement.md`) et un message sur le site, qui le disent et invitent à aider. Le schéma de Reason a été traduit par le traducteur (`images/bg/`) ; le schéma de Wilde et l’infographie du voyage du héros restent ceux de l’original, dans `images/`.

## Le persan

La traduction persane est l’œuvre de Soheil Barikani et de sa compagnie Cloudbase, crédités dans `fa/liminaire/colophon.md`. Elle couvre tout le livre, glossaire et remerciements compris. Comme ce n’est pas une traduction automatique, elle n’a ni encadré d’avertissement ni message sur le site.

Le persan s’écrit de droite à gauche :

- `fa/metadata.yaml` déclare `lang: fa-IR` et `dir: rtl` ; le PDF est compilé avec LuaLaTeX, dont l’algorithme bidirectionnel place correctement les mots latins, les chiffres et les liens dans le texte persan ;
- la police est Vazirmatn (licence SIL OFL), fournie dans `fa/fonts/` : le Makefile la rend visible à rsvg-convert et à LuaLaTeX, l’EPUB l’embarque et le site la copie dans `fa/fonts/` ;
- `fa/livre.css` (lecture en ligne) et `fa/epub.css` (EPUB) mettent le texte de droite à gauche ;
- `couverture/quatrieme.py` aligne à droite une quatrième de couverture écrite en persan.

Les trois schémas (Reason, Wilde, voyage du héros) ont été traduits en persan par le traducteur : ils sont dans `images/fa/`, sous le même nom que les originaux.

## Règles de traduction

1. **Glossaire d'abord.** Les termes du [glossaire terminologique](glossaire-terminologique.md) ont un seul équivalent par langue. Pour en changer un, le modifier dans le glossaire et dans tous les chapitres concernés, dans la même PR.
2. **Notes et sources conservées.** Chaque note de bas de page est traduite et garde son identifiant d'origine. Les liens et les références bibliographiques sont repris tels quels.
3. **Chiffres inchangés.** Les chiffres de la FFVL et des autres sources sont reproduits tels quels. Si un chiffre a besoin de contexte pour un lecteur étranger, on ajoute une note de traduction, signalée comme telle.
4. **Fond inchangé.** On traduit, on n'améliore pas le propos. Une erreur repérée dans l'original se signale par une issue ou une PR sur le texte français, qui sera ensuite reportée dans toutes les langues.
5. **Mise en forme Markdown identique** : titres, attributs `{.unnumbered}`, tableaux, citations et appels de note au même endroit qu'en français.

## Contribuer comme traducteur ou relecteur natif

Les traductions de départ sont assistées par IA. Elles gagnent beaucoup à être relues par des pilotes dont c'est la langue maternelle.

1. Proposer ses corrections par une pull request sur les fichiers de sa langue (un chapitre par PR, c'est plus simple à relire).
2. Indiquer dans la PR le nom sous lequel on souhaite être crédité.
3. Le nom est ajouté au colophon de la langue (`liminaire/colophon.md`, ligne « Translation reviewed by », « Übersetzung durchgesehen von », « Traducción revisada por »).

Le livre reste sous licence CC BY-NC-ND 4.0 : les traductions sont publiées par l'auteur, et chaque contributeur accepte que ses corrections soient diffusées sous cette même licence.
