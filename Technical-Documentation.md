#Technology Stack
*Database:* 
MongoDB
And in order to interact with mongoDb, I have used Mongoose.
In My website, User of role Buyer can search a book by either name of Book,ISBN or Author of Book. For Availing this feature, I have used mongoose-regexp (https://www.npmjs.com/package/mongoose-regexp) 

*FrontEnd:*
Boostrap: For Front End themes
Font awesome: For Website Icons
Angular JS- Front end Framework
Angular Routing- Front end Routing

*BackEnd:*
Nodejs: For Backend Framework
BCrypt-nodejs: To encrypt User Passwords
Passport, passport-local, passport-google-oauth, passport-facebook : Passport strategies for enabling user login and register locally, through google and facebook. 
Cookie and Cookie Parser: For managing sessions
Express and Express Session: Backend Server App
q : To resolve promises

*API:*
The third party API that I have used for this project is: Google Books API
https://developers.google.com/books/
Provides the details of book on the basis of query provided in url. Query can be either ISBN , Name of Book, Author of Book.
