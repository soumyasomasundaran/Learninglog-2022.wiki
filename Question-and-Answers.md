## **Questions:**

**What is  TF/ IDF and why is it needed** 

Term Frequency (TF): is how many times a term (t) appears in document(D). So it gives a measure of important words in a single document.

Document Frequency (DF) : gives how many documents in a set of documents contain a particular term. This will decide the informativeness of a word. If it is present in all documents chances are less that the word is informative.

 Inverse Document Frequency(IDF): As mentioned above Informativeness will be inversely proportional to Document Frequency. Eg: If I have 1000 documents and a word appears in all 1000 log(1000/1000) will be 0(I take base 10 to make it simple). This means it is not an important word (can be a stopword). But if only 10 documents have this word, log(1000/10) = 2 . the word can be an important word and that document can be relevant.(in case of ranking /information retrieval)

TF * IDF is Term frequencies weighted by the Term uniqueness/importance. This product will be high if both TF and IDF  are high. So a term that repeats many times in a document (D1) and it occurs only in a few documents in the corpus will have a high TF/IDF value for D1. So if this is a Google search D1 will appear first. 

So  TF/IDF is not useful in classification(sentiment analysis) but mostly in Ranking/ information retrieval types of problems

**What is vectorization and why do we need it?**

The process of converting text data into numerical data is called Vectorization. Why should we convert text data to numerical data? Computer understands only numerical attributes.