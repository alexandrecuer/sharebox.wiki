# colibri architecture overview

## satisfactions controller

The specificity of this controller is to permit to record satisfactions **IN and OUT** of the files/folders system

Out of the files/folder system means whitout connecting things to an online deliverable, hosted in a folder shared to registered customer ie a public user recorder in the User table

We call this "free surveying of unregistered clients". It means we can survey client emails that are not recorded in the user table.

Once the email of a unregistered client has been validated  (after he has successfully answered to a free survey) he is recorded in the client table which is used for autocompletion tasks in the free surveying dashboard

so actually, colibri has a user table and a client table and maybe this bias is too complicated......

**The satisfactions controller is basically a classic rails controller leading the user to classic rails views (erb.html)**

Nevertheless, it has got 3 json API methods : run, index and json

- the run method is a complex filter on satisfactions records. It uses the private function prepare and some methods from the poll model : csv, count_sent_survets and stats
- the index method renders a json output of all satisfactions feedbacks for all polls
- the json method renders a json output of a single feedback given its id

the private function prepare creates the core of the SQL request. It validates the data range before constructing the request. It validates also the ncap parameter (to track feedbacks with dissatisfactions...) by converting it to an integer.
It also permits to filter on the project manager email by giving a fragment or a full email to search

the private arrange function is responsible for producing outputs in a human readable json format. It is used by both run and index methods

 


