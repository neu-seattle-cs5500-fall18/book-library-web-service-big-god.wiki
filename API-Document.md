- Add, remove, and update books in my library   
```
PUT /user=user_id/book=book_id   
DELETE /user=user_id/book=book_id   
POST /user=user_id/book=book_id   
GET /user=user_id/book=book_id   
```

- Find books by a particular author   
```
GET /books/author=author_id
```

- Find all books published in a given date range   
```
GET /books/dateRange=date_range
```
 
- Find books on a certain subject or genre (i.e scientific books, sci-fi, horror, reference)   
```
GET /books/genre=genre_type
```

- Group books together into lists (i.e "my favorite sci-fi books of 2016")   
```
POST /list
{ books: [book1, …], listName: xxx}
```

- Combine any of the above to create a more complex search query (i.e all horror books published by Stephen Hawking between 1815 and 1820)   
```
// TODO  
```

- Mark a book as "loaned out" to an individual   
```
POST /user=user_id/book=book_id/loanedOut=true
```

- Remind the individual I loaned my book to that they need to return it by some date I've chosen   
```
POST /user=user_id/book=book_id/returnDate=date
```

- Add, remove or update notes about a particular book for later reference    
```
PUT /user=user_id/book=book_id/note   
DELETE /user=user_id/book=book_id/note=note_id   
POST /user=user_id/book=book_id/note=note_id   
GET /user=user_id/book=book_id/note=note_id   
```

- See which books are loaned out and to whom; also see whether they have returned them on time or not   
```
GET /book=book_id/loanedOut/status  
``` 

