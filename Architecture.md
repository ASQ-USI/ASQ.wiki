# Architecture of the ASQ app
The [ASQ](https://github.com/jacquesd/ASQ) app utilizes websockets to transfer events between connected clients and the server. The basic entitities of the app are:
* <a href="#User">User</a>
* <a href="#Slideshow">Slideshow</a>
* <a href="#Question">Question</a>
* <a href="#Session">Session</a>
* <a href="#Stats">Stats</a>

In the following sections we present the architecture of the basic entities of ASQ
## Database Schema
## Entities
<h3 id="User">User</h3>
<h3 id="Slideshow">Slideshow</h3>
<h3 id="Question">Question</h3>
<h3 id="Session">Session</h3>
<h3 id="Stats">Stats</h3>

## Implementation Details
### WebSockets
Websockets connect immediately once the page is loaded. Admin sockets should be authenticated.
#### Events
* `viewer` : Emitted by a follower when he first joins the presentation.
* `admin` : Emitted by an admin when he first joins his presentation.
* `goto` : Emitted by an admin when he moves to a slide. Sent to everyone (Everyone should move to the slide.)
* `impress:start`  : Emitted by an admin when he hides the welcome popup and starts the presentation. Sent to everyone.

### Routes
* `/live/:user` : `Verb: GET` Follow a live presentation from user *:user*.
* `/admin` : `Verb: GET` Control your live presentation.
* `/upload` : `Verb: POST` Upload a presentation archive. (The archive must be located at `req.files.upload`)

> Use absolute path to serve files from the public folder.
> For example to serve the file style.css in the css folder in public,  
> the path should be `/css/style.css` and not `css/style.css`.