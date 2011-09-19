# View / Add / Edit / Delete Design Patter
## Using Knockout.js with Web Application
I write a lot of web applications.  In general, to me this means a front end web page containing data from a database fetched through services.  Specifically, I use .Net technology for all of this technology.
Recently I started working with Knockout.js.  This client-side scripting technology lays quite comfortably between the presentation layer and the data layer fulfilling the design pattern known as MVVM – Model View View Model.
I love Knockout.  It’s changed the way I think about web design permanently.  And this is a good thing.  In this article I will be exploring one re-usable technique I’ve been employing to handle the very common task of Viewing, Editing, Adding, and Deleting records from a web page.  

***
### Dependencies
For this to work, you will need several pieces in your project.  
* Jquery – version 1.6.3
* Jquery Tmp – version 1.0.0 pre
* Knockout – version 1.3beta
* Knockout Mapping Plugin
* Jquery Tablesorter Plugin (optional)

These script files need to be included in the order shown above.

### Warning
This isn’t a best-practice or full-description blog.  This is a method I’ve worked out that seems to be working for me.  Could there be a more efficient way of doing things?  Can’t there always?  So, take what I’ve done here with a grain of salt.  I’ve already found spots in the approach below that scream inefficient and am working on some ways of tightening that up.

### Assumptions
I tend to work on data sets that are manageable in size.  I’m talking <1000 records at a time.  If you are working on giant data sets with millions of records, I’m pretty sure the approach below is going to be a bit too slow.  And by a bit, I mean, unmanageably slow!
