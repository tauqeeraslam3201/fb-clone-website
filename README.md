fb-clone-website

A Facebook-style social feed built with plain HTML, CSS and JavaScript, made for beginners. The site uses its own name, friendzone, and is not affiliated with Facebook or Meta.

Features
Create a text post
Like and unlike posts
Comment on posts
Search posts by their text
Layout that adapts to small screens
What you need
A modern web browser
A text editor, such as VS Code
Basic familiarity with HTML tags

No installation, server or build step is needed.

Getting started
Put all the project files in one folder.
Open index.html in your browser.
Edit a file, save it, and refresh the page to see the change.
Project structure
fb-clone-website/
├── index.html   # page structure
├── style.css    # colours and layout
├── script.js    # data and behaviour
└── README.md    # this guide
Tutorial
Lesson 1: Page structure

index.html has a header (logo and search) and a main area with three parts:

Element	Purpose
nav	Menu links (placeholders for now)
section	Post composer and feed
aside	Contact list

The empty <div id="feed"> is filled in by JavaScript.

Lesson 2: Layout

CSS Grid creates the three columns:

css
main {
  display: grid;
  grid-template-columns: 200px minmax(0, 560px) 220px;
}

Below 860px, a media query switches to one column and hides the contacts. Colours are stored as variables in :root, so changing --brand updates the whole theme.

Lesson 3: Data

Each post is an object inside the posts array:

js
{ author: "Ayesha", text: "Hello", likes: 4, liked: false, comments: [] }
Lesson 4: Rendering

render() clears the feed, filters posts by the search text, and builds a card for each one. The helper el() creates elements and sets their textContent, so anything a user types is shown as text and never run as code.

Lesson 5: Events

Posting, liking and commenting follow the same pattern:

The user does something.
The code updates the posts array.
render() redraws the feed.

e.preventDefault() stops a form from reloading the page.

Troubleshooting
Problem	What to check
Page has no styling	style.css is in the same folder as index.html
Feed is empty	script.js is in the same folder; check the browser console (F12)
New posts disappear	This is expected, since data isn't saved yet
Exercises
Easy: Change the brand colour and add a contact.
Easy: Show the time each post was created.
Medium: Add a delete button to your own posts.
Medium: Save posts with localStorage.
Harder: Build a profile page that lists one author's posts.
