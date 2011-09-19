# View / Add / Edit / Delete Design Patter
## Using Knockout.js with Web Application
I write a lot of web applications.  In general, to me this means a front end web page containing data from a database fetched through services.  Specifically, I use .Net technology for all of this technology.
Recently I started working with Knockout.js.  This client-side scripting technology lays quite comfortably between the presentation layer and the data layer fulfilling the design pattern known as MVVM – Model View View Model.
I love Knockout.  It’s changed the way I think about web design permanently.  And this is a good thing.  In this article I will be exploring one re-usable technique I’ve been employing to handle the very common task of Viewing, Editing, Adding, and Deleting records from a web page.  

***
### Dependencies
For this to work, you will need several pieces in your project.
1. Jquery - version 1.6.3
2. Jquery tmp - version 1.0.0 pre
3. Knockout – version 1.3beta
4. Knockout Mapping Plugin
5. Jquery Tablesorter Plugin (optional)

These script files need to be included in the order shown above.

### Warning
This isn’t a best-practice or full-description blog.  This is a method I’ve worked out that seems to be working for me.  Could there be a more efficient way of doing things?  Can’t there always?  So, take what I’ve done here with a grain of salt.  I’ve already found spots in the approach below that scream inefficient and am working on some ways of tightening that up.

### Assumptions
I tend to work on data sets that are manageable in size.  I’m talking <1000 records at a time.  If you are working on giant data sets with millions of records, I’m pretty sure the approach below is going to be a bit too slow.  And by a bit, I mean, unmanageably slow!

### Basic UI – Desired Outcome
1. When user loads page, they are presented with a grid of records.  Each grid row shows only portions of the total record.
2. The user is presented with an Edit and Delete button on the grid.  
3. The user is also presented with an Add One button at the top of the grid.
4. Clicking either of the Edit or Add One buttons hides the grid and displays an editor revealing all the fields of the dataset.
5. Clicking the Delete button prompts a “confirm”, which then will proceed to removing the record from the database, and ultimately from the grid.
6. The record editor has a CANCEL feature that allows the user to make changes on the form, but upon cancel see no changes in the grid.
7. Clicking SAVE in the editor results in the record being submitted to the server, the editor hidden, and the grid refreshed to contain the new/updated information.
This design pattern is everywhere in my applications, so I’ve taken a lot of time to narrow down the most relevant bits.  Of course, there are other considerations like conditional select controls and form validation, but these 7 items are the non-negotiable pieces IMHO.
