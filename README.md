# Python Assignment

This README lists representative outputs for each question in `python_assignment..ipynb`. For interactive cells, results are shown.

---

## QUESTION 1  Store receipt 

Example inputs:

- bread: 4
- milk: 7
- eggs: 5
- sugar: 8

Output (example):
-----RECEIPTS-----
bread (x4): GHS 100.00
milk (x7): GHS 126.00
eggs (x5): GHS 12.50
sugar (x8): GHS 160.00
----------------------

subtotal: 358.65
discount: 39.85
total_cost: 398.5

---

## QUESTION 2  Student averages and top students 

Students and scores:

- audrey: math 85, english 92, science 88  -> average 88.33...
- eman:   math 90, english 85, science 91  -> average 88.67...
- adams:  math 78, english 80, science 75  -> average 77.67...
- paddy:  math 88, english 90, science 84  -> average 87.33...

Output:
audrey - math: 85, english: 92, science: 88, average: 88.33333333333333
eman - math: 90, english: 85, science: 91, average: 88.66666666666667
adams - math: 78, english: 80, science: 75, average: 77.66666666666667
paddy - math: 88, english: 90, science: 84, average: 87.33333333333333

Top student: eman with average score of 88.67

Top student by science:
{'name': 'eman', 'math': 90, 'english': 85, 'science': 91, 'average': 88.66666666666667}

---

## QUESTION 3  Salary adjustments

Original salaries:

- Kwame: 3200
- Akua: 4000
- Yaw: 2800
- Afia: 5000

Adjustment rules:

- add 7% if salary < 3500
- add 4% otherwise

Output:
Kwame | Old: 3200 | New: 3424.00
Akua | Old: 4000 | New: 4160.00
Yaw | Old: 2800 | New: 2996.00
Afia | Old: 5000 | New: 5200.00

(Note: the notebook also demonstrates `update()` by setting Kwame to 9999; final printed dict example:)
{'Kwame': 9999, 'Akua': 4000, 'Yaw': 2800, 'Afia': 5000}

---

## QUESTION 4 Even numbers processing

Process:

- take even numbers from 1..20 -> [2,4,6,8,10,12,14,16,18,20]
- pop first element (removes 2) -> [4,6,8,10,12,14,16,18,20]
- append 22 -> [4,6,8,10,12,14,16,18,20,22]

Output:
Even Numbers: [4, 6, 8, 10, 12, 14, 16, 18, 20, 22]
Total: 130
Average: 13.0

---

## QUESTION 5  Vowel counting 

Example input: `Hello World` (converted to lowercase inside the cell)

Computed counts:

- a: 0
- e: 1
- i: 0
- o: 2
- u: 0

input: "my name is paddy"

Output:
--- VOWEL COUNT (dictionary) ---
a: 2
e: 1
i: 1
o: 0
u: 0

Total vowels: 4
