
Exchange Seats
Problem Statement
Given a Seat table of students with continuous ids starting from 1, swap the seat id of every two consecutive students. If the number of students is odd, the last student's id is not swapped.

Return the result ordered by id ascending.

Table Schema
Column Name	Type	Description
id	int	Primary key — seat id (1, 2, 3...)
student	varchar	Name of the student
id is the primary key.

IDs are continuous starting at 1 (no gaps), which is critical for the solution.

Example
Input:

id	student
1	Abbot
2	Doris
3	Emerson
4	Green
5	Jeames
Output:

id	student
1	Doris
2	Abbot
3	Green
4	Emerson
5	Jeames
Explanation:

Ids 1 & 2 swap → Doris moves to id 1, Abbot to id 2.

Ids 3 & 4 swap → Green moves to id 3, Emerson to id 4.

Id 5 is the last row and odd (total count = 5) → Jeames stays at id 5.

Odd-count vs even-count behavior:

Total students	Last row handling
Even (e.g., 4)	Last row (id 4, even) swaps with id 3 → all rows swapped
Odd (e.g., 5)	Last row (id 5, odd) has no partner → stays put
Approach
For each row, compute a new id using a CASE expression:

Odd id & not the last row → id + 1 (swap forward)

Even id → id - 1 (swap backward)

Odd id & is the last row → id (unchanged)

Then ORDER BY the computed id ascending.

The "is it the last row?" check is done by comparing id against the total count (or MAX(id), which is identical since ids are continuous from 1).

Complexity
Time: O(N) — single pass over the table (the subquery COUNT(*)/MAX(id) is computed once).

Space: O(N) for the result set.

Notes / Edge Cases
Single student (count = 1): id 1 is odd and is the last row → no swap, returned unchanged.

Empty table: returns an empty result.

Continuous ids matter: if ids had gaps, id % 2 parity logic would break — but the problem guarantees 1, 2, 3, ..., n.

Ordering: The ORDER BY id ASC must reference the new (computed) id, not the original, to satisfy the output requirement.

Alternative without subquery (MySQL 8+ / PostgreSQL): use MAX(id) OVER () as a window function to avoid the correlated subquery:

sql
SELECT
    CASE
        WHEN id % 2 = 1 AND id < MAX(id) OVER () THEN id + 1
        WHEN id % 2 = 0 THEN id - 1
        ELSE id
    END AS id,
    student
FROM Seat
ORDER BY id;
