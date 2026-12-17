Count Salary Categories
Problem Statement
Given an Accounts table where each row represents a bank account and its monthly income, count how many accounts fall into each of three salary categories:

Low Salary: income < 20000

Average Salary: 20000 <= income <= 50000

High Salary: income > 50000

The result must include all three categories, showing 0 for any category with no accounts.

Table Schema
Column Name	Type	Description
account_id	int	Primary key — unique account ID
income	int	Monthly income of the account
Example
Input:

account_id	income
3	108939
2	12747
8	87709
6	91796
Output:

category	accounts_count
Low Salary	1
Average Salary	0
High Salary	3
Explanation:

Low Salary (< 20000): account 2 (12747) → 1 account

Average Salary (20000–50000): none → 0 accounts (still must appear!)

High Salary (> 50000): accounts 3 (108939), 8 (87709), 6 (91796) → 3 accounts

Approach
Write three separate queries, each counting rows that satisfy one category's income range.

Each query always returns one row (aggregate COUNT(*) returns 0 when no rows match).

Combine all three rows with UNION ALL so every category is guaranteed to appear in the output.

⚠️ Why not GROUP BY? A GROUP BY on a computed category would omit categories that have no matching accounts, violating the requirement that all three categories must be present. Constructing the categories explicitly (via UNION ALL) guarantees all three rows exist.

Complexity
Time: O(N) — the table is scanned three times (once per category). Each scan is a simple linear pass.

Space: O(1) — only three output rows regardless of input size.

Notes / Edge Cases
Empty category: Handled automatically — COUNT(*) over an empty set returns 0 in a single row.

Boundary values: 20000 and 50000 belong to Average Salary (inclusive). Use BETWEEN 20000 AND 50000 or income >= 20000 AND income <= 50000.

Empty table: The output still contains all three categories, each with count 0.

Ordering: Not required by the problem ("any order"), but if you want a stable order, wrap the query and ORDER BY FIELD(category, 'Low Salary', 'Average Salary', 'High Salary') (MySQL) or use a CASE sort key.

Alternative approaches: You can also use SUM(CASE WHEN ... THEN 1 ELSE 0 END) with a hardcoded category list, or LEFT JOIN against a category lookup — but the UNION ALL approach is the simplest and most portable.

This response is AI-generated, for reference only.

