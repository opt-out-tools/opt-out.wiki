Mathematical models don't like words, so we need to change words into vectors in order for a ML algorithm (in this case a neural net) to process them. 
First we must tokenize the corpus, to a character level, word level or using n-grams or bag of words.
I have chosen word
There are two ways to then turn these tokens into vectors, one-hot encoding and word embedding. One-hot encoding is where each word is turned into a vector the size of the vocabularly that is filled with entirely 0s except for a 1 where the word is. Pretty sparse no?

Word embedding is where the word vector space is created by the statistical relationship between the words within the corpus. Words are said to be embedded in this space.