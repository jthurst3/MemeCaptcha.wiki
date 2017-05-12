## Collecting Data
- used scrapy (I think) to scrape memes and captions from memegenerator
- managed to scrape 16409155 memes (I counted this from the .tsv files)
- uses 22349 images
- split data into 2/3 training and 1/3 validation (so that the images are disjoint between the sets)
- restrict each image to have at most 5 meme captions. By default, take the 5 ones with the most upvotes, breaking ties arbitrarily.
## visual feature extraction
- used img2txt to extract regular captions to describe memes 
## text feature extraction
- use nltk to extract unigrams, bigrams, trigrams (all sorted by frequency), and part-of-speech tags (POS tags)
- originally was going to extract typed dependency triples (use MaltParser), and name entity tagger, but they took too long to extract the features. So, I decided to drop these two features. 
- the features extracted are in `/public/tkhunkhe/MemeCaptcha/text-features-extracted/`
- The top text and bottom text are separated, I haven't yet combined the image url in to each file, but the image url is basically in the first column of the corresponding file `???????????_top_features_reduced.tsv`.
## Constructing Models
### List of Models
- modified img2txt to work with memes and output meme captions
    - 5min video abuot inception model: <https://www.youtube.com/watch?v=QfNvhPx5Px8>
- memes -> CNN -> LSTM -> meme captions
    - modify the inception v3 model of im2txt
- image captions (+text features)  -> LSTM -> meme captions
    - for LSTM -> meme captions, use seq2seq model from tensorflow
    - <https://github.com/tensorflow/models/tree/master/tutorials/rnn/translate>
### Data Preprocesssing
- generate word_counts.txt file and TFRecords
    - open `im2txt/im2txt/data_scripts/process_meme_json.sh`
    - set MIN_WORD_COUNT
        - ex: MIN_WORD_COUNT=4
    - `cd im2txt/im2txt/data_scripts/`
    - run `./process_meme_json.sh <path_to_outputfolder>`
        - ex:`./process_meme_json.sh public/jthurst3/MemeCaptcha/tensorflow_input_data_min_wc_4`
### Modeling (tensorflow)
- the input data is in `/public/jthurst3/MemeCaptcha/tensorflow_input_data/`
-- `train.json` and `val.json` (validation)
- ignore `train-?????-of-00256`, the ????? represents the filesize. This is for tracking the file size. 