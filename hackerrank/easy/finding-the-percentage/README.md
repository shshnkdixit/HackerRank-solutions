# Finding the percentage

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

The provided code stub will read in a dictionary containing key/value pairs of name:\[marks\] for a list of students.  Print the average of the marks array for the student name provided, showing 2 places after the decimal.  

**Example**  
$\text{marks key:value pairs are}$  
$\text{'alpha': [20, 30, 40]}$  
$\text{'beta': [30, 50, 70]}$  
$\text{query_name = 'beta'}$  

The **query_name** is 'beta'.  beta's average score is $(30+50+70)/3 = 50.0$.

**Input Format**

The first line contains the integer $n$, the number of students' records. The next $n$ lines contain the names and marks obtained by a student, each value separated by a space. The final line contains **query_name**, the name of a student to query.

**Constraints**

+ $2 \le n \le 10$  
+ $0 \le marks[i] \le 100$  
+ $\text{length of marks arrays} = 3$  

**Output Format**

Print one line: The average of the marks obtained by the particular student correct to 2 decimal places.

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2027-01-02T14:05:16.987Z  

```py
if __name__ == '__main__':
    n = int(input())

    student_marks = {}

    for _ in range(n):
        name, *marks = input().split()
        student_marks[name] = list(map(float, marks))

    query_name = input()

    average = sum(student_marks[query_name]) / len(student_marks[query_name])

    print(f"{average:.2f}")

```

---

[View on HackerRank](https://www.hackerrank.com/challenges/finding-the-percentage/problem)