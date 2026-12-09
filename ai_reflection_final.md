# AI Reflection

Phase 1 

GenAI-assisted: Zolboo Chimedregzen RQ2 (ChatGPT) & Favour Dilichukwu Ozioma RQ1 (Claude)

Human-only: Mai Elyamani (Data Visualization and Error Analysis) & Md Hassin Rahman Anoy (Dataset Preparation and CLIP Predictions)

Phase 2

GenAI-assisted: Mai Elyamani (PCA/UMAP and representation analysis) & Md Hassin Rahman Anoy (Image attribution using Occlusion and SmoothGrad)

Human-only: Zolboo Chimedregzen (class representation similarity and activation analysis) & Favour Dilichukwu Ozioma (embedding Maps, nearest Neighbors)

## 1. Did the two pairs formulate different questions or pursue different investigative directions?

**a. Did AI suggest questions or directions that the human-only pair did not consider?**

Yes. In Phase I, the AI-assisted pair investigated whether animals with more shared visual attributes were more likely to be confused. We used jaccard similarity and statistical tests, while the human-only pair compared both Jaccard and cosine similarity across different attribute subsets.

Yes. In Phase II, AI suggested using occlusion maps to see which image regions influenced CLIP’s preference between two labels. The human-only notebook focused on image embeddings and how class separation changed across transformer layers.

**b. Did the human-only pair pursue interesting directions that the AI pair overlooked?**

Yes. In Phase I, the human-only pair extended the investigation beyond top-1 classification errors by analyzing soft confusion across all 50 classes, including correctly classified images. They also compared cosine and Jaccard similarity using both the full 85 attributes and the 33 appearance-related attributes. These analyses were not explored in the AI-assisted notebook.

Yes, in Phase II, the human-only pair focused on how similarity between animal classes changed across CLIP's transformer layers.

## 2. How did the visualization designs developed by the two pairs differ?

**a. Did AI facilitate the exploration of design alternatives, implementation, or refinement?**

Yes. In Phase I, ChatGPT helped us with different visualizations. For example, we compared regular and clustered heatmaps and kept the clustered version because it made the patterns easier to see.
In Phase II, Codex helped us implement and compare PCA and UMAP, including checking how many original nearest neighbors each projection preserved. Claude helped build an interactive explorer that linked the UMAP plot to occlusion and gradient maps, so we could inspect the same image in both analyses.

**b. Were there inappropriate visualization suggestions or implementation issues introduced by AI?**

Some AI suggestions were more complicated than necessary. For example, ChatGPT suggested an interactive gallery of misclassified images, but we decided that a static gallery was sufficient and easier to present.

## 3. Did both pairs reach similar findings?

**a. Did either pair discover findings that the other pair overlooked?**

Both pairs found that CLIP made more mistakes for certain animal classes than others. For example, CLIP often classified blue whales as humpback whales, but rarely made the opposite mistake.

In Phase I the human-only pair examined how attribute similarity related to both top-1 errors and the probabilities assigned to alternative labels in its revised analysis, while the AI-assisted pair investigated whether shared attributes were related to confusion.

In Phase II, both representation showed similar patterns of class separation. 

**b. Did AI contribute to any misinterpretations?**

One possible issue was the statistical interpretation in Phase I. ChatGPT initially suggested a standard Spearman significance test, but we noticed that the animal pairs were not independent. We then used a class-label permutation test instead.

In Phase II, an AI-generated summary counted 43 whale images whose nearest neighbors favored the paired class while CLIP’s text scores favored the true class. Cross-checking the representation and attribution results showed that the correct count was 20. The summary had included tied neighbor votes, which the notebook already handled separately.

## 4. How did you collaborate with the AI?

**a. At which stages was AI most helpful or least helpful, and why?**

AI was most helpful when planning the methods. It was useful when we wanted to investigate a result further or compare different approaches.

**b. Where was human intervention particularly important, and why?**

Human intervention was important when evaluating AI suggestions and deciding which methods to keep. For example again, we questioned the Spearman significance test, chose a class-label permutation test or rejected the interactive gallery.

In Phase II, we looked at the images ourselves. Several wrong blue whale images showed a tail, and the seals mistaken for walruses were elephant seals.

**c. How did your way of working with AI evolve throughout the process, and what are the best practices you discovered?**

At first, we used AI to explore different possibilities. As the project progressed, we became more selective about the suggestions.

Switching roles between the two phases also gave us a chance to compare working with and without AI. We learned to always check what the AI had actually tested and to look at the results ourselves before using them.

## 5. When relevant, support your reflection with examples.

already explained multiple times in previous points
