Welcome to the fILL wiki!

fILL has been in active development (and used in Manitoba public libraries) since 2012. We've been focused on adding functionality and streamlining user workflows... so things like this wiki are a little sparse at the moment.

To give you an idea how fILL works, take a look at the [fILL User's Guide](https://github.com/bibliophylum/fILL/blob/master/devdocs/fILL%20-%20User%20Guide.pdf).

Workflows, in general:
 
As a lender, the process would be something like:
* Go to "Lending to other libraries"
* "Pull List": Print the pull list, pull books from the stacks, and check them out in your local ILS (if you’ve set up your ILL partners as patrons in your ILS, and added those in fILL, you’ll get your barcode for the requesting library on the pull list to make checkouts in your ILS easier)
* "Respond": set the due date that your ILS gave you, and then for each item, click ‘Sent’ (or ‘Unfilled’, and choose a reason)
* "Renewal requests": see if a borrowing library is asking for a renewal
* "Check-ins": when an item returns from a borrowing library, go here to mark it as “checked-in”… and then check it into your local ILS.
 
As a borrower, it would be:
* Go to "Borrowing from other libraries"
* Search.  Click on a title to show some detail.  At the bottom of that title’s detail section, click on "Request _the_title_I_searched_for_".  fILL will make the request (the list is sorted by net-borrower/net-lender status, so that the highest net borrowers get targeted first).
* "Unfilled": if a lending library was unable to fill your request, it will show here.  You’ll have the option to try the next source (or cancel).
* "Receiving": When an ILL arrives in the mail, find it in the list and click ‘Receive’.  (Printing of date-due slips isn’t built yet, but this is where that will happen)
* "Renewals": Lets you ask the lender for an extension; this is also where you’ll see their response to a renewal request
* "Returns": When your patron brings the item back, find it here and click ‘Return’.  (Chances are, when you’re checking in items from your overnight drop box, if your ILS says "We don’t have that!" then it’s an ILL....)
* "Overdue": If you haven’t returned an item by the time the lender said it was due, it will show up here.
 
"Current ILLs" shows the state of all current borrows and loans;  "History" shows the state of ILLs that have completed their life cycles.
 
