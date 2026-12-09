# Phase I 
Favour Dilichukwu Ozioma - RQ1

Zolboo Chimedregzen K12349108 - RQ2

## Human-only vs. GenAI-assisted Comparison - updated reflection

**Were there insights found by the human-only pair that the AI-aided pair overlooked, or vice versa?**

Both pairs found that animals sharing more attributes tend to be confused more often by CLIP, but the relationship is weak. The GenAI pair also found that some visually distinct animals had very high attribute similarity scores. Scores did no always match how similar animals look in real life.

**How did their visualization choices differ?**

The AI-aided pair used a clustered Jaccard similarity heatmap to group animals with similar attributes and focused on misclassification. The human pair used a regular heatmap and showed a wider range of misclassified images.

**Did AI assistance change the breadth or depth of the investigation?**

GenAI helped us explore different ways to compare animal attributes and classification errors. It also suggested additional analysis and helped to develop the visualizations.

**Did it help the AI-aided pair move more quickly, or did verifying and correcting AI suggestions introduce additional work?**

GenAI helped with planning and code implementing. However, some suggestions produced unexpected results or coding errors, so we spent additional time checking and correcting them. We cannot say exactly how much time it saved.

**How did the two pairs differ in their confidence in their conclusions, and what evidence justified that confidence?**

Although the GenAI-aided pair used only 33 appearance-related attributes, while the human-only pair used all 85 attributes, both reached a similar conclusion that attribute similarity has a weak positive relationship with classification errors.

# Old reflection
**RQ2:** Are animals with more shared visual attributes more likely to be misclassified as each other? Zolboo Chimedregzen

**GenAI:** ChatGPT (OpenAI)

As for RQ2, I used ChatGPT to help me with analythic methods and visualizations to solve the RQ. It was very useful for developing and planning the analysis step by step when I wanted to dig deeper in a result or compare different approaches. Unfortunately, not every suggestion was suitable, so I still had to evaluate them and make final decisions which made the most sense for the task.

####  Failure patterns
The standard Spearman test gave a very small p-value (4.7119e-21). I questioned if the significance test was appropriate to use since the same animal classes appeared in multiple pairs, hence the observations are not independent. So I decided to use a class-label permutation test with 5,000 permutations as a balance between accuracy and computation time.

Some suggestions were also more complicated than necessary. ChatGPT proposed an interactive visualization for misclassified images, but I decided that a static gallery was sufficient for the analysis and easier to present in 5 min presentation. 

#### Best practices
Compare different methods before landing on one - I compared suggested regular and clustered heatmap and kept the clustered because it made the similarity patterns easier to identify.

Question the suggested statistical methods -  standard Spearman significance test did not take into consideration the dependence between animal pairs. Checking this helped me choose a more appropriate test (class label permutance) and avoid reaching misleading conclusions.

**RQ1:** which animal classes get confused? Favour Dilichukwu

## 2. Method

I ran OpenAI's CLIP ViT-B/16 zero-shot through `open_clip` (config ViT-B-16-quickgelu, weights "openai"), with no fine-tuning. The data is a fixed 5,000-image subset of Animals with Attributes 2: 50 classes, 100 images each. Each class name goes into one template, "a photo of a {}.", and gets encoded and normalized. For every image, CLIP compares it with all 50 text embeddings, scales the scores by its learned temperature and runs a softmax. The label set is closed, so CLIP has to pick one of the 50 classes even when none fits well. I used seed 42, batch size 128 and a Colab T4.

For each image I kept the prediction, the confidence and where the true class ranked among the 50 scores. From that I made per-class accuracy, a 50 x 50 confusion matrix, confusion tables for both directions and for unordered pairs, and a count of errors by animal group. Claude chose the groups (cetaceans, felids, canids, bears, hoofed animals, small rodent-like animals, primates, pinnipeds and otter, small carnivores, megafauna, other) instead of using a taxonomy file.

## 3. Results

### 3.1 Overall accuracy

Top-1 accuracy is 0.921 (95% bootstrap CI 0.913 to 0.929, resampling images) and top-5 is 0.998. That leaves 395 wrong images out of 5,000.

Nine classes are perfect: lion, giant panda, elephant, buffalo, giraffe, tiger, rabbit, squirrel and zebra. At the other end sit blue whale (0.28), ox (0.50), rat (0.73), weasel (0.76), mouse (0.83), otter (0.84), walrus (0.85), cow (0.87), beaver (0.87) and hamster (0.89).

Two classes cause a big chunk of the trouble. Blue whale and ox alone account for 122 of the 395 errors. Take them out and the other 48 classes score 0.943.

### 3.2 Most frequent confusions

Directed confusions (true class predicted as another class), top ten:

| True class | Predicted as | Images | Share of true class |
|---|---|---|---|
| blue whale | humpback whale | 67 | 67% |
| ox | buffalo | 26 | 26% |
| ox | cow | 24 | 24% |
| rat | mouse | 15 | 15% |
| otter | beaver | 10 | 10% |
| cow | ox | 9 | 9% |
| chimpanzee | spider monkey | 8 | 8% |
| beaver | otter | 8 | 8% |
| hamster | mouse | 8 | 8% |
| spider monkey | chimpanzee | 8 | 8% |

Undirected confusions (A as B plus B as A), top ten:

| Pair | A as B | B as A | Total |
|---|---|---|---|
| blue whale / humpback whale | 67 | 5 | 72 |
| cow / ox | 9 | 24 | 33 |
| buffalo / ox | 0 | 26 | 26 |
| mouse / rat | 5 | 15 | 20 |
| beaver / otter | 8 | 10 | 18 |
| chimpanzee / spider monkey | 8 | 8 | 16 |
| hamster / mouse | 8 | 5 | 13 |
| seal / walrus | 6 | 5 | 11 |
| chimpanzee / gorilla | 3 | 7 | 10 |
| humpback whale / killer whale | 3 | 5 | 8 |

Most of these confusions run in one direction. Blue whale becomes humpback whale 67 times, while humpback whale becomes blue whale only 5 times. Ox images get called buffalo 26 times, but no buffalo image is ever called ox. Persian cat turns into siamese cat 6 times and the reverse never happens. Chimpanzee and spider monkey are the odd pair out, with 8 mistakes each way. I suspect one class's text embedding acts as a default for its neighbor, but I didn't test that.

### 3.3 Errors within groups

Of the 395 errors, 315 (79.7%) stay inside the true class's own group. If CLIP spread its errors evenly over the 49 wrong classes, only 10.1% would, so the observed share is 7.9 times higher. Every one of the 90 cetacean errors stays among cetaceans, every one of the 27 primate errors stays among primates, and 77 of the 83 hoofed-animal errors stay among hoofed animals. The small groups leak the most: pinnipeds and otter send 11 of their 39 errors into the small rodent-like group, and small carnivores send 14 of their 31 there.

A few big cases push that share up. Blue whale to humpback whale alone is 67 of the 395 errors.

### 3.4 Confidence and rank of the true class

Correct predictions average 0.92 confidence (median 0.98), and wrong ones average 0.64 (median 0.62). So confidence tells right from wrong on average, but it won't catch everything. The most confident mistakes are two gorilla images (one called chimpanzee, one spider monkey, both at 0.98), a polar bear called grizzly bear (0.98) and an ox called buffalo (0.97).

When CLIP is wrong, the true class is usually right behind. It ranks second in 78% of errors and in the top three in 91%. A confident miss can still bury it: one Persian cat called bobcat has the true class sixth, and the farthest miss in the whole set has it 23rd.

### 3.5 Limits of these results

This is one prompt template, one model and 100 images per class. The confidence interval resamples images only, so it says nothing about the choice of subset or template, and zero-shot accuracy can shift with the template. A different one could reorder the pairs. Claude picked the groups, and I haven't checked them against an outside taxonomy.

### RQ1: classification and confusion analysis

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


