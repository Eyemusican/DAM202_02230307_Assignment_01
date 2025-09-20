

# Training & Evaluating Word Embeddings on Gaming Review Corpus

**Author:** Tenzin Namgay  
**Course:** DAM202 - Sequence Models  
**Date:** September 20, 2025


### Abstract

I investigated how well FastText word embeddings work for analyzing gaming reviews from Steam. I trained the model on over 13,000 Grand Theft Auto V reviews with about 857,000 words total.

The main challenge I faced was handling gaming language - things like slang terms, abbreviations, and weird spellings that gamers use. I tested my model in two ways:
 1. how well it understood word relationships and 
2. how good it was at classifying text.

My results were pretty good. The model I trained scored 0.407 on understanding gaming terms and got 81% accuracy when sorting reviews by positive or negative sentiment. I found that FastText worked well because it can break words into smaller pieces, which helped it handle gaming slang and misspellings.

## 1. Introduction and Domain Motivation

### Problem Statement

I noticed that gaming platforms like Steam have millions of user reviews, but analyzing this text is tricky because gaming language is really different from normal text.

**Gaming reviews have some unique problems** :

- **Gaming Terms** : Words like **"FPS" (first-person shooter)** , **"RPG" (role-playing game)** , **"MMO" (massively multiplayer online)**, and **"DLC" (downloadable content)**.

- **Weird Spellings** : Gamers often misspell words like **"muliplayer" instead of "multiplayer" or "grapics" instead of "graphics"**
- **Short Forms** : Lots of abbreviations like **"coop" for cooperative and "PvP" for player versus player**
- **Different Meanings** : Regular words mean different things in gaming - like "grinding" means doing repetitive tasks to level up
- **Casual Writing**: Reviews have typos, slang, and informal language


### What I Did : 

I trained a FastText model on over 13,000 Grand Theft Auto V reviews to solve the problems I mentioned with gaming language. I tested how well it handles gaming terms, misspellings, and abbreviations compared to regular word embeddings. The model worked well with gaming slang and spelling mistakes, getting 81% accuracy on classifying reviews as positive or negative, which shows it can better understand gaming text than general approaches.

## 2. Data Collection and Preprocessing

### Dataset Description
I got my data from a public GitHub repository that has Steam reviews. I focused on Grand Theft Auto V reviews written in English.

**Dataset Statistics:**
- Total reviews: 13,349
- Total characters: 4,531,495
- Estimated tokens: 857,414
- Unique vocabulary: 21,066
- Average review length: 339 characters

Since this is a medium-sized dataset, FastText was a good choice because it can handle smaller amounts of data well by looking at parts of words instead of just whole words.

### Data Characteristics Analysis

When I analyzed my data, I found several important things:
- **Vocabulary Distribution**: High frequency of gaming-specific terms not found in general corpora
- **Morphological Variation**: Many creative spellings and short forms
- **Review Length Variation**: Some reviews were short, others were long and detailed
- **Sentiment Distribution**: Mixed positive and negative opinions providing balanced sentiment data

### Preprocessing Pipeline
I cleaned the text while keeping important gaming language intact. My goal was to remove messy formatting and noise without losing the gaming-specific terms that make these reviews unique. I kept gaming abbreviations like FPS and RPG, preserved gaming slang, and handled misspellings carefully since they're part of how gamers communicate.

**What I did** : 

- Made text lowercase and removed extra punctuation
- Fixed spacing and removed very short reviews
- Split text into words using NLTK

**What I Kept** : Gaming terms, slang, and abbreviations

**What I Removed** : Extra punctuation, empty reviews, formatting issues


This gave me 12,584 clean reviews ready for training my FastText model.

## 3. Model Choices and Justification

### Model Selection Rationale

I chose FastText for my gaming review analysis because it fits my data and domain needs perfectly. With around 857,000 tokens, my dataset is medium-sized, and FastText works really well with this amount of data because it can learn from word parts, not just whole words. This is crucial for gaming text where players use lots of creative spellings, abbreviations, and new terms that might not appear in my training data. FastText can still understand these unknown words by breaking them into smaller character pieces, which is exactly what I need for gaming language.

Why FastText Works for Gaming: 
- Handles new gaming terms by using character pieces
- Understands spelling variations like "muliplayer" vs "multiplayer"
- Works well with abbreviations like FPS, RPG, MMO

### Architecture Configuration

**Selected Parameters:**

- **Vector Size: 200 dimensions**  : Good balance between capturing meaning and not being too slow to compute

- **Window Size: 5 tokens** : Looks at nearby words for context without getting confused by far-away words

- **Minimum Count: 5 occurrences**
- **Architecture: Skip-gram (sg=1)** for better performance on specialized vocabulary
- **Epochs: 20** to learn patterns without overfitting
- **Learning Rate: 0.025 → 0.001** (with decay)
- **Negative Sampling: 5 samples**
- **Subsampling: 1e-4** threshold 
- **Character N-grams: 3-6** characters to capture gaming abbreviation


### Reproducibility Measures

To ensure reproducible results:
- Fixed random seed (42) across all experiments
- Complete hyperparameter documentation
- Version-controlled preprocessing pipeline
- Detailed logging of training progress and convergence metrics

## 4. Evaluation Methodology

### Intrinsic Evaluation

**Word Similarity Task**
I tested how well my model understands relationships between gaming words by creating pairs of related terms and measuring how similar the model thinks they are.

**Methodology:**
- Created 16 gaming-specific word pairs representing core domain concepts
- Calculated cosine similarity between embedding vectors
- Calculated the average score across all pairs

**Example Word Pairs:**
- (graphics, visuals): Visual quality terminology
- (gameplay, mechanics): Core gaming system concepts
- (multiplayer, online): Connectivity terminology
- (fps, framerate): Performance metrics



### Extrinsic Evaluation

**Document Classification Task**
I tested how well my gaming embeddings work for a real task - classifying reviews as positive or negative.

**Task Design:**
- Used my FastText embeddings to represent entire reviews
- Combined all word vectors in each review by averaging them
- Used Random Forest classifier to predict sentiment
- Split data into 80% training and 20% testing

**Labeling Strategy:**
- Positive indicators: 'good', 'great', 'amazing', 'excellent', 'love', 'recommend'
- Negative indicators: 'bad', 'terrible', 'awful', 'hate', 'worst', 'boring'
- Counted positive vs negative words to assign labels

**Experimental Setup:**
- Document vectors: 200-dimensional averaged embeddings
- Train/test split: 80/20 ratio
- Cross-validation: 5-fold for robust evaluation
- Evaluation metrics: Accuracy 

This test shows whether my gaming-specific embeddings actually help with real gaming text analysis tasks.

## 5. Results

### Model Training Outcomes

The FastText model completed training successfully with the following characteristics:

**Final Model Statistics:**
- Vocabulary size: 6,065 unique terms
- Vector dimensions: 200
- Character n-gram range: 3-6
- Total training time: 120.39 seconds
- Convergence: Achieved stable loss after 15 epochs

###  Intrinsic Evaluation Results

**Word Similarity Performance**

| Term Pair | Similarity Score |
|-----------|------------------|
| graphics - visuals | 0.559 |
| gameplay - mechanics | 0.370 |
| multiplayer - online | 0.520 |
| story - narrative | 0.376 |
| fps - framerate | 0.498 |
| optimization  performance | 0.417 |
| bug  glitch | 0.449 |

**Average Gaming Similarity Score: 0.407**

This score indicates good performance for domain-specific terminology, with the model successfully capturing semantic relationships between gaming concepts. Higher scores for visual terms (graphics/visuals) and technical terms (fps/framerate) demonstrate effective learning of domain vocabulary.

**Most Similar Terms Analysis**

The model grouped related words together correctly:
- **gameplay** → replay(0.65), roleplay(0.60), conflict(0.57)
- **graphics** → graphic(0.85), grapics(0.79), graphix(0.79)
- **story** → storyline(0.71), storylines(0.70), storymode(0.68)
- **multiplayer** → mutiplayer(0.84), muliplayer(0.81), mulitplayer(0.78)

This shows FastText successfully handles the weird spellings and variations that gamers use, which was exactly what I needed for gaming text analysis.


### Extrinsic Evaluation Results

**Document Classification Performance**

**Sentiment Classification Results:**
- **Accuracy**: 81.0%
- **Test samples**: 200 documents
- **Feature dimensionality**: 200-dimensional document vectors

**Performance Analysis:**
The 81% accuracy demonstrates that the FastText embeddings successfully captured semantic information relevant for sentiment analysis. The document vectors, created by averaging word embeddings, provided effective features for the downstream classification task.

**Document Vector Quality**

- Successfully generated 1,000 document vectors
- Each review became a 200-dimensional vector
- These vectors can be used for different gaming tasks:
  - Sentiment analysis
  - Rating review quality
  - Gaming genre classification
  - Content recommendation systems

## 6 Visualization Analysis

**Correlation Heatmap**
The heatmap showed strong relationships between related gaming terms, with clear clustering of:
- Technical terms (fps, lag, optimization)
- Content terms (story, gameplay, graphics)
- Social terms (multiplayer, coop, competitive)

**Performance Charts** : Training charts showed the model learned steadily over 20 rounds without memorizing the data. The learning process stabilized after round 15, which means the training duration was optimal.

**t-SNE Visualization** : 
The t-SNE plot showed that similar gaming words end up close together in the vector space. Related terms formed clear groups, proving the model learned meaningful patterns in gaming language.

## 7. Model Evaluation & Error Analysis

### What Worked Well

**Handling Spelling Variations**:
FastText worked great with gaming spelling mistakes. The model learned that "multiplayer" and "muliplayer" mean the same thing.

**Learning Gaming Words**:
The model captured gaming vocabulary well, correctly grouping technical terms, game content words, and social gaming terms together.

**OOV handling:**
FastText could understand new gaming terms it hadn't seen before by breaking them into smaller pieces.

### Limitations and Challenges

**Not Enough Data**:
The dataset was medium-sized (857K words) which limited how well the model learned complex relationships. More data would help.

**Word Meanings**:
Some gaming words have multiple meanings (like "action" can mean game type or player move). The model sometimes gets confused.



## 8. Conclusion and Future Work

### Summary of Findings

This study showed that FastText works well for analyzing gaming reviews. Key results include:

- Gaming Language Success : FastText captured gaming terms and their relationships with a 0.407 similarity score for gaming word pairs.
- Spelling Variation Handling: The character-based approach handled gaming misspellings and creative expressions effectively.
- Real Task Performance: Document embeddings achieved 81% accuracy on sentiment classification, proving useful for actual gaming text analysis.
- Reusable Method: The training pipeline can be used by others for gaming

Limitations

- Dataset was medium-sized which limited learning complex relationships
- Only tested on one game (GTA V) which may not work for all games
- Used simple positive/negative word counting instead of human labels

### Future Work

Future work could test this method on different games to see if it works beyond just Grand Theft Auto V reviews. Comparing FastText with other methods like Word2Vec would show which works best for gaming text. Using real human labels instead of automatic labeling would make the results more reliable.

This research could help game developers understand player feedback better, help gaming websites recommend games more accurately, and let developers track what players think about their games in real-time.

## References

1. Steam Reviews Dataset. GitHub Repository: https://github.com/mulhod/steam_reviews/tree/master/data

2. https://github.com/win7guru/steam-dataset-2024

3. https://www.kaggle.com/datasets/luthfim/steam-reviews-dataset

4. Practicals done till now 
---


**Data Access:** The original Steam reviews dataset is publicly available under open source license.