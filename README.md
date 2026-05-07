# OREGANO Knowledge Engineering

Two-part project analysing the [OREGANO](https://gitub.u-bordeaux.fr/erias/oregano) drug repositioning knowledge graph — a biomedical dataset of 823,005 triples linking compounds, proteins, genes, diseases, pathways and side effects across 18 relation types.

## Part 1 - Knowledge Graph Analysis and Ontology Construction

Analysis of the OREGANO knowledge graph structure and construction of a formal ontology:

- Relation type identification and frequency analysis across 823,005 triples
- Node type classification: 12 distinct types including COMPOUND, PROTEIN, GENE
- Ontology construction using owlready2 with domain/range constraints per relation
- First-order logic formalisation of all 18 predicates with quantified axioms
- Full OWL knowledge graph built with individuals, data properties and object properties
- Interactive subgraph visualisation using pyvis

## Part 2 - Graph Inference and Bayesian Reasoning

Extends Part 1 with inference and probabilistic reasoning over the knowledge graph:

- BFS-based inference of compound-disease links up to depth 4
- Scoring mechanism rewarding multi-pathway connectivity between compounds and diseases
- Bayesian network design over four variables: Compound, Protein, Gene, Disease
- Joint distribution: P(C, P, G, D) = P(C) P(P|C) P(G|C,P) P(D|C,G)
- Posterior estimation P(C|D) validated against known treatments in the graph
- Interactive Bayesian network visualisation: [bayesian_network.html](part2-inference/bayesian_network.html)

## Structure

part1-ontology/    - relation analysis, ontology construction, KG building
part2-inference/   - graph inference, Bayesian network, posterior estimation
data/              - place OREGANO .tsv files here (see data/README.md)

## Setup

pip install -r requirements.txt

Download the OREGANO dataset - see data/README.md.

## References

Myklebust, E.B., et al. (2022). Knowledge Graph Embedding for Drug Repositioning: A Case Study on OREGANO. Bioinformatics.