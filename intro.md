https://jjv.ie/bigdata/stic.pdf

I started my research journey with psychometrics and adaptive tests.
It was motivated by 20Q systems like Akinator, that can guess a target by asking few questions.

I started my AI research journey with recommender systems.
It is technically possible to implement $k$ nearest neighbors in SQL, but I don't recommend it.

After some time, I discovered that collaborative filtering is similar to multidimensional item response theory. Both are latent models. Yoav Bergner actually made a similar connection (EDM 2012), which led us to collaborate in order to learn a bigger family of models (Psychometrika 2022).

At my thesis defense, one member of the jury asked a question: can your work be adapted to the case in which knowledge is evolving? It was a hard question to me. A bit later, during my postdoc, I realized that most student models were logistic regression with temporal features (wait, it's all logistic regression?).
It led me to propose both a new student model, and a broader family of student models (AAAI 2019).

Adaptively collected data has bias. And there is not much that can be concluded from a given dataset at a point in time.

So we should conduct real-world experiments. Regulation is digging its own grave.

The fact of being able to scale logistic regression offers new possibilities. Erva could analyze millions of data and check the impact of training difficulty on student outcomes.

The fact of being able to do in-context learning also provides new opportunities.

- Pix
- Pass Culture
