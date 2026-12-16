# Bookmarks

**Code Come Up by Big Poppa Code** · [MambaScript](https://mambascript.org/) · [Wardell](https://wardell.codecomeup.com/) · [Kofu](https://kofu.codecomeup.com/)

This repository starts with a working notes app. You’ll turn it into a bookmark manager where two readers can save the same link, give it different names and keep their lists private. The finished code appears in the lessons below, one file at a time.

[Setup](#00--before-you-hit-record) · [API](#01--prove-the-api) · [Components](#02--give-each-screen-a-job) · [Styling](#03--make-the-next-action-obvious) · [Deployment](#04--put-the-same-app-on-a-server) · [Troubleshooting](#05--decide-whether-the-instructions-worked)

## 00 / Before you hit Record

**Build a place to save a link you will actually find again.** Start with this repository or generate the same notes app yourself in step 01.1. Finish by opening your own HTTPS address on a phone, signing in, and finding the link you renamed on your laptop.

The moment of truth comes in the middle. Give two people the same URL. Let one rename it. Ask the other to refresh. If their titles change together, you built a shared list. We’re building private shelves.

> **If you’re recording your build** • Type from these pages. Use the official docs linked at the point of need. Keep the camera rolling through mistakes. When the guide leaves you guessing, say the step number, what you expected, what you saw and what you tried. That moment is evidence.

### 00.1 / Know the finish line

![Two saved links on a desktop shelf](images/shelf.png)

You’ll sign up, sign in, save a title and URL, see only your own list, open an address in a new tab, rename a title in place with Enter, delete it and sign out. A refresh keeps the tab signed in while its token is valid. A server restart keeps the data. A fresh browser requires a login.

This is for someone who knows basic HTML and forms and can navigate a terminal. You can learn the MambaScript as you go. Budget four recording blocks with breaks at the checkpoints. The first pass is a usability test. There’s no speed target.

### 00.2 / Your setup

Use a Linux workstation with Bash, Git, curl, OpenSSL, Node **24**, npm **11**, a current browser and VS Code. Use two terminals. **A** runs the app. **B** runs checks in the same project folder. Commands without a VM label run locally. Stop at the first unexpected result. Never paste a terminal prompt into the shell.

~~~bash
node -v
npm -v
openssl version
code --profile "Code Come Up" --list-extensions --show-versions | grep -Ei 'mamba|kofu'
~~~

The third command should print an OpenSSL version. If Bash says `openssl: command not found`, install the `openssl` package with your Linux package manager and run the check again. You’ll use it in step 04.1 to generate two independent secrets on your own machine, even if you skip the VM.

Look for `arthurbernierjr.language-mambascript@2.0.4` and `arthurbernierjr.kofu@2.0.4`. If the profile is missing, create a [VS Code profile](https://code.visualstudio.com/docs/configure/profiles) named **Code Come Up**. Install MambaScript first, then Kofu. For local packages use Extensions → … → Install from VSIX. Reload the window. The editor checks and snippets are optional. You can use the project’s own compiler in any editor. If you skip the profile, use `code .` to open the project in your usual VS Code window.

**Choose a database before filming.** For the original MongoDB experience, have a local MongoDB service listening privately on loopback or a dedicated empty development database provisioned. For the fewest moving parts, pick SQLite. Node 24 supplies it. Use one at a time. The application files are identical. All application logic is MambaScript. Kofu supplies the view, standard CSS handles layout, and Bash and NGINX handle operations.

**If you plan to deploy publicly**, prepare a separate Linux VM account with SSH access, Node 24, npm 11, PM2, OpenSSL, NGINX, sudo and Certbot with its NGINX plugin. Use a spare hostname you own with DNS pointing to the VM, ports 80 and 443 reachable, and a free loopback port 4318. Use a fresh demo database. Verify SSH and DNS before recording. Keep passwords, keys, real infrastructure names, terminal history and connection strings off camera. Use a test account and public example links. You can finish the local production rehearsal without a domain.

### 00.3 / Map the original series

| Revisit | What to watch for | What you’ll do here |
|---|---|---|
| [Part 1 · forms](https://www.youtube.com/watch?v=ZUiLrrf2qVw&t=1260s) | Which code owns the value while you type? | Let the browser hold a draft and read it on submit. |
| [Part 1 · user model](https://www.youtube.com/watch?v=ZUiLrrf2qVw&t=2400s) | How does a saved link belong to a person? | Put a single owner ID on the bookmark. |
| [Part 1 · authorization](https://www.youtube.com/watch?v=ZUiLrrf2qVw&t=14160s) | A missing header breaks the round trip. | Put the header in one request function. |
| [Part 2 · editing a row](https://www.youtube.com/watch?v=_9FZiXKZTqA&t=3480s) | Where should editing state live? | Give each keyed Row its own edit mode. A form submit handles Enter. |
| [Part 3 · list refresh](https://www.youtube.com/watch?v=GeHE_Wv8ml4&t=2880s) | How does the list learn that a write finished? | Read the shelf again after each successful write. |
| [Part 3 · logout](https://www.youtube.com/watch?v=GeHE_Wv8ml4&t=3120s) | What should disappear when you leave? | Clear the token and list, then return to the form. |

The original [Bookmarks lesson](https://blog.bigpoppacode.io/bookmarks-mern/) used React, Express, Mongoose and Sass modules. Here Wardell takes care of routing, authentication and storage. Kofu renders HTML on the server and attaches interactions in the browser. We keep the six HTTP actions and add an independent deployment exercise.

## 01 / Prove the API

### 01.1 / Start with one known good request

**Terminal A. Choose one starting path.** If you already have a clone, open a fresh shell in the folder containing this README and start at the `unset` line of Path A. If a folder name is already taken, use a new one and leave earlier work intact.

**Path A · Clone this starter.** The lockfile pins the packages used for the exercise.

~~~bash
git clone https://github.com/arthurbernierjr/bookmarks-starter.git
cd bookmarks-starter
unset PORT NODE_ENV SECRET MONGO_URI POSTGRES_URI SQLITE_FILE KOFU_ORIGIN KOFU_SESSION_KEY
npm ci --include=optional
npm run check
npm test
code --profile "Code Come Up" .
~~~

**Path B · Generate from scratch.** Skip this block if you chose Path A. This is the path to take if you want to see how Wardell creates the starter from an empty folder.

~~~bash
mkdir "$HOME/bookmarks-take-01" && cd "$HOME/bookmarks-take-01"
unset PORT NODE_ENV SECRET MONGO_URI POSTGRES_URI SQLITE_FILE KOFU_ORIGIN KOFU_SESSION_KEY
npx --yes @codecomeup/wardell@2.0.4 new bookmarks --kofu
cd bookmarks
npm install --save-exact mambascript@2.0.4
npm run check
npm test
code --profile "Code Come Up" .
~~~

**Both paths continue here.** Expect **four passing starter tests**. The `--kofu` option builds the page and API together. There’s one process and one origin. Open the folder containing `package.json`. Keep lines indented with two spaces. In the editor open `app.mamba`, check the language indicator for MambaScript and try **MambaScript: Preview Generated JavaScript**. You should see the compiler’s output. Close the preview without editing it. Type `kfpage` on a blank line in a scratch MambaScript file and press Ctrl+Space. Look for the Kofu page recipe. Discard that scratch file.

~~~bash
export PORT=4317
npm run dev
~~~

Visit **http://127.0.0.1:4317/**. Add a note named *Read this later*. In a second VS Code terminal in the project folder, run the following.

~~~bash
curl -i http://127.0.0.1:4317/api/notes
~~~

Look for HTTP 200, your title and the starter note. Which user owns that second note? Nobody. This is why a working starter is still a long way from the product. Stop the watcher with Ctrl+C in A before replacing files.

### 01.2 / Retire the notes example

Run these commands **only in the new project root**. Check that `pwd` ends in `bookmarks-starter` or `bookmarks` if you used the suggested directory name. We’ll put the notes files in a fresh sibling directory so Wardell won’t discover stale tests. Leave the README and screenshots in place. Keep the generated `main.mamba` and `client.mamba`. They already render the shared routes and hydrate them in the browser.

~~~bash
pwd
notes_backup=$(mktemp -d ../notes-original.XXXXXX)
mv models/Note.mamba controllers/notes.mamba routes/api.mamba database/seed.mamba tests/notes.spec.mamba tests/pages.spec.mamba "${notes_backup:?}"
npm pkg delete scripts.seed
npm pkg set 'scripts.start=NODE_ENV=production wardell start'
npm pkg set 'scripts.routes=NODE_ENV=development wardell routes'
~~~

The last two commands put production mode inside `npm start` and let route inspection use disposable settings. From here on, every file path starts at the new project root. Each code block supplies a whole file unless the instruction explicitly says **insert**. Save each one.

### 01.3 / Give a bookmark an owner

Think of Jo saving an article called “Read this on Friday.” Sam might save the same URL under “Tuesday’s homework.” The URL can’t be our unique key. Each saved copy needs its own identity and its own owner.

**Create** `models/User.mamba`.

~~~mamba
grab {Account} from '@codecomeup/wardell'

blueprint User inheritsFrom Account
  @text 'name', trim: yes, min: 1, max: 80
  @email 'email', normalize: yes, unique: yes
  @password 'password'

share User
~~~

**Create** `models/Bookmark.mamba`.

~~~mamba
grab {Model} from '@codecomeup/wardell'

blueprint Bookmark inheritsFrom Model
  @text 'owner'
  @text 'title'
  @text 'link'
  @timestamps()

share Bookmark
~~~

Read `@password` as a declaration on the account blueprint. Registration hashes a password. The bookmarks controller will never need to touch it. Wardell supplies the record ID. A bookmark has one owner and we query that field instead of maintaining a second array on the user. [Blueprints](https://mambascript.org/docs/basics/blueprints/) · [Wardell models](https://wardell.codecomeup.com/models.html)

### 01.4 / Separate registration from login

**Create** `controllers/users.mamba`.

~~~mamba
grab {input, reply} from '@codecomeup/wardell'
grab User from '../models/User.mamba'

registration = input.object
  name: input.text trim: yes, min: 1, max: 80
  email: input.email normalize: yes
  password: input.password min: 12, maxBytes: 72

credentials = input.object
  email: input.email normalize: yes
  password: input.password forLogin: yes, maxBytes: 72

signup = (ctx) ->
  attempt
    user = waitForIt User.register ctx.body registration
    ctx.auth.issue user: user
  onFail issue
    panic issue unless User.duplicate issue, 'email'
    reply 409, msg: 'That email is already registered.'

login = (ctx) ->
  user = waitForIt User.authenticate ctx.body credentials
  unless user then reply 401, msg: 'Check your email and password.'
  otherwise ctx.auth.issue user: user

share {signup, login}
~~~

Read the two input definitions out loud. Signup needs a name. Login doesn’t. The database enforces unique normalized emails even if two signups arrive at once. A failed login gets one response whether the email or password was wrong. The successful response is a signed token encoded as a JSON string. We’ll hold that string in the browser and send it on later requests. [Account authentication](https://wardell.codecomeup.com/auth.html)

### 01.5 / Make the server decide who owns a link

**Create** `controllers/bookmarks.mamba`. Start with the input fields. Pause after `card`. Predict which three properties the browser will receive. Then finish the file.

~~~mamba
grab {input, reply} from '@codecomeup/wardell'
grab Bookmark from '../models/Bookmark.mamba'

titleField = input.text trim: yes, min: 1, max: 100
newLink = input.object
  title: titleField
  link: input.text trim: yes, min: 1, max: 2048
renameFields = input.object title: titleField

card = (item) -> id: item._id, title: item.title, link: item.link

safeLink = (value :: String) ->
  attempt
    url = make URL value
    return nothing unless url.protocol in ['https:', 'http:']
    return nothing if url.username or url.password
    url.href
  onFail
    nothing

list = (ctx) ->
  rows = waitForIt Bookmark.where({owner: ctx.user._id}).ascending 'title'
  _.map rows, card

create = (ctx) ->
  {title, link} = ctx.body newLink
  address = safeLink link
  unless address
    return reply 400, msg: 'Enter an HTTP or HTTPS address.'
  saved = waitForIt Bookmark.create owner: ctx.user._id, title: title, link: address
  reply 201, card saved

# A valid ID is only half of the lookup. The signed-in account supplies the other half.
owned = (ctx) ->
  id = ctx.param 'id', input.objectId()
  Bookmark.findOne {_id: id, owner: ctx.user._id}

rename = (ctx) ->
  {title} = ctx.body renameFields
  item = waitForIt owned ctx
  unless item
    return reply 404, msg: 'Bookmark not found.'
  updated = waitForIt Bookmark.update item._id, {title}
  card updated

remove = (ctx) ->
  item = waitForIt owned ctx
  unless item
    return reply 404, msg: 'Bookmark not found.'
  waitForIt Bookmark.delete item._id
  removed: item._id

share {list, create, rename, remove}
~~~

The client supplies title and link. Wardell supplies the signed-in user. The address parser only accepts web URLs without embedded login details. It does not vouch for a site or fetch it. For a rename we accept only the new title. Both edit and delete call `owned`. A well-formed ID belonging to somebody else produces the same 404 as an absent item.

**A small grammar trap.** Keep the indented `unless` blocks. A trailing condition after a bare object argument can apply to its last field. Strict checking caught this in rehearsal. The early return here deliberately stops the write. The last expression supplies the ordinary result. [Conditions](https://mambascript.org/docs/basics/if-unless-otherwise/) · [Queries](https://wardell.codecomeup.com/queries.html) · [Input](https://wardell.codecomeup.com/input.html)

### 01.6 / Draw the line between public and private

**Create** `routes/api.mamba`.

~~~mamba
grab {router} from '@codecomeup/wardell'
grab users from '../controllers/users.mamba'
grab links from '../controllers/bookmarks.mamba'

api = router '/api'
api.post '/users', users.signup
api.post '/users/login', users.login
api.authenticated ->
  api.get '/users/bookmarks', links.list
  api.post '/bookmarks', links.create
  api.put '/bookmarks/:id', links.rename
  api.delete '/bookmarks/:id', links.remove

share api
~~~

**Replace** `app.mamba`. This first version runs the API. We’ll connect the page once its components are ready.

~~~mamba
grab {application, env} from '@codecomeup/wardell'
grab {configured, memory} from '@codecomeup/wardell/data'
grab {bearer} from '@codecomeup/wardell/auth'
grab User from './models/User.mamba'
grab Bookmark from './models/Bookmark.mamba'
grab api from './routes/api.mamba'

createApp = (settings = process.env) ->
  production = settings.NODE_ENV is 'production'
  process.loadEnvFile '.env' if production
  config = env settings
  store = configured config
  if production and not store
    panic make Error 'Choose a persistent database before starting.'

  auth = bearer
    account: User
    key: config.secretOrTemporary 'SECRET'
    lifetime: '1h'
    subject: 'user._id'
    fields: ['_id', 'name']

  app = application
    port: config.port 'PORT', 3000
    database: store orElse memory()
    models: [User, Bookmark]
    auth: auth
    authThrottle: ['/api/users', '/api/users/login']
    validationStatus: 400

  app.mount api
  app

share createApp
~~~

**In A** run these before opening the browser.

~~~bash
npm run check
npm run routes
~~~

You should see six explicit routes. Only the first two say `no auth group`. The remaining four must say `authenticated`. If the labels differ, check the indentation under `api.authenticated`.

| Action | Method and path | Evidence |
|---|---|---|
| Register | POST /api/users | 200, token |
| Sign in | POST /api/users/login | 200, token |
| List mine | GET /api/users/bookmarks | 200, array |
| Save | POST /api/bookmarks | 201, one card |
| Rename | PUT /api/bookmarks/:id | 200, changed title |
| Remove | DELETE /api/bookmarks/:id | 200, removed ID |

### 01.7 / See whether Sam can change Jo’s bookmark

**Create** `tests/bookmarks.spec.mamba`. This file replaces the manual Postman sequence. It makes real HTTP requests with generated passwords, so nobody has to show a bearer token on camera.

~~~mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {randomUUID} from 'node:crypto'
grab {client} from '@codecomeup/wardell/testing'
grab createApp from '../app.mamba'

test 'two readers, one private bookmark', (t) ->
  guest = waitForIt client createApp NODE_ENV: 'test'
  t.after -> guest.close()
  shelf = '/api/users/bookmarks'
  root = '/api/bookmarks'
  waitForIt guest.get(shelf).expect 401

  email = 'jo@example.org'
  password = randomUUID()
  jo = {name: 'Jo', email, password}
  token = waitForIt guest.post('/api/users', jo).expect 200
  waitForIt guest.post('/api/users', jo).expect 409
  wrong = {email, password: randomUUID()}
  waitForIt guest.post('/api/users/login', wrong).expect 401
  reader = guest.bearer token
  waitForIt reader.post(root, {title: "  ", link: "https://example.org/"}).expect 400
  waitForIt reader.post(root, {title: "Test", link: "https://example.org/", owner: "someone"}).expect 400
  bad = {title: 'Bad', link: 'file:///demo'}
  waitForIt reader.post(root, bad).expect 400
  data = {title: 'Docs', link: 'https://example.org/'}
  saved = waitForIt reader.post(root, data).expect 201
  path = "#{root}/#{saved.id}"

  sam = {name: 'Sam', email: 'sam@example.org', password: randomUUID()}
  other = guest.bearer waitForIt guest.post('/api/users', sam).expect 200
  assert.deepEqual (waitForIt other.get(shelf).expect 200), []
  waitForIt other.put(path, {title: 'Mine'}).expect 404
  waitForIt other.delete(path).expect 404

  again = waitForIt guest.post('/api/users/login', {email, password}).expect 200
  returning = guest.bearer again
  assert.deepEqual (waitForIt returning.get(shelf).expect 200), [saved]
  changed = waitForIt returning.put(path, {title: 'Reference'}).expect 200
  assert.equal changed.title, 'Reference'
  waitForIt returning.delete(path).expect 200
  assert.deepEqual (waitForIt returning.get(shelf).expect 200), []
~~~

~~~bash
npm test
~~~

Expect **one passing test**. The starter’s pretest still builds its page bundle, but the app hasn’t mounted that page yet. The test gets an isolated database. You won’t see Jo when you launch development. If you see four starter tests, go back to 01.2.

**Practice.** Change just the expected result for Sam’s delete from 404 to 200. Run again. Explain why you *want* that expectation to fail. Restore 404 and run again before moving on. [Wardell test client](https://wardell.codecomeup.com/testing.html)

**Stop point 1** • Can you show why Sam’s request fails even when he knows Jo’s actual bookmark ID? If you can, you have a working API and a meaningful test of it.

## 02 / Give each screen a job

### 02.1 / Decide who remembers what

Jo types “First lesson” into the third row. When she hits Enter, that bookmark jumps to the top. What should move with it? The bookmark’s identity. What should stay behind? The position it used to occupy.

~~~text
Home    keeps the signed-in reader’s list and reports request errors
 ├─ Access    collects signup or login fields
 └─ Shelf     collects a new URL and shows the list
     └─ Row    owns one bookmark’s editing mode

Submit → Home.run → request → Wardell → database
               ↑                         │
               └──── read my list again ──┘
~~~

Keep the watcher stopped while changing imports. Build from the leaves inward so every import has a file to read. **Replace** the contents of `app/style.css` with the following small starting rule for now.

~~~css
body { font: 1rem/1.6 system-ui, sans-serif; margin: 2rem; }
~~~

### 02.2 / Write the HTTP request once

**Create** `app/api.mamba`. This file lives in the browser. It has no imports from the database or the server.

~~~mamba
# No token is needed for signup or login. Only send it to our own API.
request = (method, path, data = nothing, token = '') ->
  headers = {}
  headers.Authorization = "Bearer #{token}" if token
  options = {method, headers}
  if data
    headers['Content-Type'] = 'application/json'
    options.body = JSON.stringify data

  response = waitForIt fetch "/api#{path}", options
  unless response.ok
    message = consider response.status
      when 400 then 'Check the fields. Use a full http:// or https:// link.'
      when 401 then if token then 'Please sign in again.' otherwise 'Check your email and password.'
      when 404 then 'This bookmark is gone. Refresh your shelf.'
      when 409 then 'That email is taken. Try signing in.'
      when 429 then 'Too many attempts. Wait a bit and try again.'
      otherwise 'The server could not finish that request.'
    issue = make Error message
    issue.status = response.status
    panic issue
  response.json()

share {request}
~~~

Follow a request. The browser asks for `/users/bookmarks`. The helper prefixes `/api`, supplies the bearer header and returns the JSON. A 401 is an HTTP response, so check `response.ok` yourself. A network interruption can happen after the server writes. Refresh before retrying a save. [Waiting on a promise](https://mambascript.org/docs/basics/waitforit/) · [Handling failure](https://mambascript.org/docs/basics/attempt-onfail/)

### 02.3 / Collect the right fields

**Create** `app/Access.mamba`.

~~~mamba
grab {Komponent} from '@codecomeup/kofu/core'
grab {section, h1, p, form, label, input, button} from '@codecomeup/kofu/view'

blueprint Access inheritsFrom Komponent
  state: -> {joining: yes}
  switchMode: => @setState {joining: not @state.joining}

  submit: (event) =>
    event.preventDefault()
    data = Object.fromEntries make FormData event.target
    @props.enter data, @state.joining

  present: ->
    joining = @state.joining
    section '.access', =>
      h1 'Save the good stuff.'
      p 'Keep the links you want to come back to.'
      form {onsubmit: @submit}, =>
        if joining
          label {for: 'name'}, 'Name'
          input {id: 'name', name: 'name', required: yes, maxlength: 80}
        label {for: 'email'}, 'Email'
        input {id: 'email', name: 'email', type: 'email', required: yes}
        label {for: 'password'}, 'Password'
        mode = if joining then 'new-password' otherwise 'current-password'
        input {id: 'password', name: 'password', type: 'password', autocomplete: mode, minlength: 12, required: yes}
        p '.hint', 'Use 12 or more characters, up to 72 bytes.'
        button {disabled: @props.busy}, if joining then 'Create account' otherwise 'Sign in'
      button '.quiet', {onclick: @switchMode, disabled: @props.busy}, if joining then 'Already registered? Sign in' otherwise 'Create a new account'

share {Access}
~~~

The form keeps the characters while you type. The component only needs to remember whether it’s showing signup. The login request has no name field because that input leaves the page. Each submitted field needs a `name`; an `id` alone doesn’t put it in FormData.

**Watch this one live.** For a submit event in this version of Kofu, `event.target` is the form. The delegated listener’s `currentTarget` can be the root. Passing that root to FormData broke the first rehearsal. Keep the braces around the small inline state object, too. They disambiguate its boundary from the next method. [Read a form on submit in Kofu](https://kofu.codecomeup.com/docs/events/#submit)

### 02.4 / Make the title editable and the URL visitable

**Create** `app/Row.mamba`.

~~~mamba
grab {Komponent} from '@codecomeup/kofu/core'
grab {li, a, form, button, input, label} from '@codecomeup/kofu/view'

blueprint Row inheritsFrom Komponent
  state: -> {editing: no}
  edit: => @setState {editing: yes}
  cancel: => @setState {editing: no}
  drop: => @props.write 'DELETE', "/bookmarks/#{@props.item.id}"

  save: (event) =>
    event.preventDefault()
    title = event.target.elements.namedItem('title').value
    ok = waitForIt @props.write 'PUT', "/bookmarks/#{@props.item.id}", {title}
    @cancel() if ok

  present: ->
    {item, busy} = @props
    li '.row', =>
      if @state.editing
        form '.edit', {onsubmit: @save}, =>
          field = "title-#{item.id}"
          label {for: field}, 'New title'
          input {id: field, name: 'title', value: item.title, maxlength: 100, required: yes}
          button {disabled: busy}, 'Save'
          button '.quiet', {type: 'button', onclick: @cancel, disabled: busy}, 'Cancel'
      otherwise
        button '.title', {onclick: @edit, disabled: busy}, item.title
        a {href: item.link, target: '_blank', rel: 'noopener noreferrer'}, item.link
        button '.quiet', {onclick: @drop, disabled: busy}, 'Delete'

share {Row}
~~~

A button changes the row. An anchor takes you somewhere. Keeping them distinct lets a keyboard user choose the same actions. Enter submits the rename form through the same handler as Save. Cancel has an explicit type so it can leave edit mode without submitting. `@cancel()` runs after success. [Components](https://kofu.codecomeup.com/docs/components/)

### 02.5 / Make a shelf out of rows

**Create** `app/Shelf.mamba`.

~~~mamba
grab {Komponent} from '@codecomeup/kofu/core'
grab {section, h1, p, form, label, input, button, ul, komponent} from '@codecomeup/kofu/view'
grab {Row} from './Row'

blueprint Shelf inheritsFrom Komponent
  add: (event) =>
    event.preventDefault()
    node = event.target
    data = Object.fromEntries make FormData node
    ok = waitForIt @props.write 'POST', '/bookmarks', data
    node.reset() if ok

  present: ->
    {items, busy, write} = @props
    section '.shelf', =>
      button '.quiet', {onclick: @props.exit, disabled: busy}, 'Sign out'
      h1 'Your bookmarks'
      form '.add', {onsubmit: @add}, =>
        label {for: 'title'}, 'Title'
        input {id: 'title', name: 'title', required: yes, maxlength: 100}
        label {for: 'link'}, 'Link'
        input {id: 'link', name: 'link', type: 'url', required: yes, maxlength: 2048}
        button {disabled: busy}, 'Save link'
      if items.length
        p '.hint', 'Select a title to rename it. Select the address to open it.'
        ul ->
          forEvery item in items
            komponent Row, {key: item.id, item, busy, write}
      otherwise
        p 'Your shelf is empty. Save your first link above.'

share {Shelf}
~~~

Here `key: item.id` gives Kofu a stable identity when a new name changes the sort order. Picture using the title instead. Two saved articles can have the same title, and a rename would change the key. A position has the same problem when rows change places. [Loops](https://mambascript.org/docs/basics/forevery/)

### 02.6 / Keep one source for the signed-in list

**Replace** `app/Home.mamba`.

~~~mamba
grab {Komponent} from '@codecomeup/kofu/core'
grab {main, p, komponent} from '@codecomeup/kofu/view'
grab {Access} from './Access'
grab {Shelf} from './Shelf'
grab {request} from './api'

blueprint Home inheritsFrom Komponent
  state: -> {items: [], signedIn: no, busy: no, message: ''}

  # Only the browser has tab storage. Never put a token in the page HTML.
  komponentDidMount: ->
    @token = sessionStorage.getItem 'shelf-token'
    @run() if @token

  exit: =>
    @token = ''
    sessionStorage.removeItem 'shelf-token'
    @setState {items: [], signedIn: no, message: ''}

  enter: (data, joining) =>
    path = if joining then '/users' otherwise '/users/login'
    @run 'POST', path, data

  # Every successful change ends with the same owner-filtered read.
  run: (method, path, data) =>
    return no if @state.busy
    @setState {busy: yes, message: ''}
    attempt
      if method
        result = waitForIt request method, path, data, @token
        unless @token
          @token = result
          sessionStorage.setItem 'shelf-token', @token
      items = waitForIt request 'GET', '/users/bookmarks', nothing, @token
      @setState {items, signedIn: yes}
      yes
    onFail issue
      @exit() if issue.status is 401 or not @state.signedIn
      message = if issue.status then issue.message otherwise 'Refresh to check whether the change was saved.'
      @setState {message}
      no
    regardless
      @setState busy: no

  present: ->
    busy = @state.busy
    items = @state.items
    main =>
      p '.brand', 'BOOKMARKS   /   CODE COME UP'
      p {role: "alert"}, @state.message
      if @state.signedIn
        komponent Shelf, {items, busy, write: @run, exit: @exit}
      otherwise
        komponent Access, {busy, enter: @enter}

share {Home}
~~~

On the first visit the server can render the public form. Once Kofu attaches in the browser, the mount hook can read the tab’s storage. On a fresh signup the server returns a token. Home sends it back on the list request. A successful rename uses that same list request, so you see the ordering the server actually chose.

The original series saved a token in local storage. Here [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) limits ordinary persistence to the tab’s session. A reload keeps it. Sign out removes this tab’s copy. A copied token can still work until its one-hour expiry. Keep the recording on test data. Don’t display network authorization headers, passwords or browser storage on camera.

**Replace** `app/routes.mamba`. The public page doesn’t need a loader that returns private data.

~~~mamba
grab {route} from '@codecomeup/kofu/router'
grab {Home} from './Home'

routes = [route '/', Home]
share {routes}
~~~

**Insert one line** in `app.mamba`, directly below `app.mount api` and above the final indented `app`. Use the same two spaces as its neighbors.

~~~mamba
  app.kofu()
~~~

Keep `share createApp` at the left edge. Leave `main.mamba` and `client.mamba` as generated. The starter’s comments about a public notes list are now historical. Wardell still handles the API. Kofu renders the initial form and attaches the event handlers. [Wardell and Kofu](https://wardell.codecomeup.com/kofu.html) · [Hydration](https://kofu.codecomeup.com/docs/hydration/)

### 02.7 / Catch the error the API test can’t see

**Create** `tests/page.spec.mamba`.

~~~mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {client} from '@codecomeup/wardell/testing'
grab createApp from '../app.mamba'

test 'the public page shows signup and keeps private files out', (t) ->
  http = waitForIt client createApp NODE_ENV: 'test'
  t.after -> http.close()
  html = waitForIt http.get('/').expect 200
  assert.match html, /Save the good stuff/
  assert.doesNotMatch html, /Your bookmarks/
  waitForIt http.get('/client.js').expect 200
  waitForIt http.get('/client.css').expect 200
  waitForIt http.get('/.env').expect 404
  waitForIt http.get('/api/notes').expect 404
~~~

~~~bash
npm run check
npm test
~~~

Expect **16 checked files** and **two passing tests**. A working API alone could let a broken page slip through. The second test now asks for real HTML and public assets. It also checks that a request for the environment file can’t read it.

### 02.8 / Choose exactly one development database

**Terminal A.** The recommended path for a no-setup take is SQLite. Node may print an experimental SQLite warning. Look for the listening message after startup.

~~~bash
unset MONGO_URI POSTGRES_URI
export SQLITE_FILE="$PWD/shelf.sqlite"
export PORT=4317
npm run dev
~~~

**MongoDB alternative for the original stack.** Use this block *instead* if you already have MongoDB running locally on its standard port. This command selects a database. It doesn’t install a database server.

~~~bash
unset SQLITE_FILE POSTGRES_URI
export MONGO_URI='mongodb://127.0.0.1:27017/bookmarks_take01'
export PORT=4317
npm run dev
~~~

For a managed MongoDB deployment use a dedicated database, a restricted database user and a URI that includes the database name. Enter it privately before recording. See [Wardell MongoDB](https://wardell.codecomeup.com/mongo.html). Changing adapters selects different data. It won’t migrate Jo’s account.

Open [the app](http://127.0.0.1:4317/) in a normal browser tab. In B run the checks below. Expect a ready response, then 401 because curl hasn’t signed in.

~~~bash
curl -i http://127.0.0.1:4317/_wardell/ready
curl -i http://127.0.0.1:4317/api/users/bookmarks
~~~

### 02.9 / Do the whole thing before styling it

1. Create **Jo** with `jo@example.org` and a new disposable password. Use 12 or more ASCII characters, at most 72. Start with an empty shelf.
2. Save **Kofu** with `https://kofu.codecomeup.com/`. Then save **Read later** with `https://example.org/`. The form should clear after each successful request.
3. Select **Read later**, type **First lesson**, and press Enter. The row moves above Kofu. Open its URL in a new tab. Return to the original tab and reload.
4. Open a private window. Register **Sam** with `sam@example.org` and a different temporary password. Sam’s shelf is empty. Have Sam save a link under **Kofu**. Return to Jo’s tab and delete her Kofu row. Sam’s Kofu bookmark should survive a refresh.
5. Sign Jo out. Try a wrong password and read the error. Sign in with the correct one. You should see **First lesson**. Stop A with Ctrl+C and start `npm run dev` again in that same shell. Refresh. A disposable development key can invalidate the old session. Sign back in and confirm the title survived.

**Stop point 2** • Explain how you can lose a login while keeping a bookmark. Which values belong to the browser, which to the server process and which to the database?

## 03 / Make the next action obvious

### 03.1 / Style the decisions

A reader has two reasons to touch a saved link. They might want to fix its name, or they might want to read it. Give those actions different visual cues. A gold title edits, an underlined address opens, and a visible focus ring shows where Enter will act. The original series used SCSS modules. Here the starter imports one CSS file and each component has a named selector. No Sass toolchain is required.

**Replace** `app/style.css`.

~~~css
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #101014;
  color: #fff9ec;
  font: 1.05rem/1.5 system-ui, sans-serif;
}
main { width: min(90%, 48rem); margin: 6vh auto; }
.brand { color: #ffda78; letter-spacing: .14em; font: bold .85rem monospace; }
.access { max-width: 30rem; margin: 3rem auto; }
h1 { font-size: clamp(2rem, 7vw, 4rem); line-height: 1.04; margin: .45em 0; }
form, .row { display: grid; gap: .65rem; }
form { background: #1d1d24; padding: 1.3rem; border-radius: 1rem; }
input, button { font: inherit; padding: .7rem 1rem; border-radius: .5rem; }
input { width: 100%; min-width: 0; background: #101014; color: inherit; border: 1px solid #95929a; }
button { cursor: pointer; font-weight: 700; border: 0; background: #ffda78; color: #101014; }
button:disabled { opacity: .65; cursor: wait; }
:focus-visible { outline: 3px solid #85e7ff; outline-offset: 3px; }
.quiet, .title { background: none; color: #ffda78; padding-left: 0; text-align: left; }
.hint { color: #c8c5cf; font-size: .94rem; }
[role=alert] { color: #ffbfa8; }
ul { padding: 0; }
.row { border-top: 1px solid #484852; padding: 1rem 0; }
.row > * { min-width: 0; overflow-wrap: anywhere; }
.row a { color: #97dfff; }
@media (min-width: 42rem) {
  .row { grid-template-columns: 2fr 3fr auto; align-items: center; }
  .edit { grid-column: 1 / -1; }
}
~~~

Save, wait for the watcher to finish, reload and sign back in if necessary. If you stopped A, use the database block you chose in 02.8.

### 03.2 / Match the pictures

The screenshots show successive points in the same flow. To reproduce the first two rows after 02.9, sign in as a fresh test reader and repeat the two saves. Use keyboard Tab between fields. The first picture shows the form before anyone signs in.

![Signup screen with name, email and password](images/welcome.png)

**Before Enter.** Click the title *Read later*, select its contents and type *First lesson*. The URL stays unchanged.

![Inline rename with First lesson typed and focus still in the title field](images/edit.png)

**After Enter.** Narrow the browser to 375 pixels. The renamed bookmark moved to the top. The two actions stack and the page fits without sideways scrolling.

![Mobile shelf after the rename and reorder](images/phone.png)

**Practice.** Add a long URL with no spaces. Temporarily turn off `overflow-wrap: anywhere` in the browser inspector. Which child breaks the row first? Restore it. Tab to a title, activate it, then choose Cancel. The old name must survive.

### 03.3 / Freeze a working build

Stop A. In the project root run these in order.

~~~bash
npm run routes
npm run check
npm test
npm run build
~~~

**Stop point 3** • Six API routes, 16 checked files, two passing tests, a completed Kofu bundle and a successful browser walkthrough. If the checks pass but a button does nothing, keep that recording. The browser test is part of the assignment.

## 04 / Put the same app on a server

### 04.1 / Rehearse production at your desk

The difference you’re about to demonstrate is state. Your app files can be recreated from a build. Your readers’ links and the keys that establish identity need to survive it.

**Terminal A, project root, Bash.** Use this block once. It makes a separate SQLite database for the local production rehearsal. The generated keys go into the ignored `.env` file. Keep that file closed on camera. The server reads it only in production. Earlier exports can take precedence, which is why we clear them.

~~~bash
unset PORT NODE_ENV SECRET MONGO_URI POSTGRES_URI SQLITE_FILE KOFU_ORIGIN KOFU_SESSION_KEY
(
  set -eC
  umask 077
  token_secret=$(openssl rand -hex 32) || exit 1
  session_key=$(openssl rand -hex 32) || exit 1
  {
    echo 'PORT=4318'
    echo 'KOFU_ORIGIN=http://127.0.0.1:4318'
    echo "SQLITE_FILE=$PWD/rehearsal.sqlite"
    printf 'SECRET=%s\n' "$token_secret"
    printf 'KOFU_SESSION_KEY=%s\n' "$session_key"
  } > .env
) && npm start
~~~

If OpenSSL fails, the block stops before writing the file or starting the app. An existing `.env` triggers a refusal to overwrite it. If that happens, stop and check privately whether it already belongs to this exercise. On subsequent starts, run only `npm start` to reuse that file. `SECRET` signs the Wardell bearer token. Kofu uses a different key. See [Node’s environment file loader](https://nodejs.org/api/process.html#processloadenvfilepath).

**Terminal B.** Test the process.

~~~bash
curl -fsS http://127.0.0.1:4318/_wardell/ready
curl -fsS http://127.0.0.1:4318/ | grep -o 'Save the good stuff.'
~~~

Expect `{"ready":true}` and the headline. Open [the local production app](http://127.0.0.1:4318/). Register a fresh demo account, save a link and stop A with Ctrl+C. In A run `npm start` again. Reload the same tab within the hour. Your shelf should still be there. Sign out, sign back in and check again. Stop A.

If you’re recording without a VM, mark this as **local production only**. A public launch needs the remaining steps. The rest of the chapter assumes an Ubuntu or Debian VM with the tools in 00.2, Bash, NGINX sites-enabled and one spare hostname.

### 04.2 / Send source and the lockfile

**Local terminal A.** Stay at the project root. Send only these files. A private demo should never depend on a local checkout of the compiler, your database or your development keys. `tar` uses a list of paths here so you don’t have to remember which secrets to exclude.

~~~bash
tar -czf ../bookmarks-take01.tgz package.json package-lock.json app.mamba main.mamba client.mamba app controllers models routes tests
tar -tzf ../bookmarks-take01.tgz
~~~

Read the names. Stop if you see credentials, a database, your original notes files, `node_modules` or `.wardell`. Use a prepared SSH alias or your own SSH destination at the prompt. Keep host details out of the recording.

~~~bash
read -r -p 'SSH destination: ' DEST
scp ../bookmarks-take01.tgz "$DEST:bookmarks-take01.tgz"
ssh "$DEST"
~~~

### 04.3 / Build a clean copy on the VM

**VM shell.** Use the same user who runs this app’s PM2 processes. Check availability first. The last two commands should show neither an existing 4318 listener nor a process called `4318-ccu-bookmarks`. Don’t replace an existing app.

~~~bash
node -v
npm -v
pm2 --version
nginx -v
certbot --version
ss -ltn 'sport = :4318'
pm2 list
~~~

Create a new release directory and a separate private location for persistent data. Stop if the new release directory already exists. Use a new take number for another rehearsal.

~~~bash
mkdir -p "$HOME/bookmarks-lab/data"
chmod 700 "$HOME/bookmarks-lab/data"
mkdir "$HOME/bookmarks-lab/take01" && cd "$HOME/bookmarks-lab/take01"
tar -xzf "$HOME/bookmarks-take01.tgz"
npm ci --include=optional
npm run check
npm test
npm run build
~~~

The lockfile should reproduce the app on the VM. The last line builds the Kofu client and server again. Two tests should pass before you proceed.

### 04.4 / Pick the public address and database

**VM, still in take01.** At the prompt enter only the hostname you own. No scheme, port or trailing slash. `bookmarks.example.org` in the sample is a reserved illustration. DNS must point to this VM before Certbot runs. Remove a stale AAAA record only if you control it and have confirmed IPv6 isn’t served.

~~~bash
read -r -p 'Public hostname: ' DOMAIN
getent ahosts "$DOMAIN"
unset PORT NODE_ENV SECRET MONGO_URI POSTGRES_URI SQLITE_FILE KOFU_ORIGIN KOFU_SESSION_KEY
~~~

**Choose one database line.** For a single-process SQLite deployment run the following command.

~~~bash
DB_SETTING="SQLITE_FILE=$HOME/bookmarks-lab/data/shelf.sqlite"
~~~

**Or** to keep MongoDB in the full stack, paste a dedicated database URI into this hidden prompt off camera. Use a URI with a database name, without surrounding quotes. For an external service allow access from this VM using the provider’s controls. Never expose a database listener to the public for the lesson.

~~~bash
read -rs -p 'Private MongoDB URI: ' BOOKMARKS_URI
printf '\n'
DB_SETTING="MONGO_URI=$BOOKMARKS_URI"
unset BOOKMARKS_URI
~~~

Now run this common block **once**. Open a clean shell and repeat 04.4 if you lose the variables before writing the file. Keep this file private and preserve it for subsequent restarts. Don’t print it in the recording.

~~~bash
(
  set -eC
  umask 077
  token_secret=$(openssl rand -hex 32) || exit 1
  session_key=$(openssl rand -hex 32) || exit 1
  {
    echo 'PORT=4318'
    printf 'KOFU_ORIGIN=https://%s\n' "${DOMAIN:?missing hostname}"
    printf '%s\n' "${DB_SETTING:?choose one database}"
    printf 'SECRET=%s\n' "$token_secret"
    printf 'KOFU_SESSION_KEY=%s\n' "$session_key"
  } > .env
) && unset DB_SETTING
~~~

If any line fails, stop before startup. Verify that the file contains five settings without showing their contents. Re-running the previous block cannot overwrite an existing file.

~~~bash
wc -l .env
pm2 start npm --name 4318-ccu-bookmarks -- start
pm2 logs 4318-ccu-bookmarks --lines 12 --nostream
curl -fsS http://127.0.0.1:4318/_wardell/ready
~~~

Allow the app to start before trying curl again. You want `Wardell listening at http://127.0.0.1:4318` and `{"ready":true}`. [PM2 basics](https://pm2.keymetrics.io/docs/usage/quick-start/). Keep this process on loopback. The public request goes through NGINX.

### 04.5 / Give the demo its own NGINX site

**VM.** Confirm the chosen hostname is unused in your current NGINX configuration. If the following search finds a server for that hostname, stop and review it. Leave your other sites alone.

~~~bash
sudo nginx -T 2>&1 | grep -F -- "${DOMAIN:?missing hostname}"
~~~

Create a **new** file only. Use the following block in the same VM shell. It substitutes your hostname while keeping NGINX’s own dollar variables literal. The `tee` command writes a separate file. Check the filename is unused first.

~~~bash
CONF="/etc/nginx/sites-available/${DOMAIN:?missing hostname}"
test ! -e "$CONF" && sudo tee "$CONF" >/dev/null <<NGINX
server {
    listen 80;
    server_name $DOMAIN;

    location / {
        proxy_pass http://127.0.0.1:4318;
        proxy_http_version 1.1;
        proxy_set_header Host \$host;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header X-Forwarded-For \$remote_addr;
    }
}
NGINX
~~~

Stop if the file already existed. Enable this file, verify syntax, and reload only on success. Keep the VM shell open for Certbot.

~~~bash
sudo ln -s "$CONF" "/etc/nginx/sites-enabled/$DOMAIN"
sudo nginx -t && sudo systemctl reload nginx
curl -fsS "http://$DOMAIN/_wardell/ready"
~~~

The HTTP readiness probe is public and contains no credentials. If it fails, check DNS and the loopback readiness probe separately. Wait for a real public DNS answer. Don’t submit a login over plain HTTP.

~~~bash
sudo certbot --nginx --redirect -d "$DOMAIN"
sudo nginx -t
curl -fsS "https://$DOMAIN/_wardell/ready"
curl -fsS "https://$DOMAIN/" | grep -o 'Save the good stuff.'
~~~

Finish Certbot’s enrollment prompts if this VM hasn’t used it before. The final requests must work without disabling certificate verification. [NGINX proxy settings](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [Certbot for NGINX](https://certbot.eff.org/instructions?os=snap&ws=nginx)

### 04.6 / Prove it from another device

1. On the laptop visit the public HTTPS address and create a fresh demo account. Save `https://example.org/` as **Laptop**. Rename it **Find me on the phone**.
2. Open a private browser on the phone and sign in with that account. Read the title aloud. The phone has neither your laptop’s session storage nor your local database.
3. Keep the phone nearby. In the VM shell restart only this process.

~~~bash
pm2 restart 4318-ccu-bookmarks
pm2 logs 4318-ccu-bookmarks --lines 12 --nostream
curl -fsS "https://$DOMAIN/_wardell/ready"
~~~

Wait for readiness. Refresh the phone. Sign out and in to prove the database holds the account. Delete the row on the phone and refresh the laptop. The shelf should be empty. Now inspect the process list and save only once you’re happy with **all** processes for that PM2 user.

~~~bash
pm2 list
pm2 save
~~~

PM2 save snapshots that user’s process list. A boot service is separate. This exercise doesn’t install one. On a shared machine keep the demonstration under a dedicated account.

**Containment if the demo fails.** For an isolated demo hostname, unlink only the symlink you created in 04.5. Run `sudo nginx -t` before reloading. Stop just `4318-ccu-bookmarks` with `pm2 stop 4318-ccu-bookmarks`. Keep the data directory and private settings intact. Review the process list before saving it again. Never stop all PM2 apps to fix this one.

## 05 / Decide whether the instructions worked

### 05.1 / Where to look when a step fails

| What you saw | First check |
|---|---|
| Wrong editor language or no recipe | Verify the profile, the .mamba suffix and the status bar. Try Ctrl+Space on kfpage. |
| A condition changes the field value | In 01.5 move the guard above the early reply. Check two-space indentation. |
| Missing module, unknown route or a notes test | Compare capitalization and the exact paths in 01.2. Keep the original main and client entries. |
| Page returns 500 while API tests pass | Run the page test. Check the inline state braces in Access and Row and each named export. |
| Form does nothing | Inspect the browser console. Confirm FormData receives event.target, and that each named field is inside its form. |
| 400 or 409 | Try a full HTTPS address, a new demo email and a disposable password of 12–72 ASCII characters. |
| 401 after restart | Sign in again. Development keys rotate. If the account is missing too, check the database selection in the shell that started Wardell. |
| 429 during a class | Pause retries. The demo throttles account requests. A shared reverse proxy can cause many people to share a limit. |
| 502 | Start with the private readiness URL on the VM. Check the PM2 working directory, port, build and private settings. |
| The public address fails but loopback works | Check DNS, NGINX’s server_name and TLS. Changing the application won’t fix a missing DNS record. |

**Scope.** This is a teaching deployment for disposable accounts. It permits signup. Before inviting real users, review registration abuse, session revocation, secure recovery, backups, monitoring, concurrent edits and the trust boundary at the proxy. Don’t store private links during the test. Afterwards take down the demo if you won’t maintain it.

### 05.2 / Keep the rough take

| Mark | Evidence to capture |
|---|---|
| Setup | Both extensions appear and a recipe expands. |
| API | Sam gets a 404 for Jo’s actual ID. |
| Browser | Signup, login, logout, new tab, edit, Cancel, Enter, delete and refresh work. |
| Phone | A title changed on the laptop appears on a separate device. |
| Process | An account and bookmark survive a PM2 restart. |
| Teaching | Every step was possible from this guide, the editor, terminal, browser and linked docs. |

When you get stuck, speak the timestamp and step out loud before you troubleshoot. Try “02.3, submit. I thought the form was going to send an email and password. Nothing happened. I opened the console.” Record whether you found the answer in the guide, docs, an editor message or your own experience. If your experience rescued the lesson, the guide needs that information.

**The final question** • Could a developer who has never seen these tools reproduce the result from this material alone? Keep the first run even if the second one is prettier. A failed first run is the most useful evidence we could ask for.
