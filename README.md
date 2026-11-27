# Website Movies

A website about movies, written in Romanian. It has a page for each genre (action, comedy, drama, sci-fi), a page on the history of cinema, one on well-known actors, and a page of film trivia.

![Home page](docs/screenshots/home.jpg)

It was one of my first web projects (2023), built with plain HTML, CSS and JavaScript and a small PHP backend.

## Features

- Image sliders and modal popups written in vanilla JavaScript.
- A contact form that saves messages to a MySQL database through PHP.

## Running it

1. Install a local PHP + MySQL stack such as XAMPP.
2. Copy the folder into the server's document root (`htdocs` for XAMPP).
3. Create the database used in `Php/config.php` if you want the contact form to work.
4. Open `http://localhost/website-movies/Acasa.html`.

The static pages also work if you open `Acasa.html` directly. Only the contact form needs PHP.
