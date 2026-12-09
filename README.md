# CLIP-AwA2-Vis4AI
**Project:**  CLIP classification of visually similar animals  
**Model:** CLIP ViT-B/16 (OpenAI)  https://github.com/mlfoundations/open_clip https://arxiv.org/abs/2103.00020  
**Dataset:** Animals with Attributes 2 (AwA2)   https://cvml.ista.ac.at/AwA2/ https://arxiv.org/abs/1707.00600

We investigated how well the pretrained CLIP model distinguishes visually similar animal species in the AwA2 dataset.
In the phase 1, we treated CLIP as a black-box model by analyzing its predictions on the selected AwA2 images.   

### Phase I

We tried to answer the following questions: 

RQ1: Which animal classes does CLIP confuse most frequently? We analyzed classification errors and confusion patterns across 5000 images subset. The selected image filenames are provided in awa2_subset_5000.csv.  

RQ2: Are animals with more shared visual attributes more likely to be misclassified as each other? We focused on visually similar species and observed if shared visual attributes are associated with more frequent misclassifications.

**GenAI-assisted:** Zolboo Chimedregzen RQ2 (ChatGPT) & Favour Dilichukwu Ozioma RQ1 (Claude)

**Human-only:** Mai Elyamani (Data Visualization and Error Analysis) & Md Hassin Rahman Anoy (Dataset Preparation and CLIP Predictions)

### Phase II

RQ3: How can CLIP's learnt representations and image attribution help explain why certain animal species are confused while others are correctly recognized?

We analyzed 600 images from three selected animal pairs and explored representations using PCA, UMAP, t-SNE, embedding maps and nearest-neighbor analysis. In addition to that, we expanded our RQ on how representations changed across transformer layers and image attribution techniques.

**GenAI-assisted:** Mai Elyamani (PCA/UMAP and representation analysis) & Md Hassin Rahman Anoy (Image attribution using occlusion and gradient × input with SmoothGrad)

**Human-only:** Zolboo Chimedregzen (class representation similarity and activation analysis) & Favour Dilichukwu Ozioma (embedding Maps, nearest Neighbors)

## Phase I — Results and Findings

### Classification Performance

Both pairs evaluated pretrained CLIP ViT-B/16 on the same balanced subset of 5,000 AwA2 images, containing 100 images from each of the 50 animal classes.

- **Top-1 accuracy:** 92.08%
- **Correct predictions:** 4,604
- **Misclassifications:** 396
- **Top-5 accuracy (GenAI-assisted analysis):** 99.76%

### RQ1: Which animal classes does CLIP confuse most frequently?

The confusion matrix, per-class accuracy analysis, and misclassification gallery revealed that CLIP performs well overall but makes recurring errors between certain related animal classes.

The most frequent directional misclassifications were:

| True class | Predicted class | Errors |
|---|---|---:|
| Blue whale | Humpback whale | 67 |
| Ox | Buffalo | 26 |
| Ox | Cow | 24 |
| Rat | Mouse | 15 |
| Cow | Ox | 10 |
| Otter | Beaver | 10 |

Blue whale (28% accuracy) and ox (50% accuracy) were particularly challenging classes.

Following the midpoint feedback, the human-only pair extended the analysis to predicted probabilities across all 50 classes. Even among the 28 correctly classified blue whale images, CLIP assigned an average probability of 30.71% to humpback whale, revealing ambiguity beyond top-1 classification errors.

**Finding:** CLIP's errors are concentrated in specific animal classes, especially among visually or semantically related animals.

### RQ2: Are animals with more shared visual attributes more likely to be misclassified as each other?

Both pairs investigated the relationship between AwA2 attribute similarity and CLIP's classification confusion.

| Analysis | Human-only | GenAI-assisted |
|---|---|---|
| Attributes | All 85 binary attributes | 33 selected visual attributes |
| Similarity metric | Cosine similarity | Jaccard similarity |
| Class-pair analysis | 2,450 directed pairs | 1,225 undirected pairs |
| Spearman correlation | 0.237 | 0.2645 |
| Permutation test | 2,000 permutations | 5,000 permutations |
| Permutation p-value | ≈ 0.0005 | ≈ 0.0002 |

Both pairs found a statistically significant but weak positive association between attribute similarity and hard classification confusion.

Following the midpoint feedback, the human-only pair extended the analysis to soft confusion and compared cosine and Jaccard similarity across both the full 85 attributes and the 33 appearance-related attributes. Soft confusion showed consistently stronger correlations (ρ = 0.480–0.512) than hard confusion (ρ = 0.222–0.237), indicating that attribute similarity is more strongly associated with the probabilities assigned to alternative classes than with top-1 classification errors.

For example, blue whale and humpback whale have high cosine attribute similarity (0.929), and 67% of blue whale images were misclassified as humpback whale.

**Finding:** Shared annotated attributes are associated with classification confusion and predictive ambiguity, but attribute similarity alone does not fully explain CLIP's classification behavior. These results indicate association, not causation.


## Phase II — Results and Findings

### RQ3: How can CLIP's learned representations and image attribution help explain why certain animal species are confused while others are correctly recognized?

Both pairs worked with the same 600 images from 6 animal classes (100 images per class). We chose three animal pairs based on their attribute similarity and confusion rates from Phase I.

The human-only pair used t-SNE embedding maps, nearest-neighbor, class-average similarity and layer-wise activation analysis. The GenAI-assisted pair used PCA, UMAP, cosine similarity and nearest-neighbor analysis.

Important results:

| Animal pair | Mutual confusion | CLIP similarity | Silhouette score |
|---|---:|---:|---:|
| Blue whale – Humpback whale | 36.0% | 0.993 | 0.031 |
| German shepherd – Siamese cat | 0.0% | 0.855 | 0.305 |
| Seal – Walrus | 5.5% | 0.954 | 0.144 |

- **Blue whale and humpback whale:** Their average embeddings were the most similar (0.993) and their images were the least separated which matches high confusion between them.
- **German shepherd and Siamese cat:** Their embeddings were the most separated of the three pairs and CLIP did not confuse them with each other in our selected images, even though they shared many of the selected  attributes.
- **Seal and walrus:** Their embeddings were very similar (0.954), even though they shared fewer attributes.

The layer-wise analysis by the human pair showed that german shepherd - siamese cat became less similar in the later transformer layers. Blue whale and humpback whale remained the same.

The GenAI-assisted pair found similar patterns using PCA, UMAP, cosine similarity and nearest-neighbor analysis. Blue whale and humpback whale showed the greatest overlap, with 37.0% of their 10 nearest neighbors belonging to the paired class. German shepherd and Siamese cat showed strong separation, with 98.6% same-class neighbors, while seal and walrus showed intermediate overlap.

However, local image similarity did not always agree with CLIP's text-based classification. For example, one blue whale image had ten blue whale neighbors but was still classified as humpback whale. UMAP also preserved local neighborhoods better than PCA, although both projections lost information from the original embedding space.

### Image Attribution Analysis

The GenAI-assisted pair used two methods, occlusion and gradient × input, to see which parts of each image CLIP looks at. The two methods often showed different areas, so we based our results on occlusion.

CLIP did not look more at the background when it was wrong. For the whale images, the maps looked the same for correct and wrong predictions. In the examples, several wrong blue whale images showed a tail, and the seals mistaken for walruses were elephant seals. For correct walruses, CLIP looked at the tusks and whiskers.


### Overall Finding

Both pairs found that image representations matched some of the confusion patterns from Phase I. Blue whale and humpback whale had the highest confusion and the most similar average embeddings, while German shepherd and Siamese cat were easier to distinguish. Embedding similarity alone however does not explain every prediction. The attribution analysis also showed that CLIP does not make more mistakes because it looks at the background, and that for the whales the maps looked the same for correct and wrong predictions.

Also tested only 600 images from six selected animal classes, so these results might not apply to other animals.


## Final AI reflection

[`ai_reflection_final.md`](ai_reflection_final.md) is the final version of the reflection for both phases.

Please ignore `ai_reflection_midpoint.md` for the final submission.
