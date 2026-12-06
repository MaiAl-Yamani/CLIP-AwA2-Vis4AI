# AI reflection, RQ1: classification and confusion analysis

Team Neural Canvas, AI and Visualization UE, Phase I

## What I did

I used Claude to build one Colab notebook for RQ1. I gave it nine prompts, one per section, from setup to summary. I changed one suggestion (downloads moved to Drive) and accepted the other eight as given. The notebook runs CLIP ViT-B/16 on 5,000 AwA2 images (50 classes, 100 each): 92.1% top-1 accuracy, 99.8% top-5, 395 errors.

After the midpoint feedback I added three things: the confusion matrix ordered by hierarchical clustering, an analysis of all 50 scores per image, and a confusion matrix linked to a bar chart. The figure shows the result. Clicking a row of the matrix fills the bar chart with that class's errors. Two rows are selected here. The live version is in the [explorer page](https://dili-wien.github.io/clip-confusion-explorer/).

![Clustered confusion matrix linked to bar charts of the errors for blue whale and ox](rq1_matrix_and_bars.png)

## Decisions

- Model and prompt. The QuickGELU version, which matches OpenAI's weights, and one wording: "a photo of a {}."
- Looking past the error list. With only 395 errors, I also checked where the true class ranked. In 78% of errors it was second.
- Ordering. Average-linkage clustering on how often two classes are confused. It puts all seven confusable sets next to each other: the two whales, ox with cow and buffalo, mouse with rat and hamster, otter with beaver and seal, the apes, the two cats, and seal with walrus.
- Groups. Claude chose 11 animal groups and I did not check them against a taxonomy. 79.7% of errors stay inside the true class's group, against 10.1% expected by chance.

## What the 50 scores show

CLIP is confident when right (average 0.92) and less so when wrong (0.64), and its confidence is well calibrated (error 0.02). It still makes confident mistakes: 32 errors are above 0.9, for example gorilla called chimpanzee at 0.98. Lion, tiger, elephant and giraffe have no errors, yet their probability still leaks to sensible neighbors (lion to tiger and bobcat). The error matrix cannot show that. It is also a weak input for clustering: 92% of class pairs have no errors, so their order is arbitrary. Clustering the average probabilities instead fixes this.

## Errors in the AI's work

My log recorded no failures. Checking the notebook against its own output found two.

- A false sentence. The notebook says CLIP calls small dogs chihuahua. Only 4 of 300 collie, dalmatian and German shepherd images were. The classes that absorb others are humpback whale (75 wrong, 67 of them blue whales) and buffalo.
- A cache that ignores the prompt. Saved scores are named after the model only, so a changed prompt would silently reuse old scores.

Three things were done right: "+" in class names is replaced by a space, shuffling is off with a shape check so rows line up, and the saved predictions file recomputes to the same 0.921. The QuickGELU choice came from my prompt, not from Claude.

## AI-aided against human-only (RQ1 only)

Both used the same model, prompt and images, so the differences come from the analysis. The runs differ by one image (395 errors against 396), probably from rounding.

| | AI-aided (Claude) | Human-only |
|---|---|---|
| Matrix order | Alphabetical, then clustered after feedback | Official AwA2 order, not reordered |
| Confusion pairs | 20 directed and 20 undirected, one-way cases visible | Top 10 directed |
| Scores | Confidence and rank of the true class | Not used |
| Why errors happen | Group test, 79.7% against 10.1% | One sentence ("related classes"), no test |
| Checks | Row alignment and label checks | Stricter: class order and merges checked |
| Wrong statements | One false sentence, one cache flaw | None found, but numbers typed by hand (92.08%, 396) |
| Interactivity | Explorer page | Static images |

Mine went deeper. The human-only analysis was more careful and had no false claims.

## Lessons

1. Read every explanatory sentence against the table above it. The chihuahua sentence took one groupby to disprove.
2. Put every input, model and prompt, in a cache file name.
3. Hand-made groups are a hypothesis. The result holds without the biggest pair (75.2% against 11.0% expected).
4. A log that records whether the code ran misses wrong explanations. A specific prompt prevents only the errors you already know to check.
