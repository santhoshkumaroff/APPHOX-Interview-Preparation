# 04 Written Test

> **The first technical barrier. Most candidates are filtered here. Don't be one of them.**

---

## Table of Contents

- [Test Structure](#test-structure)
- [Section 1: Aptitude](#section-1-aptitude)
- [Section 2: Technical MCQs](#section-2-technical-mcqs)
- [Section 3: Coding](#section-3-coding)
- [Section 4: SQL](#section-4-sql)
- [Practice Questions: Aptitude](#practice-questions-aptitude)
- [Practice Questions: Technical MCQs](#practice-questions-technical-mcqs)
- [Practice Questions: Coding](#practice-questions-coding)
- [Practice Questions: SQL](#practice-questions-sql)
- [Time Management Strategy](#time-management-strategy)
- [Common Mistakes](#common-mistakes)
- [Revision Notes](#revision-notes)

---

## Test Structure

**Likely based on job description and industry standard for trainee engineer written tests.**

| Section | Questions | Time | Passing Criteria |
|---------|-----------|------|------------------|
| Aptitude | 15-20 | 20 min | 60%+ (overall) |
| Technical MCQs | 20-25 | 25 min | |
| Coding | 2-3 | 30 min | |
| SQL | 2-3 | 15 min | |
| **Total** | **~45** | **~90 min** | |

---

## Section 1: Aptitude

### Topics

| Topic | Weight | Example |
|-------|--------|---------|
| Number Systems | 20% | Series completion, LCM/HCF |
| Percentages | 15% | Profit/loss, discounts |
| Time & Work | 15% | Work efficiency, pipes |
| Data Interpretation | 15% | Charts, tables |
| Logical Reasoning | 20% | Puzzles, analogies |
| Verbal Ability | 15% | Reading comprehension |

### Key Formulas to Remember

```
Percentage: (Value/Total) × 100
Profit %: (Profit/CP) × 100
Speed: Distance/Time
Work: (Work done)/(Time taken)
Simple Interest: (P × R × T)/100
Compound Interest: P(1 + R/100)^T - P
```

---

## Section 2: Technical MCQs

### Topics

| Topic | Weight | Focus Areas |
|-------|--------|-------------|
| Python | 35% | Output prediction, error detection, code behavior |
| SQL | 20% | Query output, join results |
| REST APIs | 15% | Methods, status codes, headers |
| JSON | 10% | Structure, parsing |
| Git | 10% | Commands, workflow |
| General CS | 10% | Time complexity, basic OS, data structures |

### Python MCQ Pattern

```python
# Output Question
x = [1, 2, 3]
y = x
y.append(4)
print(x)
# What is the output?
# A) [1,2,3]  B) [1,2,3,4]  C) Error  D) [1,2,3,4,4]

# Answer: B) [1,2,3,4]  (y is a reference to x)
```

```python
# Error Detection
def func(a, b=[]):
    b.append(a)
    return b

print(func(1))
print(func(2))
# What is the output?
# A) [1] [2]  B) [1] [1,2]  C) Error  D) [1] [2,1]

# Answer: B) [1] [1,2] (default mutable argument is shared)
```

---

## Section 3: Coding

### Typical Problems

| Difficulty | Topic | Example |
|------------|-------|---------|
| Easy | Strings | Reverse a string, check palindrome |
| Easy | Arrays | Find max/min, remove duplicates |
| Medium | Logic | Two sum, valid parentheses |
| Medium | Data Structures | Linked list reversal, stack |

### What They Evaluate

- **Correctness**: Does the code produce the right output?
- **Edge cases**: Empty input, single element, large input
- **Efficiency**: Not critical for trainee, but clean code matters
- **Syntax**: Python/JS code that compiles/runs

### Sample Coding Problems (with solutions)

See [Module 35: Coding Round](../35-Coding-Round/README.md) for 150 problems.

---

## Section 4: SQL

### Typical Problems

| Type | Example |
|------|---------|
| Basic SELECT | "Get all employees from HR department" |
| JOINs | "Get employee names with their department names" |
| Aggregation | "Count employees in each department" |
| Subquery | "Find employees earning above department average" |
| Data Manipulation | "Update salary by 10% for employees in IT" |

---

## Practice Questions: Aptitude

### Q1: Number Series
```
Find the next number: 2, 6, 12, 20, 30, ?

A) 40  B) 42  C) 44  D) 36
```

**Solution**: Difference increases by 2 each time: +4, +6, +8, +10. Next: +12. Answer: B) 42

---

### Q2: Percentage
```
A product priced at ₹2000 is sold at 15% discount. What is the selling price?

A) ₹1700  B) ₹1800  C) ₹1500  D) ₹1600
```

**Solution**: Discount = 15% of 2000 = 300. SP = 2000 - 300 = ₹1700. Answer: A) 1700

---

### Q3: Time & Work
```
A can do a work in 10 days. B can do the same work in 15 days.
How many days will they take working together?

A) 5  B) 6  C) 7  D) 8
```

**Solution**: A's 1 day = 1/10, B's 1 day = 1/15. Together = 1/10 + 1/15 = 5/30 = 1/6. Answer: B) 6 days

---

### Q4: Logical Reasoning
```
All cats are mammals. Some mammals are dogs. Therefore:
A) Some cats are dogs  B) All dogs are cats
C) No conclusion  D) Some mammals are cats
```

**Answer**: C) No conclusion

---

### Q5: Data Interpretation
```
A company's revenue (in lakhs) over 5 years:
2019: 50, 2020: 60, 2021: 75, 2022: 90, 2023: 100
What is the percentage growth from 2019 to 2023?

A) 50%  B) 100%  C) 200%  D) 150%
```

**Solution**: Growth = (100-50)/50 × 100 = 100%. Answer: B) 100%

---

## Practice Questions: Technical MCQs

### Python Output

**Q1**
```python
print(type([]))
# A) <class 'list'>  B) <class 'tuple'>  C) <class 'dict'>  D) Error
```
**Answer**: A

---

**Q2**
```python
x = "hello"
x[0] = "H"
print(x)
# A) "Hello"  B) "hello"  C) Error  D) "HELLO"
```
**Answer**: C (strings are immutable)

---

**Q3**
```python
def fn():
    x = 10
    def inner():
        nonlocal x
        x += 5
        return x
    return inner

f = fn()
print(f())
# A) 10  B) 15  C) Error  D) 5
```
**Answer**: B) 15

---

**Q4**
```python
a = [1, 2, 3]
b = a[:]
b[0] = 99
print(a[0])
# A) 99  B) 1  C) Error  D) [99]
```
**Answer**: B) 1 (slice creates a shallow copy)

---

**Q5**
```python
data = {"a": 1, "b": 2}
print(data.get("c", 0))
# A) None  B) KeyError  C) 0  D) "c"
```
**Answer**: C) 0

---

### REST APIs

**Q6**: Which HTTP method is used to update a resource partially?
- A) PUT  B) PATCH  C) POST  D) DELETE

**Answer**: B) PATCH

---

**Q7**: What does status code 201 indicate?
- A) OK  B) Created  C) No Content  D) Found

**Answer**: B) Created

---

**Q8**: What is the purpose of the Authorization header?
- A) Identify the client app  B) Specify content type
- C) Provide authentication credentials  D) Set caching policy

**Answer**: C

---

### SQL

**Q9**: Which SQL clause filters groups after aggregation?
- A) WHERE  B) HAVING  C) FILTER  D) GROUP BY

**Answer**: B) HAVING

---

**Q10**: What does the following query return?
```sql
SELECT * FROM employees WHERE department_id IN 
(SELECT id FROM departments WHERE name = 'IT');
```
- A) All employees  B) IT department employees  C) All departments  D) Error

**Answer**: B) IT department employees

---

### Git

**Q11**: What command creates a new branch and switches to it?
- A) `git branch new-branch`  B) `git checkout -b new-branch`
- C) `git switch new-branch`  D) `git new new-branch`

**Answer**: B

---

**Q12**: What's the difference between `git pull` and `git fetch`?
- A) Same thing  B) pull = fetch + merge
- C) fetch = pull + merge  D) No difference

**Answer**: B

---

## Practice Questions: Coding

### Q1: Reverse a String
```python
# Write a function to reverse a string without using [::-1]

def reverse_string(s):
    chars = list(s)
    left, right = 0, len(chars) - 1
    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1
    return "".join(chars)

print(reverse_string("hello"))  # "olleh"
```

---

### Q2: Find Duplicates
```python
# Find all duplicate elements in an array

def find_duplicates(arr):
    seen = set()
    duplicates = set()
    for num in arr:
        if num in seen:
            duplicates.add(num)
        else:
            seen.add(num)
    return list(duplicates)

print(find_duplicates([1, 2, 3, 2, 4, 3]))  # [2, 3]
```

---

### Q3: Valid Parentheses
```python
# Check if parentheses are balanced

def is_valid(s):
    stack = []
    pairs = {")": "(", "}": "{", "]": "["}
    for char in s:
        if char in pairs.values():
            stack.append(char)
        elif char in pairs:
            if not stack or stack.pop() != pairs[char]:
                return False
        else:
            return False
    return len(stack) == 0

print(is_valid("({[]})"))  # True
print(is_valid("({[})"))   # False
```

---

### Q4: Two Sum
```python
# Find two numbers that add up to target

def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

---

## Practice Questions: SQL

### Q1: Basic SELECT
```sql
-- Get all employees in the Sales department
SELECT * FROM employees WHERE department = 'Sales';
```

---

### Q2: JOIN
```sql
-- Get employee names with their department names
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;
```

---

### Q3: Aggregation
```sql
-- Count employees in each department
SELECT department_id, COUNT(*) as employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5
ORDER BY employee_count DESC;
```

---

### Q4: Subquery
```sql
-- Find employees earning more than department average
SELECT name, salary, department_id
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
    WHERE department_id = e.department_id
);
```

---

## Time Management Strategy

```mermaid
graph TD
    Start[Start Test] --> Aptitude[15 min: Aptitude]
    Aptitude --> TechMCQ[20 min: Technical MCQs]
    TechMCQ --> Coding[35 min: Coding]
    Coding --> SQL[15 min: SQL]
    SQL --> Review[5 min: Review]
```

### Golden Rules

1. **Don't get stuck** — If a question takes >2 minutes, mark and move on
2. **Answer every question** — No negative marking in most tests
3. **Write something for coding** — Partial credit is better than zero
4. **Check syntax** — SQL syntax mistakes cost marks
5. **Use elimination** — MCQs: eliminate 2 wrong options first

---

## Common Mistakes

| Mistake | Why It Hurts | Fix |
|---------|-------------|-----|
| Spending 10 min on one aptitude Q | No time for coding | Skip after 2 min |
| Not reading MCQs carefully | Wrong answers | Read all options |
| Writing code without testing | Bugs you miss | Test with example |
| Forgetting SQL GROUP BY with aggregate | Syntax error | Always use GROUP BY with COUNT/SUM |
| Leaving coding blank | Zero marks | Write pseudocode at minimum |

---

## Revision Notes

### Quick Python Facts

| Concept | Key Point |
|---------|-----------|
| Lists are mutable | `list.append()` modifies in place |
| Tuples are immutable | Can't change after creation |
| Strings are immutable | `s.replace()` returns new string |
| Dict keys must be hashable | Lists can't be keys |
| Default arguments evaluated once | Mutable defaults are shared |
| `is` checks identity | `==` checks equality |
| `deepcopy` vs `copy` | deepcopy copies nested objects |

### Quick REST Facts

| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Read | Yes | Yes |
| POST | Create | No | No |
| PUT | Update (full) | Yes | No |
| PATCH | Update (partial) | No | No |
| DELETE | Delete | Yes | No |

### Quick SQL Facts

| Clause | Purpose | When Used |
|--------|---------|-----------|
| WHERE | Filter rows | Before GROUP BY |
| HAVING | Filter groups | After GROUP BY |
| ORDER BY | Sort results | Last |
| LIMIT | Limit rows | End of query |

---

## Cross-Links

- Previous → [03 Interview Strategy](../03-Interview-Strategy/README.md)
- Next → [05 Python](../05-Python/README.md)
- Back to → [README](../README.md)

---

## Summary

The written test is a filter. 60% of candidates fail here. But with focused preparation — aptitude practice, Python MCQs, basic coding, and SQL — you can clear it comfortably. Focus on accuracy, not speed. Every mark counts.
