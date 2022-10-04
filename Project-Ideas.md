# Main Idea

The main idea we have for this project is to improve the SlimStampen system by presenting vocabulary in context.
The way we would like to do this, is by presenting users with the word they need to learn in a sentence. As the learner gets better, the system will increase the difficulty by presenting words without context. If the words are presented out of context and the user makes a mistake, the correct answer will also be shown without context. 

An example of this would be as follows: 

_Prompt:_ Wij **kopen** een huis \
_Correct answer:_ to buy OR buy OR buying

This idea is based on research by van den Broek et al. (2018), which showed that presenting novel words in context during the initial learning phase, and then reducing context later on improves long-term word retention. Next to that, Li (1988) found that learning words in context improves understanding of the word. 

## Possible extension
A possible extension to our idea is to switch between multiple contexts. This is something we will not implement immediately, since we want the basic system to work first. If we do have time to extend our system, we want to implement it as follows: 
Once a user gets a word correct consistently, out of context, the system will attempt to "trick" the user by presenting the word in a new context. The goal of this would be to check whether a user knows the word well enough to also recognize it in a different context than the one it was initially presented in. 

If we end up adding this extension, it will be tested in a separate condition. This is part of the reason why we will not add this extension unless we are absolutely sure we can make and test our original idea. 

# Additional improvements

On top of our main idea, of which we also want to test the effects on learning, we also came up with additional improvements. We will not test the effects of these improvements on learning, but we do want to implement them to improve the user experience. 

## 1 Presentation order
We want to personalize the word order based on mistakes that are often made by the user.

If a user makes a mistake, we want the next words shown to the user to be semantically similar to the word for which the user made a mistake. 

## 2 Gamification 
To create a more motivating learning environment, we want to add some small gamification elements, such as badges and points. 

## 3 UI Improvements
We also want to make some general UI improvements that have been shown to improve learning, such as using a dyslexia friendly font and a sufficiently large font size. 

# References 
van den Broek, G. S., Takashima, A., Segers, E., & Verhoeven, L. (2018). Contextual richness and word learning: Context enhances comprehension but retrieval enhances retention. Language learning, 68(2), 546-585.

Li, X. (1988). Effects of contextual cues on inferring and remembering meanings of new words. Applied linguistics, 9(4), 402-413.
