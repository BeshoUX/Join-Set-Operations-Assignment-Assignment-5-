```sql
-- Question 1
SELECT * FROM movies;

-- Question 2
SELECT * FROM ratings;

-- Question 3
SELECT movie_id FROM ratings;

-- Question 4
SELECT title, rating FROM movies m
JOIN ratings r ON m.movie_id = r.movie_id;

-- Question 5
SELECT title, budget FROM movies m
JOIN ratings r ON m.movie_id = r.movie_id;

-- Question 6
SELECT title FROM movies m
JOIN credits c ON m.movie_id = c.movie_id;

-- Question 7
SELECT title, rating FROM movies m
LEFT JOIN ratings r ON m.movie_id = r.movie_id;

-- Question 8
SELECT title FROM movies m
LEFT JOIN ratings r ON m.movie_id = r.movie_id
WHERE r.rating IS NULL;

-- Question 9
SELECT title, AVG(rating) AS Average_Rating FROM movies m
LEFT JOIN ratings r ON m.movie_id = r.movie_id
GROUP BY title;

-- Question 10
SELECT m.movie_id, r.movie_id FROM movies m
LEFT JOIN ratings r ON m.movie_id = r.movie_id
UNION
SELECT m.movie_id, r.movie_id FROM movies m
RIGHT JOIN ratings r ON m.movie_id = r.movie_id;

-- Question 11
SELECT title FROM movies m
LEFT JOIN ratings r ON m.movie_id = r.movie_id
WHERE r.movie_id IS NULL
UNION
SELECT title FROM movies m
RIGHT JOIN ratings r ON m.movie_id = r.movie_id
WHERE m.movie_id IS NULL;

-- Question 12
SELECT movie_id FROM movies
UNION
SELECT movie_id FROM ratings;

-- Question 13
SELECT movie_id FROM movies
UNION ALL
SELECT movie_id FROM ratings;

-- Question 14
SELECT title AS combined_date FROM movies
UNION
SELECT CAST(user_id AS CHAR) FROM ratings;

-- Question 15
SELECT title, COUNT(DISTINCT user_id) AS number_of_users FROM movies m
JOIN ratings r ON m.movie_id = r.movie_id
GROUP BY title
HAVING count(DISTINCT user_id) > 10;

-- Question 16
SELECT title, AVG(rating) AS Average_rating FROM movies m
JOIN ratings r ON m.movie_id = r.movie_id
GROUP BY title
HAVING AVG(rating) > (SELECT AVG(rating) FROM ratings);

-- Question 17
SELECT title FROM movies m
JOIN credits c ON m.movie_id = c.movie_id
LEFT JOIN ratings r ON m.movie_id = r.movie_id
WHERE r.rating IS NULL;
```
