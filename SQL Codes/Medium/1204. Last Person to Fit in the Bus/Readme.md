Last Person to Fit in the Bus
Problem Statement
A queue of people is waiting to board a bus with a weight limit of 1000 kg. People board one at a time, in order of turn. Find the person_name of the last person who can board without the total weight exceeding 1000 kg.

Boarding order is determined by turn (1 = first, n = last).

The bus stops boarding once the next person would push the total over 1000 kg.

It is guaranteed the first person always fits.

Table Schema
Column Name	Type	Description
person_id	int	Unique ID for each person
person_name	varchar	Name of the person
weight	int	Weight in kilograms
turn	int	Boarding order (1 = first, n = last)
person_id is unique.

turn values are 1..n (all distinct).

Example
Input:

person_id	person_name	weight	turn
5	Alice	250	1
4	Bob	175	5
3	Alex	350	2
6	John Cena	400	3
1	Winston	500	6
2	Marie	200	4
Boarding simulation (order by turn):

turn	person_name	weight	Running Total	Fits?
1	Alice	250	250	✅
2	Alex	350	600	✅
3	John Cena	400	1000	✅
4	Marie	200	1200	❌
5	Bob	175	—	❌
6	Winston	500	—	❌
Output:

person_name
John Cena
Explanation: Alice (250) + Alex (350) + John Cena (400) = 1000 kg exactly. Adding Marie next would make 1200 kg, exceeding the limit. So John Cena is the last person who fits.

Approach
Compute running total of weights ordered by turn using a window function: SUM(weight) OVER (ORDER BY turn).

Filter to rows where the running total ≤ 1000 (people who boarded).

Return the last such row by ordering on turn DESC and taking LIMIT 1.

Complexity
Time: O(N log N) — sorting by turn for the window function.

Space: O(N) for the windowed result set.

Notes / Edge Cases
Boundary case: If the total equals exactly 1000, that person still fits (use <=, not <).

All fit: If everyone fits, the answer is the person with the highest turn (last in queue).

Only one fits: If the first person already meets the limit and the next doesn't, the answer is the first person (guaranteed to fit).

turn is unique, so ordering by it gives a deterministic running total.

Works on MySQL 8+, PostgreSQL, SQL Server, and other DBs supporting window functions. For older MySQL, use a self-join to compute running sums instead
