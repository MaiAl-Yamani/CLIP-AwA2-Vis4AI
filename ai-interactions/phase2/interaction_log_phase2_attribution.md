# AI use log · Phase II attribution (GenAI-assisted pair)

Author: Md Hassin Rahman Anoy
Tool: Claude (Anthropic), chat interface
Period: 1 to 8 December 2026
Scope: notebook `04_phase2_attribution.ipynb`


## 1. Important prompts

| # | What I asked (paraphrased) | What the AI did | What happened next |
|---|---|---|---|
| 1 | What should we do in Phase II, and start implementing for our pair | Proposed four methods (probabilities and soft confusion, text embeddings of the class names, attribute probing, occlusion maps) and an interactive confusion explorer, as one notebook for four class pairs | The group later agreed on three pairs and a split by technique, so I only kept the occlusion part as a starting point |
| 2 | My partner proposes she does representations and I do attribution, on the three agreed pairs and 600 images | Built `04_phase2_attribution.ipynb`: pair margin as target, occlusion and gradient × input, metrics for all 600 photos, deletion test, mean maps, example figures | Accepted as the base of my part |
| 3 | Why is this taking so long (occlusion, then gradients) | Explained the cost, suggested batching the 8 SmoothGrad copies into one forward and backward pass | I stopped the run and applied the batched version |
| 4 | Here is the completed run, what does it show | Interpreted the figures and numbers, flagged two problems (see section 3) | I changed what I report |
| 5 | The Phase II brief says the AI-aided pair needs more (interaction, AI record) | Built an interactive explorer (now section 10 of notebook 04) and a first draft of this log | Explorer accepted, log edited by me |
| 6 | My partner's representation CSV and notebook: combine our two techniques | Added section 9: joins her per-image statistics with my maps, compares image vote vs text vote, shows her example photos with my maps, links her UMAP into the explorer | Accepted. The cross-check showed both pipelines give the same pair margin (correlation 1.0) |

## 2. Suggestions accepted, modified or rejected

| Suggestion | Decision | Why |
|---|---|---|
| Use the pair margin sim(true) − sim(partner) as the target for all maps | Accepted | Keeps the question about the pair. Without it the maps explain the competition with all 50 classes |
| Two attribution techniques, occlusion and gradient × input (SmoothGrad) | Accepted | The brief asks for at least two techniques, and a second method can catch quirks of the first |
| "Where both techniques agree, trust the map more" | Modified | In our data they barely agree (median Spearman about 0.0 to 0.05), so I rely on occlusion and report the disagreement |
| Occlusion with 32 px squares, stride 16 | Accepted | 13 × 13 positions is fine enough to see body parts |
| Estimated run time 10 to 20 min for occlusion | Rejected as an estimate | The real run took about 53 min on my M3 (5.3 s per photo) |
| Gradient loop over 8 noisy copies one by one | Modified | It was correct but slow (about 10 s per photo, about 1.5 h total). Batching the copies gave [ ] s per photo |
| Centre share as a proxy for "on the animal" | Accepted with a limitation | No object masks are available, so it is only a rough proxy |
| Partner share as a metric for wrong vs correct | Kept in the table, not reported as a finding | Wrong predictions mean the partner won, so the difference (0.73 vs 0.28, p = 7e-14) follows almost directly from the outcome |
| Deletion test: top 10 % cells vs 10 % random cells | Accepted | Checks that the occlusion map matters to the model. It passed in 83.7 % of photos |
| Interactive explorer with filters, mean map of selection vs rest, link to the representation map | Accepted | The brief expects richer interaction from the AI-aided pair, and the mean map comparison is the direct check of our background hypothesis |

## 3. Failure patterns I observed

1. Run time estimates were too optimistic. The AI said 10 to 20 min for occlusion and the real run took about 53 min. It had only tested on tiny fake images on a CPU.
2. Code that is correct but inefficient. The first SmoothGrad version ran the model 8 times per photo in a loop. Nothing was wrong with the result, only the speed, so this kind of problem only shows up when running on the real data.
3. A metric that looks like a strong result but is close to circular. Partner share gave p = 7e-14 between correct and wrong photos. The AI flagged this itself when interpreting, but only after it had proposed the metric.
4. A plan that assumes the methods agree. The notebook was written as if occlusion and gradients would confirm each other. They mostly did not, and the AI could not know that before the real run.
5. Scope drift. The first AI plan used four pairs (including ox–buffalo) and four methods. The group had agreed on something smaller, so I had to bring it back to the shared setup.
6. Testing only on fake data. Every notebook was tested by the AI on random noise images and a randomly initialised model. That catches crashes but says nothing about real results or real speed.
7. A wrong count in a quick summary. When the AI first read my partner's CSV it reported 43 whale photos where image neighbours favour the partner but the text favours the true class. The real number is 20, because tied neighbour votes were counted on one side. It only noticed this when comparing with my partner's own notebook (70 disagreements). The code in the notebook handled ties correctly, only the chat summary was wrong.

## 4. What the AI was good at

1. Turning the group's idea into a full pipeline quickly, including a sanity check (margin vs Phase I predictions: 89 vs 83) and the deletion test.
2. Pointing out weak spots in its own output when asked to interpret: the circular metric, the low agreement between techniques, and the post hoc metric choice.
3. Building the interactive page, which I would not have had time to write myself.
4. Reading the example figures. It noticed that the "blue whale" photos called humpback mostly show tails and flippers, and that some "german shepherd" errors are other dog breeds. I checked these by looking at the photos myself.

## 5. Best practices for next time

1. Ask the AI to say exactly what it tested and what it did not. "Runs on fake data" is not the same as "works".
2. Check the speed after the first few items of every long loop, before waiting an hour.
3. Before reporting a p-value, ask whether the metric could follow from how the groups are defined.
4. Keep the shared setup (pairs, thresholds, images) fixed and do not let AI suggestions change it on the way.
5. Look at the actual images. The label noise was only visible by eye.
6. Write the decision and the reason down right away, because later it is hard to remember which idea came from the AI.

## 6. Time

Building and running took about 7,5 hours, including about 53 min for occlusion and 89 min for gradients. Checking and correcting AI output took about 2 hours.
