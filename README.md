# Gordon Chau

**Undergraduate Researcher in Natural Language Processing · New York University**

I am a B.A. candidate in Computer Science with a minor in Mathematics at
New York University (expected May 2027). My research interests lie in
natural language processing, machine learning evaluation, and the
reliability of AI systems — in particular, how models fail, how those
failures can be measured rigorously, and how they might be mitigated.

I currently contribute to the Termolator project at NYU Courant, working
on automatic terminology extraction, multilingual pipeline reliability,
and corpus-based evaluation. More broadly, I am interested in trustworthy
and secure AI, including the robustness of language and representation-
learning systems under distribution shift and adversarial perturbation.

[LinkedIn](https://www.linkedin.com/in/gordonzou1) ·
[Email](mailto:gordonchauhongching@gmail.com)

## Research interests

- Natural language processing and computational linguistics
- Machine learning evaluation, error analysis, and reproducibility
- Automatic terminology extraction and multilingual NLP
- Information diffusion on networks
- Trustworthy AI and AI security (emerging interest)

## Selected research

### Termolator: automatic terminology extraction

Contributions to an existing terminology-extraction system developed at
NYU Courant. The work focuses on the reliability of multilingual
extraction pipelines and on corpus-based evaluation: how extraction
quality varies across corpora and languages, and where systematic errors
arise. Contributions include pipeline refactoring, evaluation across four
corpora, and cross-lingual error analysis characterising failure modes
by language and corpus characteristics.

[Repository](https://github.com/kechavious/The_Termolator)

### News topic classification: TF–IDF baselines and BERT

A collaborative study comparing classical machine-learning baselines with
a fine-tuned transformer model for news topic classification on the AG
News corpus (108,000 training examples; 7,600 test examples). Fine-tuned
BERT achieves 94.25% test accuracy, outperforming TF–IDF with logistic
regression by 2.45 percentage points and TF–IDF with Naive Bayes by 4.01
points. Beyond aggregate accuracy, the study conducts paired statistical
analysis (bootstrap 95% confidence intervals; McNemar's test) and
qualitative error analysis on saved predictions, so that every reported
comparison can be audited from the released artefacts.

[Repository](https://github.com/kechavious/News-Topic-Classification-Using-Machine-Learning-and-Transformer-Based-Models) ·
[Manuscript](https://github.com/kechavious/News-Topic-Classification-Using-Machine-Learning-and-Transformer-Based-Models/blob/main/writeup/paper.pdf)

### Network topology and finite-horizon diffusion dynamics

A reproducible simulation study of how network topology shapes
information diffusion over a finite time horizon. Using seeded
simulations on 800-node Erdős–Rényi, Barabási–Albert, and
Watts–Strogatz networks (five independent graph replicates per setting;
30 simulations per transmission probability; 22,050 trial outcomes in
total), the study finds that topology rankings depend on the summary
metric chosen: Barabási–Albert networks reach 50% adoption at a lower
fitted midpoint than Erdős–Rényi networks (0.111 vs. 0.139), yet both
reach the sampled 80% adoption threshold at the same transmission
probability (p = 0.20). Finite-horizon diffusion therefore cannot be
summarised by a single statistic without loss. This is a stylised study
on synthetic networks, and its results characterise the model rather
than diffusion on real social platforms.

[Repository](https://github.com/kechavious/network-topology-diffusion) ·
[Manuscript](https://github.com/kechavious/network-topology-diffusion/blob/main/docs/paper.pdf)

## Methods and tools

**Languages:** Python · Java · TypeScript / JavaScript · SQL

**Machine learning & NLP:** PyTorch · Hugging Face Transformers ·
scikit-learn · BERT · corpus evaluation · error analysis

**Software & data systems:** React · Next.js · Spring Boot · REST APIs ·
Apache Spark · Apache Flink · Apache Kafka · Git · GitHub Actions · Linux

## Background

**New York University** — B.A. in Computer Science, minor in Mathematics,
expected May 2027.

Outside research, I build the frontend of
[Seeding Sage](https://seedingsage.com/), a financial-education platform.
I previously worked on distributed data pipelines at China Merchants
Group, backend services at ETH Tech, and a generative-AI research survey
during an apprenticeship at Shopee.

Based in the New York metropolitan area.
