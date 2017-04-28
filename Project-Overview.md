## Collecting Data
- used scrapy (I think) to scrape memes and captions from memegenerator
- managed to scrape 16409155 memes (I counted this from the .tsv files)
## visual feature extraction
- used img2txt to extract regular captions to describe memes 
## text feature extraction
- use nltk to extract unigrams, bigrams, trigrams (all sorted by frequency), and part-of-speech tags (POS tags)
- originally was going to extract typed dependency triples (use MaltParser), and name entity tagger, but they took too long to extract the features. So, I decided to drop these two features. 
## Constructing Models
### List of Models
- modified img2txt to work with memes and output meme captions
- memes -> CNN -> LSTM -> meme captions
- image captions (+text features)  -> LSTM -> meme captions