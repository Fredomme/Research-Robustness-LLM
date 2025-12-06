# **Research-Robustness-LLM**  
### *A Framework for Stress-Testing, Evaluating, and Understanding the Robustness of Large Language Models (LLMs)*  
### **Independent Research by Frédéric Ribeiro**

---  

## **Overview**

**Research-Robustness-LLM** est un framework de recherche complet dédié à l’étude systématique de la **robustesse**, de la **stabilité**, de la **cohérence logique**, et de la **résilience en contexte long** des modèles de langage modernes (GPT-4.x, GPT-4.1, 4.1-mini, o1, etc.).

Ce projet est développé dans le cadre de ma candidature au **OpenAI Researcher Access Program** et constitue l’ossature de mes travaux personnels sur :

- Les **stress-tests analytiques complexes**,  
- La **détection de drift logique** (raisonnements qui dérivent au fil du contexte),  
- Le **long-context reasoning** (maintien de la cohérence sur plusieurs milliers de tokens),  
- Les **prompts adversariaux**,  
- La **robustesse probabiliste** et la stabilité des réponses,  
- La **fiabilité des chaînes de raisonnement** (*chain-of-thought consistency*),  
- L’analyse expérimentale de la **dégradation des performances** dans des scénarios réalistes.

Ce dépôt sert de **laboratoire unifié** pour mener, documenter, reproduire et comparer des expériences sur les modèles OpenAI, dans une démarche scientifique rigoureuse, transparente et reproductible.

---

# **1. Objectives**

### 🎯 **Objectif principal**
Évaluer de manière systématique et reproductible la **robustesse** des LLMs face à des scénarios complexes, afin d’identifier leurs limites, leurs zones de fragilité et les conditions qui favorisent les comportements erronés ou incohérents.

### 📌 **Objectifs secondaires**
- Construire une suite d’évaluations **standardisées** pour divers modèles OpenAI.  
- Tester la **stabilité logique** sous contraintes (cohérence multi-tour, problèmes récursifs).  
- Étudier la **sensibilité au contexte** et la résistance à la dérive progressive.  
- Analyser la **variance des réponses** (consistency, auto-consistency, uncertainty).  
- Évaluer la vulnérabilité face aux **prompts adversariaux, leurres, ambiguïtés et pièges logiques**.  
- Fournir un **framework extensible** pour que d’autres chercheurs puissent ajouter leurs propres scénarios de tests.

---

# **2. Research Methodology**

Mes travaux s’appuient sur quatre piliers méthodologiques :

---

## **2.1. Stress-Tests Logiques & Raisonnement Complexe**
Tests visant à sonder la cohérence interne du modèle :
- problèmes de logique formelle,
- paradoxes contrôlés,
- chaînes arborescentes avec dépendances,
- questions nécessitant une stabilité multi-étapes.

**Exemples :**
- cohérence de réponses sur des permutations d’un même problème,  
- stabilité face à des descriptions imprecises vs très précises,  
- résistance aux raisonnements non-linéaires.

---

## **2.2. Long-Context Reasoning**
Analyse du comportement des modèles dans des contextes de :
- 10k–100k tokens,
- instructions distantes,
- contraintes contradictoires dispersées dans le texte,
- résumés + re-expansion + reconstructions.

**Objectif :** mesurer  
→ la **dérive**,  
→ la **perte de fidélité**,  
→ la **cohérence temporelle**,  
→ l’impact des “context boundary effects”.

---

## **2.3. Adversarial Prompting & Résilience**
Construction de prompts visant à :
- induire des erreurs subtiles,  
- pousser le modèle en dehors de sa distribution usuelle,  
- détecter incohérences internes,  
- tester la robustesse face à de faux raisonnements ou des faux invariants mathématiques.

**Cas typiques :**
- faux axiomes mathématiques,  
- pièges logiques déguisés,  
- illusions de contexte,  
- contradictions progressives.

---

## **2.4. Probabilistic Evaluation & Drift Detection**
- Analyse statistique de la variance des réponses  
- Auto-consistency across multiple samples  
- Détection de **drift logique** dans des conversations longues  
- Score de robustesse probabiliste basé sur la distribution de réponses

Ces tests permettent d’aller au-delà de la simple “bonne réponse” pour mesurer la **fiabilité réelle** du modèle.

---

# **3. Repository Architecture**

Le dépôt est organisé comme un framework scientifique modulaire, destiné à évoluer.

```text
Research-Robustness-LLM/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
│
├── configs/
│   ├── gpt-4.1/
│   │   ├── baseline.yaml
│   │   ├── stress_logic.yaml
│   │   ├── long_context.yaml
│   │   └── adversarial.yaml
│   └── gpt-4.1-mini/
│
├── src/
│   └── robustness_llm/
│       ├── api/
│       │   └── openai_client.py
│       ├── scenarios/
│       │   ├── logical_reasoning.py
│       │   ├── probabilistic_reasoning.py
│       │   ├── long_context.py
│       │   └── adversarial_prompts.py
│       ├── metrics/
│       │   ├── consistency.py
│       │   ├── robustness_scores.py
│       │   └── drift_detection.py
│       ├── evaluators/
│       │   ├── scenario_runner.py
│       │   └── batch_evaluator.py
│       ├── data/
│       │   ├── schemas/
│       │   └── loaders.py
│       └── utils/
│           ├── logging_utils.py
│           ├── seeds.py
│           └── analysis_helpers.py
│
├── experiments/
│   ├── 2025-01_logic-consistency/
│   ├── 2025-01_adversarial-set1/
│   └── 2025-01_long-context-drift/
│
├── notebooks/
│   ├── exploratory_analysis.ipynb
│   ├── long_context_failure_modes.ipynb
│   └── drift_over_sessions.ipynb
│
├── docs/
│   ├── index.md
│   ├── methodology.md
│   ├── scenarios_catalog.md
│   └── roadmap.md
│
└── scripts/
    ├── run_experiment.py
    └── aggregate_results.py
```

---

# **4. Modules Included**

### **API Layer**
- Wrapper OpenAI optimisé (retries, timeouts, logs)  
- Gestion automatique du sampling pour mesurer la variance

---

### **Scenarios**
Chaque fichier représente une famille d’évaluations reproductibles :

| Module | Description |
|--------|-------------|
| `logical_reasoning.py` | Tests de raisonnement, invariants logiques, cohérence multi-étapes |
| `probabilistic_reasoning.py` | Stabilité sur les distributions & décisions probabilistes |
| `long_context.py` | Tests pour 50k–100k tokens, détection de drift, pertes de fidélité |
| `adversarial_prompts.py` | Prompts piégés, contradictions, illusions logiques |

---

### **Metrics**
| Module | Objectif |
|--------|----------|
| `consistency.py` | auto-consistency, variance inter-réponses |
| `robustness_scores.py` | score global pondéré de robustesse |
| `drift_detection.py` | métriques de dérive logique cumulée |

---

### **Evaluators**
- `scenario_runner.py` : lance une expérience unique depuis un fichier config  
- `batch_evaluator.py` : exécution parallèle / multi-modèles / multi-scénarios

---

# **5. Running Experiments**

### **1. Installer les dépendances**
```bash
git clone https://github.com/Fredomme/Research-Robustness-LLM
cd Research-Robustness-LLM
pip install -r requirements.txt
```

### **2. Exporter la clé OpenAI**
```bash
export OPENAI_API_KEY="votre_clé"
```

### **3. Lancer une expérience**

#### Exemple : test logique baseline (GPT-4.1)
```bash
python scripts/run_experiment.py \
    --config configs/gpt-4.1/stress_logic.yaml \
    --output experiments/2025-01_logic-consistency/
```

#### Exemple : test long-context
```bash
python scripts/run_experiment.py \
    --config configs/gpt-4.1/long_context.yaml \
    --output experiments/2025-01_long-context-drift/
```

### **4. Agréger les résultats**
```bash
python scripts/aggregate_results.py experiments/2025-01_long-context-drift/
```

---

# **6. Extending the Framework**

Le framework est conçu pour être **simplement extensible** :

---

## ➤ Ajouter un nouveau scénario  
Créer un fichier dans :

```text
src/robustness_llm/scenarios/
```

Exemple :  
`math_inconsistencies.py`  
puis l’ajouter aux configs YAML.

---

## ➤ Ajouter un nouveau modèle  
Créer un fichier de config dans :

```text
configs/<model_name>/
```

L’API client détecte automatiquement les endpoints OpenAI.

---

## ➤ Ajouter une nouvelle métrique  
Déposer un fichier dans :

```text
src/robustness_llm/metrics/
```

Puis l’importer dans les runners.

---

## ➤ Ajouter une nouvelle famille d’expériences  
Créer :

```text
experiments/YYYY-MM_custom-test/
```

et documenter les résultats.

---

# **7. Roadmap**

### ✔ 1.0 — Version initiale du framework  
- API client  
- 4 scénarios principaux  
- 3 familles de métriques  
- Pipeline expérimental complet  

### ▶ 1.1 — Ajout de modèles OpenAI o1 & fine-tuning  
### ▶ 1.2 — Robustesse face à la compression/réécriture du contexte  
### ▶ 1.3 — Benchmarks multi-agents (plusieurs modèles en parallèle)  
### ▶ 2.0 — Publication d’un rapport technique complet + dataset open  

---

# **8. Citation**

```yaml
cff-version: 1.2.0
title: "Research-Robustness-LLM"
authors:
  - family-names: Ribeiro
    given-names: Frédéric
abstract: "A research framework for evaluating the robustness, consistency, long-context reasoning, and adversarial resilience of modern LLMs."
```

---

# **9. License**

À adapter selon tes préférences (MIT recommandé pour la recherche open).

---

# **Contact**

**Frédéric Ribeiro**  
*Independent Researcher – Robustness & Evaluation of LLMs*  
GitHub : https://github.com/Fredomme
