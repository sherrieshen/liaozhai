
# *Liaozhai* dataset

This repository contains the dataset introduced in the paper [*Liaozhai* through the Looking-Glass: On Paratextual Explicitation of Culture-Bound Terms in Machine Translation](https://arxiv.org/abs/2509.23395).

## Structure

The dataset is released with the following structure:

- `annotations/` containing all expert-aligned paratexts and their corresponding annotations (**annotations.csv**), as well as the log of typographical corrections (**corrections.md**);
- `source/` providing the Chinese source texts in JSON format, organized into <code style="background:none">classical/</code> and <code style="background:none">contemporary/</code> subdirectories; and
- `translations/` providing paratexts from the five English translations (<code style="background:none">1880_giles/</code>, <code style="background:none">1982_lu_etal/</code>, <code style="background:none">1989_mair_and_mair/</code>, <code style="background:none">2006_minford</code>, and <code style="background:none">2008_sondergard</code>) in **main.json** files.


In **annotations.csv**, translator cells are coded as follows:
- blank cell → translator did not translate the story containing the term appears.
- (dash) → translator translated the story but did not paratextually explicitate the term.
- any other value → translator's paratextual explicitation for that term.

Each **main.json** file contains entries corresponding to texts in the collection, presented in order of appearance. Possible metadata fields for an entry include:

- **id**: the global identifier with regards to the Chinese source text.
- **title**: the story title.
- **content**: the story body.
- **commentary**: curator notes on literary significance.
- **notes**: translator paratexts, in the form of footnotes or endnotes.

## License

This dataset is released under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license.

For details on use, sharing, and adaptation, please refer to the LICENSE file.

## Acknowledgements

This work received funding from the EU's Horizon Europe (HE) Research and Innovation programme [grant numbers 101070631, 101070350] and from UK Research and Innovation under the UK government's HE funding guarantee [grant numbers 10039436, 10052546].