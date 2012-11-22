Suggestions
===========

Add suggestions for the project below (do not change suggestions from others.)

URL Structure
-------------

* **/** : login screen or create new Professor account.
* **/:user** : home screen for account. List all presentations, upload new ones.
* **/:user/admin/:presentation** : display and control a presentation when it is broadcast.
* **/:user/stats/:presentation** : display stats about current presentation. Nb of viewers, audience participation, ...
* **/:user/live/:presentation** : display and follow the presentation, answer questions as they come.
* **/:user/edit/:presentation** : questions editor for the presentation.

Presentation Upload Structure
-----------------------------

Upload a single folder whose name will be used as the presentation title. (Can be changed later on.)  
The folder has the following structure:
 * **Folder (Presentation title)**
     * **index.html** Only contains the div="impress" part of the impress presentation not a full html page. Eventually could be changed to index.ejs or impress.ejs.
     * **style.css** (style used for your impress presentation)
     * **extra files** such as images (cna be in an img folder)
     * no js files allowed (?)
