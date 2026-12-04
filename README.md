# Caesar · Latin Super Bot

Caesar is a Python experiment that suggests grammatical descriptions for Latin word forms. Its [dataset](ML/datasets/wordstuff3.csv) pairs words with labels such as `plural`, `genitive`, and `indicative`. A form can have several labels: for example, the dataset lists *prōvinciae* under both `feminine` and `genitive`.

## Try a word

From the repository root, create a fresh Python 3.11 environment and install the dependencies. The bot also imports NLTK, so install it alongside the packages in the requirements file.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt nltk
cd ML
python - <<'PY'
from bots import LatinSuperBot

bot = LatinSuperBot("levenshtein")
print(bot.run("prōvinciae"))
PY
```

Run the example from `ML/` because the bot opens `datasets/wordstuff3.csv` relative to the working directory. The spelling-based mode compares the input with stored forms and returns up to ten labels. Labels can repeat, and a close spelling can belong to a different grammatical form.

## Explore the project

- [Bot implementation](ML/bots.py) contains the spelling-based matcher and an experimental cosine-similarity mode.
- [Cosine example](ML/test2.py) queries the form `regnem`. To try it from `ML/`, install the English spaCy vector model with `python -m spacy download en_core_web_md`, then run `python test2.py`.
- The two Selenium scripts, [datamining.py](ML/datamining.py) and [datamining2.py](ML/datamining2.py), collect examples and rewrite the dataset CSVs. The lookup example above uses the checked-in data directly.
