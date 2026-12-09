# AI Reflection

## 1. Did the two pairs formulate different questions or pursue different investigative directions?

**a. Did AI suggest questions or directions that the human-only pair did not consider?**

Yes. In Phase I, the AI-assisted pair investigated whether animals with more shared visual attributes were more likely to be confused. We used jaccard similarity and statistical tests, while the human-only pair 

In Phase II, 

**b. Did the human-only pair pursue interesting directions that the AI pair overlooked?**

In Phase I, 

Yes, in Phase II, the human-only pair focused on how similarity between animal classes changed across CLIP's transformer layers.

## 2. How did the visualization designs developed by the two pairs differ?

**a. Did AI facilitate the exploration of design alternatives, implementation, or refinement?**

Yes. In Phase I, ChatGPT helped us with different visualizations. For example, we compared regular and clustered heatmaps and kept the clustered version because it made the patterns easier to see.

**b. Were there inappropriate visualization suggestions or implementation issues introduced by AI?**

Some AI suggestions were more complicated than necessary. For example, ChatGPT suggested an interactive gallery of misclassified images, but we decided that a static gallery was sufficient and easier to present.

## 3. Did both pairs reach similar findings?

**a. Did either pair discover findings that the other pair overlooked?**

Both pairs found that CLIP made more mistakes for certain animal classes than others. For example, CLIP often classified blue whales as humpback whales, but rarely made the opposite mistake.

In Phase I the human-only pair ...., while the AI-assisted pair investigated whether shared attributes were related to confusion.

In Phase II, both representation showed similar patterns of class separation. 

**b. Did AI contribute to any misinterpretations?**

One possible issue was the statistical interpretation in Phase I. ChatGPT initially suggested a standard Spearman significance test, but we noticed that the animal pairs were not independent. We then used a class-label permutation test instead.

## 4. How did you collaborate with the AI?

**a. At which stages was AI most helpful or least helpful, and why?**

AI was most helpful when planning the methods. It was useful when we wanted to investigate a result further or compare different approaches.

**b. Where was human intervention particularly important, and why?**

Human judgment was important when evaluating AI suggestions and deciding which methods to keep. For example again, we questioned the Spearman significance test, chose a class-label permutation test or rejected the interactive gallery.

**c. How did your way of working with AI evolve throughout the process, and what are the best practices you discovered?**

At first, we used AI to explore different possibilities. As the project progressed, we became more selective about its suggestions.

We learned to compare alternative methods, check assumptions...

Switching roles between the two phases also gave us a chance to compare working with and without AI.

## 5. When relevant, support your reflection with examples.
