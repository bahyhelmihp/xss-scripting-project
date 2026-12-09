# Form XSS Experiment

A deliberately vulnerable **Django** blog, built as the final group project for an **Information Security** course to demonstrate **stored cross-site scripting (XSS)**: what happens when a site displays user input without escaping it.

> ⚠️ **For learning only.** This app is intentionally insecure. Run it locally and never deploy it to a public server.

## The vulnerability

Django escapes HTML in templates by default. This project turns that protection off with the `|safe` filter in `blog/templates/post_detail.html`:

```django
<p class="card-text">{{ post.content | safe }}</p>
...
{{ comment.body | safe }}
```

So anything a user types into a **post** or a **comment** is stored in the database and later rendered as real HTML and JavaScript in every visitor's browser.

### Try it

1. Register an account and log in.
2. Create a new post, or open an existing post and add a comment, containing for example:

   ```html
   <script>alert('XSS')</script>
   ```

3. Open the post. The script runs for anyone who views it.

### The fix

Remove `| safe` so Django escapes the content again. If some HTML must be allowed, sanitize it first with an allow-list library such as [nh3](https://pypi.org/project/nh3/) or [bleach](https://pypi.org/project/bleach/).

## Features

- User registration, login and logout
- Create blog posts (title + content)
- Comment on posts (name, email, body)
- Django admin at `/admin/`

## Run it locally

Tested with Django 2.2 (see `requirements.txt`).

```bash
git clone https://github.com/bahyhelmihp/xss-scripting-project.git
cd xss-scripting-project

python -m venv env
# Windows: env\Scripts\activate.bat
# macOS / Linux:
source env/bin/activate

pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

Then open http://localhost:8000.

## Project structure

| Path | What it is |
|---|---|
| `mki_xss/` | Django project settings and URL routes |
| `blog/models.py` | `Post` and `Comment` models |
| `blog/views.py` | Registration, login, post list, post detail and new post views |
| `blog/templates/` | HTML templates (the vulnerable one is `post_detail.html`) |
