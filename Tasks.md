## Add your solutions to the tasks, screenshots and observations in this file.

## Question 1 & 2
Try conversations where bot says 'Hey! How are you?' and the user (you) responds by saying: "I am great", "I am sad", "I am not sure", etc.
Note down the confidence score for each of the utterances from the output on the Terminal. Did the chatbot response match the sentiment detected in the utterance(s)? 
I am great = pos (0.804)
I am sad = neg (0.756)
I am frustrated = neg (0.773
I am not delighted = neg (0.575)
I feel like under the weather = neu (mood was correct detected)

If not, what will you update in the implementation?
-  would update the training data for the cases that were wrong or unsure. Add examples like "I feel under the weather" to the sentiment examples in data/nlu.yml.
-  Then train the model again.

## Question 3
Explain your understanding of how the sentiment entity is being used to enhance the bot's responses.

1. The user writes a message, and the NLU model finds the sentiment entity (pos or neg).
2. The entity is saved in a slot, such as sentiment, so the bot remembers the mood.
3. A rule or story reads the slot and picks a reply. For example, positive leads to "That's great to hear!" and negative leads to "I'm sorry to hear that. How can I help?"

So the entity lets the bot change its answer based on how the user feels, instead of giving the same reply every time.
