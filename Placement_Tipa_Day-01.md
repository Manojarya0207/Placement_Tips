**DAIML Placement Interview Cheat Sheet**

---

### Section 1: Technical (Python + AI/ML + NLP)

#### Python Basics & Coding
1. **Data types:** int, float, str, bool, list, tuple, set, dict
2. **Loops & Conditionals:** for, while, if-elif-else
3. **Functions:** def, return, *args, **kwargs
4. **OOP Concepts:** class, object, inheritance, polymorphism, encapsulation
5. **Exception Handling:** try, except, finally, raise
6. **Python Libraries:** numpy, pandas, matplotlib, scikit-learn

#### Common Python Coding Questions (With Solutions)

1️⃣ **Reverse a String**
```python
def reverse_string(s):
    return s[::-1]

print(reverse_string("manoj"))  # Output: 'jonam'
```

2️⃣ **Check Palindrome**
```python
def is_palindrome(s):
    return s == s[::-1]

print(is_palindrome("madam"))  # Output: True
```

3️⃣ **Find Second Largest Number in a List**
```python
def second_largest(nums):
    unique_nums = list(set(nums))
    unique_nums.sort()
    return unique_nums[-2]

print(second_largest([4, 1, 7, 7, 3]))  # Output: 4
```

4️⃣ **Count Frequency of Elements in a List / Dict**
```python
from collections import Counter

nums = [1, 2, 2, 3, 3, 3]
freq = Counter(nums)
print(freq)  # Output: Counter({3: 3, 2: 2, 1: 1})

words = ['apple', 'banana', 'apple']
freq_dict = {}
for w in words:
    freq_dict[w] = freq_dict.get(w, 0) + 1
print(freq_dict)  # Output: {'apple': 2, 'banana': 1}
```

5️⃣ **Sort a List of Tuples by Second Element**
```python
tuples = [(1, 3), (4, 1), (2, 2)]
sorted_tuples = sorted(tuples, key=lambda x: x[1])
print(sorted_tuples)  # Output: [(4, 1), (2, 2), (1, 3)]
```

#### AI/ML & NLP Concepts
1. **Supervised vs Unsupervised Learning**
2. **Regression vs Classification**
3. **Common Algorithms:** Linear Regression, Logistic Regression, Decision Trees, Random Forest, K-Means
4. **NLP Basics:** Tokenization, Lemmatization, Stemming, Bag-of-Words, TF-IDF
5. **Evaluation Metrics:** Accuracy, Precision, Recall, F1-Score

#### Mini Coding Challenges
- Fibonacci series
- Count vowels in a string
- Simple linear regression in Python
- Text preprocessing pipeline (lowercase, remove punctuation, tokenize)
- Cosine similarity between two text vectors

---

### Section 2: HR / Soft Skills

**Sample Answers:**

1. **Tell me about yourself:**
"I am Manoj, currently in the 5th semester of DAIML. I am passionate about Python, AI/ML, and NLP. I have worked on projects such as [Project Name] and [Project Name]. I am looking to contribute to product-based companies and startups where I can apply my technical skills and learn further."

2. **Why should we hire you?**
"I bring a strong foundation in Python and AI/ML with hands-on experience in projects. I am quick to learn, adaptable, and eager to contribute meaningfully to your team."

3. **Strengths:** Analytical thinking, problem-solving, dedication
4. **Weaknesses:** Perfectionism (turn into a positive by explaining you manage it)
5. **Where do you see yourself in 5 years?**
"I aim to be a proficient AI/ML engineer contributing to impactful projects and continuously learning advanced technologies."

**Behavioral Questions:**
- Describe a challenging project and how you handled it
- How do you handle failure?
- Teamwork experience
- Conflict resolution in a team
- Managing tight deadlines

---

### Section 3: Placement Strategy

- **Resume Tips:** Keep it concise, highlight Python/AI/ML skills and projects
- **Project Explanation:** Focus on problem, approach, technologies used, and result
- **Interview Day Checklist:** Resume, notebook, pen, confident dress, positive mindset
- **Quick Tips:** Speak clearly, think aloud in coding rounds, ask clarifying questions if needed

---

**End of Cheat Sheet**