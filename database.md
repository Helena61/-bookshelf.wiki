# Tested with Mysql 8.0.18

## Export and Import

## Select-statements

### bookshelfs
`SELECT * FROM bookshelf.book;`

## Stored Procedures

### SP : owner_and_bookshelf_withBooks_filter_byMobile

```
DELIMITER //
CREATE PROCEDURE owner_and_bookshelf_withBooks_filter_byMobile
(IN phone CHAR(50))
BEGIN
  SELECT o.firstname ,s.name,b.title 
  FROM bookshelf s, book b,owner o
  WHERE s.id = b.fk_bookshelfid
  AND o.id=s.fk_ownerid
  AND o.phone=phone;
END //
DELIMITER ;
```

### SP: book_and_author_filtertag

```
DELIMITER //
CREATE PROCEDURE book_and_author_filtertag
(IN tag json)
BEGIN
  SELECT a.firstname, a.lastname, b.title, b.publisher,b.tags FROM book b, author a
  WHERE JSON_CONTAINS(tags, '["Epikuros"]')
  AND b.fk_authorid=a.id;
END //
DELIMITER ;
```

## Call Stored Procedures

### book_and_author_filtertag

call bookshelf.book_and_author_filtertag('["Epikuros"]');

## Triggers
