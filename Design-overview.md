![Design overview](https://cloud.githubusercontent.com/assets/7093365/13958294/d53b72fa-f04f-11e5-94ab-91a9c96c9c34.png)

---
#### Order of execution (not order of implementation)
**Bold** item is mandatory.

1. **Download issues and comments**
1. **Convert JSON to Java Objects**
1. **Tokenization**
1. Spell correction
1. Parse comments
1. Stop list
  2. Common English words
  2. General for Git/GitHub
  2. Issue template
  2. Issue template/time dependent
1. Synonyms
1. Stemming
1. **Analysis**
1. Save in graph data structure