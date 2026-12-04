# 영화 추천 비교 웹서비스 / Movie Recommender Comparison

A static website (plain HTML, no build step) that compares movie recommendations from three models:
**TF-IDF**, **Word2Vec** and **Sentence-BERT**.

The models run in Python **before** deployment. Their Top-5 results for every movie are exported to
`data/recommendations.json`, and the page only reads that file. Vercel serves static files, so no Python
server is needed.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page (HTML, CSS, JS in one file) |
| `data/recommendations.json` | Pre-computed recommendations (currently **sample data**) |
| `README.md` | This file |

## 1. Replace the sample data

Export your real results from the Python analysis (the script Antigravity wrote) into
`data/recommendations.json` with this structure, and remove `"sample": true`:

```json
{
  "movies": [
    {
      "title": "제주의 파도의 비밀 001",
      "year": 2000,
      "rating": 5.1,
      "genres": ["코미디", "미스터리"],
      "overview": "제주도의 작은 해안마을을 배경으로 ...",
      "recs": {
        "tfidf":    [{"title": "...", "genres": ["..."], "score": 0.52}],
        "word2vec": [{"title": "...", "genres": ["..."], "score": 0.88}],
        "sbert":    [{"title": "...", "genres": ["..."], "score": 0.77}]
      }
    }
  ]
}
```

- Each model list holds the 5 most similar movies, excluding the movie itself, sorted by score (high to low).
- `score` is cosine similarity, 0 to 1.
- `genres` must be plain names (already parsed from the JSON strings), not the raw JSON text.
- Save the file as UTF-8.

## 2. Run locally

Opening `index.html` by double-click will not work because browsers block `fetch` on `file://`. Use:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## 3. Deploy: GitHub to Vercel

1. Put these files in a GitHub repository (`index.html` and `data/` at the repository root).
2. In Vercel: **Add New, Project**, import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.
4. Every `git push` redeploys automatically.

If the page shows "데이터를 불러오지 못했습니다", check that `data/recommendations.json` is in the repository and is valid JSON.

## 4. QR code (bonus for the report)

Copy your Vercel URL and generate a QR code, for example:

```python
import qrcode
qrcode.make("https://YOUR-PROJECT.vercel.app").save("qr.png")  # pip install qrcode[pil]
```

Insert the URL and `qr.png` into the analysis report (Word).
