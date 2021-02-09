```
SELECT 
	L.*,
	S.uploaded,
	S.approval,
	S.approval_message,
	T.tag,
	T.seq AS tag_seq,
	A.author,
	A.seq AS author_seq
FROM level AS L
INNER JOIN STATUS AS S ON L.id = S.id
LEFT JOIN level_tag AS T ON L.id = T.id
LEFT JOIN level_author AS A ON L.id = A.id

EXPLAIN QUERY PLAN
SELECT L.*, ROW_NUMBER() OVER (ORDER BY L.uploaded DESC, L.last_updated DESC) AS row_num from levels as L
LIMIT 10


SELECT
A.* FROM (
    SELECT L.*, ROW_NUMBER() OVER (ORDER BY L.uploaded DESC, L.last_updated DESC) AS row_num from levels as L
    LIMIT 10 OFFSET 10
) AS A


SELECT
q.*
FROM (
	SELECT
		l.*,
		ROW_NUMBER() OVER (ORDER BY l.uploaded DESC, l.last_updated DESC) AS row_num
		FROM levels AS l
	LIMIT 10 OFFSET 10
)
AS q
LEFT JOIN level_tag AS t ON t.id = q.id
LEFT JOIN level_author AS a ON a.id = q.id
ORDER BY row_num ASC



SELECT
q.*
FROM (
SELECT
    level.*,
    ROW_NUMBER() OVER (ORDER BY rank) AS row_num
FROM ft
INNER JOIN level ON level._rowid_ = ft._rowid_
INNER JOIN STATUS ON status.id = level.id
WHERE ft MATCH 'noche'
LIMIT 10 OFFSET 0
)
AS q
LEFT JOIN level_tag AS t ON t.id = q.id
LEFT JOIN level_author AS a ON a.id = q.id
ORDER BY row_num ASC



```