# Phase II GenAI interaction record

**Author:** Mai Elyamani  
**Tool:** Codex (OpenAI)  
**Scope:** Notebook `03_phase2_representations.ipynb`

## 1. Initial notebook implementation

I asked Codex to implement RQ3 in a standalone notebook using all 600 images from the three specified pairs. I specified that the saved 50-class predictions would define correctness, including errors into classes outside each pair.

Codex implemented batched extraction from the frozen CLIP image and text encoders. The notebook compared reconstructed scores with the saved cosine scores and distinguished the effective logit scale read from the checkpoint from the historical estimate. Codex added shared PCA and UMAP projections, cosine similarity heatmaps, and nearest-neighbor comparisons at k = 5, 10, and 20. It also compared image neighborhoods with paired text margins and selected gallery examples using reproducible score-based rules.

To assess the projections, Codex added trustworthiness and recovery of original cosine neighbors. For comparisons between correct predictions and errors within each true class, Codex added bootstrap intervals conditional on the fixed neighbor reference set. The notebook evaluated the hypotheses after execution and retained disagreements between image neighborhoods and text-based decisions.

## 2. Execution, correction, and verification

I asked Codex to run the notebook in a fresh kernel and verify image alignment, score reconstruction, and the saved figures. An initial run reached the projection analysis and failed on unescaped line breaks in two gallery labels. Codex corrected the labels and reran the notebook.

The completed Apple MPS run reproduced all 600 saved top-1 decisions, with a maximum absolute cosine difference of 3.576 × 10⁻⁷. Codex reopened the notebook, checked the saved figures and Plotly image identifiers, and verified the alignment of the 600 images with the saved prediction records.

## 3. Refinement of the completed report

I asked Codex to revise the Markdown so the notebook read as a completed academic report, reflect the finalized pair-selection criteria, and preserve the scientific content and saved outputs.

Codex revised all 11 Markdown cells. The notebook now states the agreed 33-attribute Jaccard rule and mean directional confusion, describes the completed analysis, and ends with scientific conclusions.
