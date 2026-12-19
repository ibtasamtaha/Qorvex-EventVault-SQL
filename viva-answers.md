# Viva Questions & Answers — Qorvex-EventVault

### Question 1: Primary Keys
> "Question number one. A primary key is a column in a table that uniquely identifies every single row. Like a student ID—even if two students have the same name, their IDs are different.
>
> A primary key must have three properties: it must be **unique** (no duplicates), **not null** (cannot be empty), and **stable** (should not change).
>
> These properties matter because in **Qorvex-EventVault**, two events can have the exact same title. So, if we want to update or delete one specific event, we cannot rely on the title. With a unique, non-null primary key `id`, PostgreSQL finds that exact row immediately without any confusion, and it also makes searching much faster."

---

### Question 2: Foreign Keys
> "Question number two. A foreign key is a column in one table that connects to the primary key of another table. It builds a link between a parent table and a child table.
>
> It maintains valid relationships through **referential integrity**. This means PostgreSQL checks that the value actually exists in the parent table before saving it. For example, in our **Qorvex-EventVault** `bookings` table, `event_id` references `events.id` and `attendee_id` references `users.id`.
>
> If someone tries to book an event with an ID that does not exist, the database rejects it. This stops orphan or fake records, and rules like `ON DELETE RESTRICT` prevent deleting a user or event if they still have active bookings."

---

### Question 3: Filtering — `WHERE` vs `HAVING`
> "Question number three. Both `WHERE` and `HAVING` filter data, but they work at different times.
>
> `WHERE` filters **individual rows** *before* any grouping happens, so we cannot use aggregate functions like `COUNT` or `SUM` inside it. On the other hand, `HAVING` filters **grouped rows** *after* `GROUP BY` and aggregate calculations are done.
>
> For example, in our **Qorvex-EventVault** sales report query: first, `WHERE status = 'confirmed'` removes all cancelled bookings at the row level. Second, `GROUP BY` groups the remaining bookings by event. Third, `COUNT` and `SUM` calculate total bookings and revenue. Finally, `HAVING COUNT(id) > 2` keeps only the event groups that have more than two confirmed bookings."

---

### Question 4: Joins — `INNER JOIN` vs `LEFT JOIN`
> "Question number four. Both `INNER JOIN` and `LEFT JOIN` combine data from two tables using a related column, but they handle unmatched rows differently.
>
> An `INNER JOIN` returns **only the matching rows** present in both tables. If a row in the left table has no match in the right table, it is completely removed from the result. For example, joining `events` and `bookings` in **Qorvex-EventVault** with `INNER JOIN` hides new events that have zero bookings.
>
> In contrast, a `LEFT JOIN` returns **all rows from the left table**, even if there is no match in the right table. For unmatched rows, it simply puts `NULL` in the right table's columns. So, a `LEFT JOIN` shows every event, and events with no bookings just show `NULL` for booking details."