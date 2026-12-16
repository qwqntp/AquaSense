# AquaSense – Project Overview

## 1. Project Vision

**AquaSense** is an intelligent aquarium knowledge and ecosystem management platform designed to help aquarists make informed, evidence-based decisions when selecting species, managing aquarium environments, and building compatible aquatic communities.

Rather than being a conventional aquarium encyclopedia, AquaSense aims to combine biological knowledge, ecological reasoning, community observations, and machine learning to provide context-aware recommendations.

**Core vision:** Help aquarists understand not only which species can coexist, but also why they are compatible, under what conditions, and how reliable that assessment is.

## 2. Core Features

### 2.1. Species Encyclopedia

A comprehensive knowledge base covering freshwater fish, shrimp, snails, aquatic plants, and other aquarium organisms.

Each species profile includes:
- Scientific and common names, taxonomy, and natural habitat.
- Physical characteristics and adult size.
- Behavioral traits and temperament.
- Dietary requirements and feeding behavior.
- Water parameters: temperature, pH, GH, and KH.
- Habitat preferences and ecological requirements.
- Care difficulty, lifespan, and breeding information.
- References and evidence supporting individual attributes.

### 2.2. Species Compatibility Assessment

Evaluate whether multiple species can coexist in the same aquarium.

The assessment considers:
- Water parameter compatibility.
- Adult size differences and predation risks.
- Aggression and territorial behavior.
- Habitat and swimming-zone overlap.
- Feeding competition.
- Ecological and environmental requirements.

Results should include:
- Compatibility and suitability assessment.
- Identified risk factors.
- Explanations behind the assessment.
- Confidence level and supporting evidence.

Compatibility should not be represented as an absolute Yes/No decision. The system must account for environmental conditions and uncertainty.

### 2.3. Population-aware Assessment

Recognize that individuals and populations of the same species may have different husbandry histories and environmental tolerances.

Distinguish between:

- **Natural Habitat Parameters:** Conditions documented in wild populations.
- **Captive Husbandry Parameters:** Conditions documented in aquarium environments.
- **Population-specific Parameters:** Observations associated with particular geographic populations or breeding lineages.
- **Individual / Batch Acclimation:** Known environmental history of a specific group of organisms.

The system must distinguish genetic adaptation from acclimation and avoid assuming that captive-bred organisms automatically have different physiological requirements.

### 2.4. Aquarium Community Builder

Allow users to create virtual aquarium profiles and design aquatic communities based on their actual aquarium conditions.

Users can define:
- Aquarium dimensions and volume.
- Temperature, pH, GH, and KH.
- Filtration and environmental conditions.
- Plants, hardscape, and habitat structure.
- Species selection and population sizes.

The system evaluates:
- Environmental suitability.
- Inter-species compatibility.
- Predation and behavioral risks.
- Bioload and population balance.
- Habitat utilization and resource competition.

The goal is to evaluate the entire community rather than simply combining individual pairwise compatibility scores.

### 2.5. Community-driven Knowledge Base

Allow aquarists and breeders to contribute real-world observations.

Contributions may include:
- Species and population origins.
- Captive-breeding history.
- Water parameters.
- Observation duration.
- Health and behavioral outcomes.
- Breeding success and long-term observations.

Submitted information should undergo quality assessment and evidence verification before influencing reference data or predictive models.

### 2.6. AI-assisted Knowledge Discovery

Provide an intelligent assistant for exploring species information and aquarium care knowledge.

Potential capabilities:
- Natural-language species search.
- Context-aware care recommendations.
- Explanations of compatibility assessments.
- Retrieval of supporting biological references.
- Species identification from uploaded images.

AI-generated information must remain grounded in reliable knowledge sources and clearly distinguish established facts from uncertain recommendations.

## 3. Intelligent Assessment & Machine Learning

AquaSense combines biological rules with data-driven prediction.

### Rule-based Assessment

Use established biological and ecological constraints to identify incompatibilities and potential risks.

Examples include:
- Incompatible environmental requirements.
- Significant predation risks.
- Aggressive or territorial interactions.
- Unsuitable habitat conditions.

### Machine Learning Prediction

Use validated species attributes and documented co-habitation observations to identify more complex relationships and estimate compatibility or environmental suitability.

Potential approaches include:
- Classification models for compatibility assessment.
- Population-aware and hierarchical modeling.
- Feature importance and explainability.
- Uncertainty estimation and confidence calibration.

### Explainable Recommendations

Predictions should explain the factors influencing each assessment rather than returning an unexplained score.

The system should distinguish:
- Biological constraints.
- Observed compatibility evidence.
- Model predictions.
- Missing or insufficient information.

Machine learning must not override established biological safety constraints.

## 4. Scientific Data Principles

AquaSense follows several fundamental principles:

1. **Species is not Population:** Species-level reference data must remain distinct from population-specific observations.
2. **Survival is not Optimality:** Survival under certain conditions does not prove long-term health, optimal growth, or reproductive success.
3. **Acclimation is not Genetic Adaptation:** Short-term or individual environmental tolerance must not be interpreted as inherited adaptation.
4. **Evidence over Assumptions:** Recommendations should be supported by traceable sources and documented observations.
5. **Uncertainty is Important:** Missing or conflicting evidence must be communicated rather than hidden behind arbitrary scores.
6. **Context Matters:** Compatibility depends on the species, population, aquarium environment, and interactions within the entire community.

## 5. Long-term Vision

AquaSense aims to evolve into a community-driven, evidence-based aquatic knowledge platform.

Future possibilities include:
- Advanced multi-species compatibility optimization.
- Breeding and reproductive suitability assessment.
- Water parameter monitoring and environmental trend analysis.
- Aquarium health and disease knowledge.
- Computer vision for species identification.
- Personalized ecosystem recommendations.
- A growing biological observation database contributed by aquarists and breeders.

## 6. Product Differentiation

AquaSense differentiates itself from conventional aquarium information websites through three interconnected capabilities:

- **Biological Knowledge:** Structured, traceable information about aquatic organisms.
- **Ecological Reasoning:** Evaluation of relationships between species and their environment.
- **Predictive Intelligence:** Context-aware assessments supported by machine learning and real-world observations.

**AquaSense is not merely a species encyclopedia. It is an intelligent decision-support platform for designing and maintaining healthier, more sustainable aquarium ecosystems.**