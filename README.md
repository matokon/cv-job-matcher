# CV Job Matcher

Model uczenia maszynowego, który ocenia, jak bardzo CV pasuje do ogłoszenia o pracę.

## Co robi

- **Ocena dopasowania:** pasuje / częściowo / nie pasuje
- **% dopasowania:** jak pewny jest model
- **Umiejętności:** lista tych, które masz, i tych, których brakuje

Wszystko działa lokalnie, na własnej karcie graficznej. Projekt nie korzysta z API zewnętrznych modeli językowych.

## Dane

Zbiór [`cnamuangtoun/resume-job-description-fit`](https://huggingface.co/datasets/cnamuangtoun/resume-job-description-fit) z Hugging Face. Każdy wiersz to CV, ogłoszenie i ocena dopasowania.

## Plan

Porównuję trzy podejścia na tym samym zbiorze testowym:

| Krok | Podejście | Status |
|------|-----------|--------|
| 0 | Środowisko, wczytanie i obejrzenie danych | 🔄 w trakcie |
| 1 | Regresja logistyczna | ⏳ |
| 2 | Gradient boosting | ⏳ |
| 3 | Douczenie DistilBERT | ⏳ |

## Uruchomienie

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
jupyter notebook
```


## Wyniki


