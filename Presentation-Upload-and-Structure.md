# Definition
The definition is a hierarchy of files containing an impress.js slideshow and questions.
It has to be packaged in a zip archive.


#WORK IN PROGRESS
# Presentation Structure

As mentioned above, a presentation should be packaged in a zip archive.
The zip archive must be structured in the following way to work with ASQ:
 * **index.html** `[MANDATORY]` Only contains the div="impress" part of the impress slides not a full html page.
     * **style.css** (style used for your impress slides)
     * **img:**
          * **image files for the slides**
          * **...**
     * **questions.json** : JSON object containing a list of all questions for those slides
     * *no js files allowed (they will be discarded).*
