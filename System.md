# Word order 
Similarly to the set-up of slimstampen, we let the system decide which words to show and how based on rate of forgetting. What we changed is that we have different thresholds for when it shows the context, which context it shows, and when it shows just the word. 

The **alpha** parameter signifies the learning rate. It starts at **0.3**. When the learner responds incorrectly and/or relatively slowly, the system learns that the word is more difficult for them. Thus, the paramter value increase. The value decreases as the learner gets better. Below the value of **0.29**, the learner is presented with a word instead of a sentence. That is because we assume that the sentence is longer helpful for them, and they are ready for the next stage: the difficult word-only condition. 

If the value increases again, the learner will be presented with the first sentence again. The idea is to remind them of the context cues, to make retrieval easier. If the value of alpha crosses the **0.35** threshold, the learner will be shown a new sentence- the second context. Once it enters the second context, it will not go back to the first. This is based on the assumption that the first context did not help the learner figure out the meaning of the word. However, when the learner improves and crosses the **0.29** threshold, they will be shown the single word and be tested on the more difficult condition again. 

Thresholds were decided through trial-and-error, based on what felt like a natural progression of conditions. 

In the original system, the same word (and in this case also context) was shown thrice without changing at all based on input. We changed that to twice in our system. 