<div align="center">
<!-- hero -->

# Sixteen · MBTI Personality Prediction

**Predicts a Myers–Briggs type from how a person writes, with a methodology you can check.**

[![Live demo](https://img.shields.io/badge/Live%20demo-shashvat--mbti.vercel.app-2ea44f?style=for-the-badge&logo=vercel&logoColor=white)](https://shashvat-mbti.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

<a href="https://shashvat-mbti.vercel.app"><img src="docs/demo/demo.gif" alt="Sixteen · MBTI Personality Prediction in action" width="880"></a>

<sub>Recorded on the live site · <a href="docs/demo/demo.mp4">full-quality video (MP4)</a></sub>

<!-- /hero -->
</div>

Indian Institute of Technology, Kanpur - 2023



![Myers Briggs Personality Types](static/images/personality-types.jpg)

## Project Purpose 

The purpose of this project is to predict personality types as one of the sixteen categories of Myers Briggs personality types (MBTI) based on the correlation between people's writing styles and their psychological personalities. We believe that social media gives people the platform to express themselves freely and openly and hence those posts can be an indicator of their personality type.  
We acknowledge the fact that all personality types are equal. 
You can visit this project's deployed site: **https://shashvat-mbti.vercel.app**

## Two applications in this repository

| Path | What it is | Deployed |
| --- | --- | --- |
| repository root | The original research project: the trained scikit-learn pipelines, the notebooks behind them, and a Flask service that predicts a type from a sample of someone's writing. | Container (see [DEPLOYMENT.md](DEPLOYMENT.md)) |
| [`web/`](web) | **Sixteen** — the questionnaire application. A 70-item graded forced-choice instrument in Next.js, with Firebase Authentication, a per-account result history, and the full profile for each of the sixteen types. | [shashvat-mbti.vercel.app](https://shashvat-mbti.vercel.app) |

The two are independent front doors onto the same idea and share the one
Firebase project (`mbpp-7347c`): the Flask service writes `/predictions` and
`/stats` through the Admin SDK, while the questionnaire writes
`/users/<uid>/results` as the signed-in user. `database.rules.json` at the root
covers both — deny by default, with each account granted access only to its own
results. See [`web/README.md`](web/README.md) for that app's setup, and
[`/methodology`](https://shashvat-mbti.vercel.app/methodology) for how the
instrument is scored and what it does not support.

## Tools & Modules Used

*   Machine Learning - Natural Language Processing | Classification Models | Scikit Learn | NLTK | Sentiment Analyzer | Pipeline | Imbalance Learn | TF-IDF
*   Data Analysis - Pandas | Numpy | Matplotlib
*   APP – Flask | Python
*   Templates – HTML | CSS | Bootstrap
*   Database – Firebase Realtime Database (project `mbpp-7347c`), with Cloud Firestore as a switchable alternative
*   Deployment - Netlify (frontend) | Docker container on Cloud Run (backend) | GCP

---

## Architecture

```
   browser ──► Netlify (static frontend, /api/* proxy)
                     │
                     ▼
        Docker container: Flask + gunicorn + 4 sklearn pipelines
                     │  Firebase Admin SDK
                     ▼
        Realtime Database  ·  /predictions  ·  /stats
```

Netlify serves the frontend and rewrites `/api/*` to the container, so the
browser only talks to the Netlify origin. Netlify cannot host the predictor
itself — its Functions runtime is JavaScript/Go, and the model stack needs
scikit-learn, scipy, NLTK corpora and 24 MB of joblib artifacts. The database is
reached only by the backend; no Firebase credentials are exposed to the browser
and `database.rules.json` denies all direct client access.

Every prediction — from the form or the API — is written automatically, along
with its four per-axis probabilities and the model version that produced it.
Writes are best-effort: if the database is unreachable the prediction still
returns, with `"stored": false` in the response and a `prediction_save_failed`
line in the logs. `DATABASE_BACKEND` selects `rtdb` (default) or `firestore`.

Full deployment instructions, including database rules, retention, Cloud Run
flags and Netlify build settings, are in [DEPLOYMENT.md](DEPLOYMENT.md).

### Layout

| Path | What it is |
| --- | --- |
| `mbpp/__init__.py` | app factory: config, logging, proxy trust, security headers, CORS, hooks |
| `mbpp/config.py` | env-driven config, strict validation in production |
| `mbpp/repository.py` | storage-agnostic base + backend selection (hashing, document shaping, credentials) |
| `mbpp/rtdb_repo.py` | Realtime Database persistence: push writes, transactional counters, key-ordered history |
| `mbpp/firestore_repo.py` | Cloud Firestore persistence, used when `DATABASE_BACKEND=firestore` |
| `mbpp/predictor.py` | model loading (once per process) and per-axis probabilities |
| `mbpp/preprocess.py` | feature engineering, unchanged in behaviour from training |
| `mbpp/service.py` | validation + predict + persist, shared by both entry points |
| `mbpp/routes/` | `web` (HTML), `api` (JSON, `/api/v1`), `health` (probes) |
| `tools/build_static.py` | renders the same templates into `dist/` for Netlify |
| `database.rules.json` | Realtime Database security rules and indexes |
| `firestore.rules`, `firestore.indexes.json` | equivalents for the Firestore backend |
| `tools/prune_predictions.py`, `tools/rebuild_stats.py` | retention and counter repair (RTDB has no server-side TTL) |
| `Dockerfile`, `docker-compose.yml` | production image; local stack |

### API

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/predict` | `{"text": "..."}` → type, per-axis probabilities, stored record id |
| `GET /api/v1/predictions` | recent predictions (`?limit=20&type=INFP`) |
| `GET /api/v1/stats` | aggregate counts (one small read, no scan) |
| `GET /api/v1/meta` | app version, model version, active database backend, request limits |
| `GET /healthz`, `GET /readyz` | liveness / readiness probes |

Errors are JSON with a stable `error.code`, and every response carries
`X-Request-ID` for log correlation. The Postman collection covers all of it.

---

## Running it

### Local (Docker)

```bash
docker compose up --build
curl -s -X POST localhost:8080/api/v1/predict \
     -H 'Content-Type: application/json' \
     -d '{"text":"welcome, nice to meet you"}'
```

`"stored": true` in the response means the write reached the database. To develop
without touching the real one, run `firebase emulators:start --only database` and
uncomment `FIREBASE_DATABASE_EMULATOR_HOST` in docker-compose.yml.

### Local (no Docker)

Requires Python 3.8 — `models/*.joblib` were serialised with scikit-learn 0.23.0
and cannot be loaded by newer versions (see the note in `requirements.txt` and
"Modernising the ML stack" in DEPLOYMENT.md).

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
python -m nltk.downloader punkt stopwords wordnet omw-1.4 averaged_perceptron_tagger
cp .env.example .env          # then fill in what you need
python app.py                 # http://127.0.0.1:5000
```

### Tests

```bash
pytest
```

The suite stubs the predictor, so it runs on any modern Python without the
pinned ML stack: it covers the HTTP contract, input validation, both persistence
backends, degraded-database behaviour, rate limiting and the Netlify build.

### Configuration

Every knob is an environment variable, documented in
[.env.example](.env.example). Production refuses to start without `SECRET_KEY`,
`FIREBASE_PROJECT_ID` or (for the RTDB backend) `FIREBASE_DATABASE_URL`, rather
than falling back to insecure defaults or silently failing every write.

## Methodology
1.  **Class Imbalance:** To examine the proportionality of each of the sixteen personality types, Matplotlib was used to plot the value counts of each of these sixteen types. Since the classes were heavily imbalanced, following steps were taken:

*   First step was to divide the single “type” feature into four features:
    *   Extroversion vs. Introversion
        *   I - 0
        *   E - 1
    *   Sensing vs. Intuition
        *   N - 0
        *   S - 1
    *   Thinking vs. Feeling
        *   F - 0   
        *   T - 1
    *   Judging vs. Perceiving
        *   P - 0
        *   J - 1
*   The second step was to use random under sampling technique when building machine learning model. 

2.  **Finding Correlation:** Pandas correlation method was used to plot the correlation matrix to look for the presence of any strong correlations between any of the four personality features. No correlation was found.

3.  **Feature Engineering:** Following steps were taken to prepare the data for machine learning models:

    **Cleaning the Data**
    *   Posts were converted into lower case.
    *   ||| and punctuations were replaced by spaces.
    *   Links and Emails were dropped.
    *   MBTI personality types were dropped. There was quite a few uses of these types in the posts and we didn’t find them adding any value.
    *   Words with one to two character length were dropped.
    *   The cleaned data generated after executing above steps was Lemmitized using NLTK Word Net Lemmitizer. Stop Words were dropped at this stage.
    *   The result of these steps stored as “clean posts” was cleaned and lemmatized set of words for each user.

    **Sentiment Scoring**
    Sentiment Intensity Analyzer was used to calculate compound, positive, negative and neutral sentiment score for each user using the clean posts.

    **Part of Speech Tagging**
    NLTK POS tagger was used to tag each word with its part of speech tag. The average number of each of the POS tags was calculated for each user based on the original posts. The POS tags included were – Noun, Pronoun, Verb, Adverb, Adjective, Conjunction, Determiners, Numbers, Prepositions, Particles and Punctuations.

    **Counting**
    Per user average counts were taken for number of question marks, exclamations, colons, emojis, words, unique words, upper case words, links, ellipses and images. These counts were our additional features for the machine learning models covered in next step.

4.  **Machine Learning Models:** This was our final step. Various classifications models were used in this step on the dataset.

    *   The data was split into X (input features) and y (target).
        *   X comprised of clean posts, compound sentiment score, pos tag counts, and various other counts.
        *   Y was set to four target features - is_Extrovert, is_Sensing, is_Thinking, is_Judging
    *   Preprocessing step was designed to vectorize the clean posts and to select k best features out of the other (non-word) features using column transformer.
    *   Since the data was imbalanced Imbalance Learn Pipeline was used to create the models. The pipeline was composed of preprocess (from the above step), random under sampler (to handle class imbalance) and the classification model.
    *   Following models were built, trained and tested on dataset:
        TF-IDF Logistic Regression
        Count Vectorized Logistic Regression
        TF-IDF Logistic Lasso
        Count Vectorized Logistic Lasso
        TF-IDF Logistic Ridge
        Count Vectorized Logistic Ridge
        TF-IDF Logistic Elasticnet
        TF-IDF Support Vector Classifier
        Count Vectorized Support Vector Classifier
        TF-IDF Naive Bayes
        Count Vectorized Naive Bayes
        TF-IDF Random Forest
        Count Vectorized Random Forest
    *   Evaluation Metrics – Accuracy, Precision, Recall, ROC-AUC and Average Precison_Recall_Score were used as the measures to evaluate the models and select the one performing the best.
    *   Final Model – Based on the scores for the evaluation metrics used, TF-IDF Logistic Regression Model was selected as the final model for predicting Myers Briggs personality type.


5.   **Feature Importance Using Final Model**

![EorI](static/images/extrovert_vs_introvert.png)    ![SorN](static/images/sensing_vs_intuition.png)
![TorF](static/images/thinking_vs_feeling.png)       ![JorP](static/images/judging_vs_perceiving.png)

6. **Challenges Faced & Conclusions Drawn:** 
    The dataset was heavily imbalanced with most people identifying as introverted (I) and Intuitive (N) rather than extroverted (E) and Sensitive (S). This caused all our models to have a hard time classifying Extroversion vs. Introversion and Sensitivity vs. Intuition. We were able to overcome this problem to some extent by using Imbalance Learn’s Random Under Sampling method. This improved the scores but not significantly. We also added extra words that didn’t seem to be very helpful in classifying a personality trait to the stop words list to make the model predict more efficiently. Our model is able to predict 2 to 4 traits out of a total of 4 traits and we consider this as success because even for human readers it is difficult to accurately predict a person’s Myers Briggs personality type.

    In our future efforts to improve this model, we plan to add more data specifically for the types that have low counts in our current dataset to balance the classes. We also want to implement a neural network based model in an attempt to see if that can outperform our current model in accurately predicting all 4 traits of the Myers Briggs personality type.

## Tech stack

Next.js · React · TypeScript · Tailwind CSS · Python · Firebase · Docker · Vercel

## Deployment

Deployed on Vercel from this repository: every push to the production branch ships automatically, and pushes that only touch this README or `docs/demo/` are skipped.

## License

See [LICENSE](LICENSE).
