- Fetch all the books in my library
```
GET /books?user={user_id}
```

- Add, remove, and update books in my library
```
GET /book/{book_id}  
POST /book
PUT /book/{book_id}
DELETE /book/{book_id}  
(The user_id will be obtained from the stored logged in user in backend)
```

- Find books by a particular author   
```
GET /books?author={author_id}
```

- Find all books published in a given date range   
```
GET /books?start={start_date}&end={end_date}
```
 
- Find books on a certain subject or genre (i.e scientific books, sci-fi, horror, reference)   
```
GET /books?genre={genre_type}
```

- Group books together into lists (i.e "my favorite sci-fi books of 2016")   
```
POST /list
{ books: [book1, …], listName: xxx}
```

- Combine any of the above to create a more complex search query (i.e all horror books published by Stephen Hawking between 1815 and 1820)   
```
GET /books?author=Stephen_Hawking&start=1815&end=1820&genre=horror
```

- Mark a book as "loaned out" to an individual   
```
PUT /book/{book_id}?loanedOut=true
{toWhom: user_id, returnDate: date}
```

- Remind the individual I loaned my book to that they need to return it by some date I've chosen   
```
POST /reminder?book={book_id}
{toWhom: user_id, returnDate: date}
```

- Add, remove or update notes about a particular book for later reference    
```
GET /book/{book_id}/note/{note_id}  
POST /book/{book_id}/note  
PUT /book/{book_id}/note/{note_id}   
DELETE /book/{book_id}/note/{note_id} 
```

- See which books are loaned out and to whom; also see whether they have returned them on time or not   
```
GET /books?loanedOut=true&fields=toWhom&returnDate
``` 