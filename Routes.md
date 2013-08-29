### Current Routes
 `/live/:user/` : `Verb: GET` Follow a live presentation from user:use. `/admin/` : `Verb: GET` Control your live presentation. `/user/:user/upload/` : `Verb: POST` Upload a presentation archive. (The archive must be located at `req.files.upload`) `/start/:id/` : Initialize a new session with the slides matching id, providing the authenticated use matches the owner of the slides.

> Use absolute path to serve files from the public folder.
> For example to serve the file style.css in the css folder in public,  
> the path should be `/css/style.css` and not `css/style.css`.

> All paths should end up with a trailing `/`.





### User 

##### Root
If the user is signed in it redirects to `/:user` , If not user sees a promotional page that also features sign in or sign up forms 
````
GET /
````

#### Homepage 
````
GET /:user
````

####  Create new user 
````
GET /register/
````

#### Sign in page 
````
GET /sign_in/
````

#### Authenticate user 
````
POST /sign_in/
````

#### Sign out user 
````
POST /sign_out/
````

#### Upload a presentation
````
GET /:user/upload/
````

#### List user account settings
````
GET /:user/settings/
````

#### Update user account settings
````
PUT /:user/settings/
````

#### Check if the supplied parameters exist
````
GET /users/check/?name=name
````
###### Parameters
<dl>
<dt>name</dt>
  <dd>
A username to check against.</dd>
</dl>




### Presentation 

#### list presentations of user 
````
GET /:user/presentations
````

#### list presentations of user that have the specific questions 
````
GET /:user/presentations
````
###### Parameters
<dl>
<dt>question</dt>
  <dd>
The id of the question in an ObjectId compatible string.</dd>
</dl>


#### get a presentation with a specific id 
````
GET /:user/presentations/:presentationid
````
###### Parameters
<dl>
  <dt>role</dt>
  <dd>
    <code>viewer</code>,<code>presenter</code>,<code>assistant</code>,
    default: the role of the the user. 
  </dd>
  <dt>view</dt>
  <dd><code>presentation</code>,<code>ctrl</code>,
    default: <code>presentation</code>.</dd>
  <dt>slide_id</dt>
  <dd>
The string id of the slide as specified inside the html of the presentation.</dd>
</dl>


#### Create new presentation (upload a file) 
````
POST /:user/presentations
````

#### update presentation (upload a file | or content type) 
````
PUT /:user/presentations/:presentationid
````

#### display presentation 
````
DELETE /:user/presentations/:presentationid
````

#### launch editor for specific presentation 
````
GET /:user/presentations/:presentationid/edit
````


### Question 

#### list all questions of the user
````
GET /:user/questions/
````
###### Parameters
<dl>
  <dt>sort</dt>
  <dd>
    Sort ascending <code>+</code> or descending <code>-</code><br />
    <code>+presentation</code>,<code>-presentation</code>,
    <code>+date</code>,<code>-date</code>,
    <code>+name</code>,<code>-name</code>,
    default:</code><code>+date</code>.
  </dd>
  <dt>course</dt>
  <dd>Comma seperated id strings of the courses the question should belong in.</dd>
  <dt>presentation</dt>
  <dd>Comma seperated id strings of the presentations the question should belong in.</dd>
</dl>


#### get a question with specific id 
````
GET /:user/questions/:questionid
````

#### Create new question 
````
POST /:user/questions
````

#### update question 
````
PUT /:user/questions/:questionid
````

#### display question 
````
DELETE /:user/questions/:questionid
````

#### launch editor for specific question 
````
GET /:user/questions/:questionid/edit
````



### Live presentation 

#### Initialize a new session for a specific presentation 
````
POST /:user/presentations/:presentationid
````
###### Parameters
<dl>
<dt>start</dt>
  <dd>
Starts a new presentation. Empty value</dd>
<strong>Note:</strong> If <code>start</code> is not specified a request that contains valid presentation fields may alter the presentation,
</dl>

#### List live presenations for :user
Useful as a permalink and also in case we have
more than one live presentations 
````
GET /:user/live
````

#### Connect to the specific live presentation 
````
GET  /:user/presentations/:presentationid/live/:liveid
````
###### Parameters
<dl>
  <dt>role</dt>
  <dd>
    <code>viewer</code>,<code>presenter</code>,<code>assistant</code>,
    default: the role of the the user. 
  </dd>
  <dt>view</dt>
  <dd><code>presentation</code>,<code>ctrl</code>,
    default: <code>presentation</code>.</dd>
</dl>


##### Optional 

##### Render presentation in iFrame (used for thumbnails) 
````
GET /:user/presentations/:presentation/iframe
````
###### Parameters
<dl>
<dt>slide_id</dt>
  <dd>
The string id of the slide as specified inside the html of the presentation.</dd>
</dl>
