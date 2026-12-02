# shariah-analytics

**Machine learning and text mining for classical Arabic Islamic legal (fiqh) texts.**

`shariah-analytics` turns the *Shari'ah analytics* workflow used in recent studies of
zakat, riba and currency terms into an open, tested Python toolkit with a point-and-click
application. It reads a folder of kitab files (plain text or OpenITI mARkdown), finds
concepts and Qur'anic quotations in them, and compares how the legal schools (madhhabs)
treat a concept.

| Feature | What it does |
| --- | --- |
| Arabic preprocessing | removes diacritics and tatweel, unifies alif / ya / ta marbuta, clitic-aware term matching (`ربا` also finds `الربا`, `بالربا`, `وللربا`) |
| Frequencies & statistics | counts per kitab, madhhab or surah; descriptive statistics; Kruskal-Wallis and chi-square tests |
| Concordance (KWIC) | keyword in context with an adjustable window (default 10 words), export to Excel |
| Qur'anic quotation detection | n-gram alignment of partial, unvocalised quotations against the Tanzil text |
| Citation networks | madhhab → kitab → verse graph, Jaccard / cosine similarity, Louvain communities, verses shared across schools, export to Gephi |
| Machine learning | semi-supervised passage classification from seed phrases (self-training), LDA topic models, hierarchical clustering (Jaccard, Ward), Multiple Correspondence Analysis |
| Visualisation | bar charts, Arabic word clouds, Sankey diagrams, layered networks, heatmaps, dendrograms |
| Interfaces | web application (Indonesian / English), command line, Python API |

## Installation

```bash
pip install "shariah-analytics[app]"
```

Python 3.10 or newer on Linux, macOS or Windows.

## Graphical application

```bash
shariah-analytics app
```

The browser opens with six tabs: **Data → Frequency → Concordance → Verses & Network →
Classification & Topics → Clusters & MCA**. Upload your `.txt` files (or a `.zip`) and a
metadata sheet with an `id` column matching the file names, e.g.

| id | title | author | madhhab | death_ce |
| --- | --- | --- | --- | --- |
| sarakhsi_mabsut | al-Mabsut | al-Sarakhsi | Hanafi | 1090 |

A small built-in sample lets you try every tab without your own data.

## Python API

```python
from shariah_analytics import Corpus, QuranQuoteDetector, count_terms, kwic, load_tanzil
from shariah_analytics import network, stats, viz

kitab = Corpus.from_directory("kitab/", metadata="metadata.csv")
quran = load_tanzil("quran-simple-clean.txt")          # or datasets.load_quran()

counts = count_terms(kitab, {"riba": ["ربا"], "dirham": ["درهم", "دراهم"]})
print(stats.kruskal_by_group(counts, "riba", "madhhab"))

concordance = kwic(kitab, "ربا", window=10)

quotes = QuranQuoteDetector(quran).detect(kitab)
graph = network.citation_network(quotes, group="madhhab")
viz.layered_network(graph).write_html("riba_network.html")
print(network.citation_similarity(quotes, by="madhhab"))
print(network.shared_verses(quotes, by="madhhab", min_groups=3))
```

## Command line

```bash
shariah-analytics count   kitab/ --metadata meta.csv --term ربا --term "ربا الفضل" -o counts.xlsx
shariah-analytics kwic    kitab/ --term ربا --window 10 -o riba_kwic.xlsx
shariah-analytics quotes  kitab/ --metadata meta.csv --quran quran-simple-clean.txt -o quotes.csv
shariah-analytics network kitab/ --metadata meta.csv --quran quran-simple-clean.txt -o network.html
```

## Data

The toolkit ships no copyrighted texts. The Qur'an is read from the
[Tanzil Project](https://tanzil.net) text (CC BY 3.0); `datasets.download_tanzil()` fetches
it. Classical fiqh texts are available from the [OpenITI](https://openiti.org) corpus.
The bundled `sample_data/kitab` texts are short synthetic passages for testing only.

## Development

```bash
pip install -e ".[dev]"
pytest --cov
```

Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Report bugs and ask
questions in the [issue tracker](https://github.com/AliHudzaifi/shariah-analytics/issues).

## Citing

If you use the toolkit, please cite the software paper (forthcoming) and the studies the
methods come from:

* Hudaefi, F. A., et al. (2026). Shari'ah analytics: Text mining al-Qur'an for zakat insights.
  *Digital Studies / Le champ numérique*, 16(1). https://doi.org/10.16995/dscn.23997
* Hudaefi, F. A., et al. (2026). Shari'ah analytics of riba. *Journal of Islamic Accounting
  and Business Research*. https://doi.org/10.1108/JIABR-04-2025-0244
* Hudaefi, F. A., et al. (2026). Shari'ah analytics of Arabic currency terms and implications
  for cryptocurrency. *Journal of Islamic Monetary Economics and Finance*, 12(1), 107–132.
  https://doi.org/10.21098/jimf.v12i1.3328

## License

BSD 3-Clause. See [LICENSE](LICENSE).
