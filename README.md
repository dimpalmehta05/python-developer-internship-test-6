# python-developer-internship-test-6
Build a Portfolio Website with Flask Objective: Create a personal portfolio site. Tools :Python, Flask, HTML, CSS Deliverables: Flask project folder
Project atructure
portfolio_flask/
│── app.py
│── templates/
│   ├── base.html
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   └── contact.html
│── static/
│   ├── css/
│   │   └── style.css
│   └── images/
│       └── profile.jpg   (your profile pic here)
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("index.html")

@app.route("/about")
def about():
    return render_template("about.html")

@app.route("/projects")
def projects():
    return render_template("projects.html")

@app.route("/contact")
def contact():
    return render_template("contact.html")

if __name__ == "__main__":
    app.run(debug=True)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
</head>
<body>
    <header>
        <h1>My Portfolio</h1>
        <nav>
            <a href="{{ url_for('home') }}">Home</a>
            <a href="{{ url_for('about') }}">About</a>
            <a href="{{ url_for('projects') }}">Projects</a>
            <a href="{{ url_for('contact') }}">Contact</a>
        </nav>
    </header>
    <main>
        {% block content %}{% endblock %}
    </main>
    <footer>
        <p>© 2025 My Portfolio. All rights reserved.</p>
    </footer>
</body>
</html>
{% extends "base.html" %}
{% block content %}
    <h2>Welcome!</h2>
    <img src="{{ url_for('static', filename='images/profile.jpg') }}" alt="Profile Picture" width="200">
    <p>Hello! I am [Your Name], a passionate developer. Check out my projects and learn more about me.</p>
{% endblock %}
{% extends "base.html" %}
{% block content %}
    <h2>About Me</h2>
    <p>I am a Python/Flask developer with skills in web development, data analysis, and more.</p>
{% endblock %}
body {
    font-family: Arial, sans-serif;
    margin: 0; padding: 0;
    background: #f5f5f5;
    color: #333;
}

header {
    background: #333;
    color: white;
    padding: 15px;
    text-align: center;
}

header h1 {
    margin: 0;
}

nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}

main {
    padding: 20px;
}

footer {
    text-align: center;
    background: #333;
    color: white;
    padding: 10px;
    position: fixed;
    bottom: 0; left: 0;
    width: 100%;
}
pip install flask
python app.py
Open in browser: http://127.0.0.1:5000
