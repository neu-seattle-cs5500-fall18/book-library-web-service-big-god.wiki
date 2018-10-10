- Fetch all the books in my library
```
GET /books?owner_id={user_id}
```

- Add, remove, and update books in my library
```
GET /books?book_id={book_id}  
POST /books
{
  'title': book_title,
}
PUT /books?book_id={book_id}
DELETE /books?book_id={book_id}  
(The owner_id will be obtained from the stored logged in user in backend)
```

- Find books by a particular author   
```
GET /books?author_id={author_id}
```

- Find all books published in a given year range   
```
GET /books?year_start={year1}&year_end={year2}
```
 
- Find books on a certain subject or genre (i.e scientific books, sci-fi, horror, reference)   
```
GET /books?genre={genre_type}
```

- Group books together into lists (i.e "my favorite sci-fi books of 2016")   
```
POST /lists
{
  'name': list_name,
}
PUT /lists?list_name={list_name}
{
  books: 
   {
     'book_id': book_id_1,
   },
   {
     'book_id': book_id_2,
   }, 
}
```

- Combine any of the above to create a more complex search query (i.e all horror books published by Stephen Hawking between 1815 and 1820)   
```
GET /books?author_firstname=Stephen&author_lastname=Hawking&year_start=1815&year_end=1820&genre=horror
```

- Mark a book as "loaned out" to an individual   
```
POST /loans
{
  'book_id': book_id,
  'to_user_id': user_id,
  'return_date': date,
}
```

- Remind the individual I loaned my book to that they need to return it by some date I've chosen   
```
POST /reminder?book={book_id}
{toWhom: user_id, returnDate: date}
```

- Add, remove or update notes about a particular book for later reference    
```
GET /notes?node_id={node_id}
POST /notes
{
  'book_id': book_id,
  'note': string,
}  
PUT /notes?note_id={note_id}  
DELETE /notes?note_id={note_id}
```

- See which books are loaned out and to whom; also see whether they have returned them on time or not   
```
GET /loans?returned=false&fields=to_user_id&return_date
``` 