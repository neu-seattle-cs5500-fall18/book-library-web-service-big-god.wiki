- Fetch all the books in my library
```
GET /user/{user_id}/books
```

- Add, remove, and update books in my library
```
GET /book/{book_id}  
POST /user/{user_id}/book
PUT /book/{book_id}
DELETE /book/{book_id}   
```

- Find books by a particular author   
```
GET /books/author/{author_id}
```

- Find all books published in a given date range   
```
GET /books/dateRange?start=startDate&end=endDate
```
 
- Find books on a certain subject or genre (i.e scientific books, sci-fi, horror, reference)   
```
GET /books/genre/{genre_type}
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
POST /book/{book_id}/loanedOut
{toWhom: user_id, returnDate: date}
```

- Remind the individual I loaned my book to that they need to return it by some date I've chosen   
```
POST /book/{book_id}/return/{returnDate}
```

- Add, remove or update notes about a particular book for later reference    
```
PUT /book/{book_id}/note/{note_id}   
DELETE /book/{book_id}/note/{note_id} 
POST /book/{book_id}/note   
GET /book/{book_id}/note/{note_id}   
```

- See which books are loaned out and to whom; also see whether they have returned them on time or not   
```
GET /book/{book_id}/loanedOut  
``` 
