## Questions Creation And Storage

Creation can be done through a JSON file: questions.json, which is uploaded along the slides.
It can also be created with the help of an online editor.

The questions can be stored either in a JSON file or in a collection (preferred)

Markup of the question is defined in a view (ejs file) and css. 

## Data Structure & Storage

### First Suggestion

Slides are uploaded as above. (As an archive if the upload of a directory is not possible.)
the questions.json file is parsed and integrated in a collection, the rest of the uploaded data remains as is, in the folder.

The remaining data will be stored in a multiples collections (MangoDB). See chart below:
![Data Structure 1](http://atelier.inf.usi.ch/~dafflonj/asq/ASQ_DB_model_1.png)

### Second Suggestion

Slides are uploaded the same as above except for the questions.json file which is not parsed into a collection but left as is and loaded into memory if the slides are needed.

This case only uses two collections, the users and the slides:  
![Data Structure 2](http://atelier.inf.usi.ch/~dafflonj/asq/ASQ_DB_model_2.png)

This can also be found on the [suggestion page](https://github.com/jacquesd/ASQ/wiki/Suggestions).

### Pros And Cons
<table>
<tr><th>First Suggestion</th><th>Second Suggestion</th></tr>
<tr><td>
<table>
<tr><th>Pros</th><th>Cons</th></tr>
<tr><td>Modular</td><td>More complex</td></th>
<tr><td>Scale more easily</td><td>Larger number of collections</td></th>
<tr><td>Separation of information</td><td> Redundancy and increased overhead</td></th>
<tr><td>Organised, easy to maintain</td><td></td></th>
</table>
</td><td>
<table>
<tr><th>Pros</th><th>Cons</th></tr>
<tr><td>Simple</td><td>Rigidity</td></th>
<tr><td>Less collections</td><td>Immobility</td></th>
<tr><td>No needless repetition</td><td>More difficult to share information</td></th>
<tr><td>Faster to implement at first</td><td>Must load questions from JSON into memory</td></th>
</table>
</td></tr>
</table>