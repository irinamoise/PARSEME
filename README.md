# PARSEME

## Project Summary

PARSEME is an NLP research project by Irina Moise for the automatic identification of multiword expressions (MWEs) across 17 languages. It is based on the author's bachelor's thesis, **Automatic Identification of Multiword Expressions**, and explores the PARSEME 2.0 Subtask 1 datasets and taxonomies.

MWEs are word combinations whose meanings cannot easily be derived from their individual parts. They may be continuous or discontinuous, overlap with one another, and belong to verbal, nominal, adjectival/adverbial, or functional categories. The project evaluates MWE identification using both token-level and strict MWE-span metrics.

## Approaches

- **Rule-based system:** Uses universal two-word morphological patterns based on POS tags as a fast, interpretable baseline.
- **MorphoFiltered-Gemini:** Uses Gemini 2.0 Flash-Lite to detect and classify MWE spans, followed by POS and structural filtering to reduce overgeneration.
- **Transformer architecture:** Converts annotations into a custom BIOES+ representation and fine-tunes cross-lingual encoders for sequence tagging.

The transformer experiments compare mBERT, WikiNEuRal, and XLM-RoBERTa. The final BIOES+XLM-R configuration achieved **58.25% global MWE-based F1** and **64.74% global token-based F1**, establishing a new state-of-the-art result over MTLB-STRUCT. It was especially effective for discontinuous MWEs and expressions unseen in training.

## Key Findings

- Morphological rules work well for some languages but generalize poorly across complex and flexible language structures.
- Gemini can identify candidate MWEs, but tends to overgenerate compositional phrases and is sensitive to exact span boundaries.
- Cross-lingual transformers consistently outperform rule-based and LLM-post-processing approaches.
- XLM-RoBERTa performs best across most of the 17 languages, while single-token MWEs remain difficult for sequence-labeling models.
- High overall scores can conceal weak generalization: Romanian reached 83.9% overall F1 but only 7.06% F1 on unseen expressions.

## Future Work

Planned improvements include adding a CRF classification head and moving from one large 633-label output space to a multi-task setup that predicts basic BIOES boundaries first and MWE categories second. These changes aim to improve single-token detection, reduce false positives, and handle sparse low-resource data more effectively.
