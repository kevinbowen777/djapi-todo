## djapi-todo

 <div align="center">

  [![Status](https://img.shields.io/badge/status-active-success.svg)]()
  [![GitHub Issues](https://img.shields.io/github/issues/kevinbowen777/djapi-todo.svg)](https://github.com/kevinbowen777/djapi-todo/issues)
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)
  [![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kevinbowen777/dfc0375a97efb7ef472743093101db4b/raw/djapi-todo_covbadge.json)](https://kevinbowen777.github.io/djapi-todo/)

</div>

- A basic to-do/task application & API built with Django 6.x & Django REST Framework (DRF) 3.18.x

[Mirror repository](https://gitlab.com/kevinbowen/djapi-todo.git)

### Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Testing](#testing)
- [API URLs](#api-urls)
- [Application Demo](#application-demo)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [Reporting Bugs](#reporting-bugs)

---

### Features

- Application
    - Browseable Web API
    - SwaggerUI & ReDoc API documentation
    - User registration with email verification & social(GitHub) login using [django-allauth](https://pypi.org/project/django-allauth/)
    - [Bootstrap4](https://pypi.org/project/django-bootstrap4/) & [crispy-forms](https://pypi.org/project/django-crispy-forms/) decorations
    - Customizable user profile pages with bio, profile pic, & [country flags](https://pypi.python.org/pypi/django-countries)
    - For additional links to package resources used in this repository, see the [Package Index](docs/package_index.md)
- Dev/testing
    - Basic module testing templates
    - [Coverage](https://pypi.org/project/coverage/) reports in `htmlcov` directory
    - [Debug-toolbar](https://pypi.org/project/django-debug-toolbar/) available. See notes in `config/settings.py` for enabling.
    - Examples of using [Factories](https://pypi.org/project/factory-boy/) & [pytest](https://pypi.org/project/pytest/) fixtures in account app testing
    - [shell_plus](https://django-extensions.readthedocs.io/en/latest/shell_plus.html) with [IPython](https://pypi.org/project/ipython/) via [django-extensions](https://pypi.python.org/pypi/django-extensions/) package
    - [Nox](https://pypi.org/project/nox/) testing sessions for latest Python 3.12, 3.13, 3.14, 3.15
        - [black](https://pypi.org/project/black/) (`nox -s black`)
        - [Sphinx](https://pypi.org/project/Sphinx/) documentaion generation (`nox -s lint`)
        - linting (`nox -s lint`)
            - [ruff](https://pypi.org/project/ruff/)
            - [djlint](https://pypi.org/project/djlint/)
        - [pip-audit](https://pypi.org/project/pip-audit/)(python package vulnerability testing) (`nox -s audit`)
        - [pytest](https://docs.pytest.org/en/latest/) sessions with
           [pytest-cov](https://pypi.org/project/pytest-cov/)
           [pytest-django](https://pypi.org/project/pytest-django/) (`coverage run -m pytest`)
    - `run` command menu

    (adapted from Nick Janetakis' helpful [docker-django-example](https://github.com/nickjj/docker-django-example))

    You can run `./run` to get a list of commands and each command has documentation in the run file itself. This comes in handy to run various Docker commands because sometimes these commands can be a bit long to type.

    *If you get tired of typing `./run` you can always create a shell alias with `alias run=./run` in your `~/.bash_aliases` or equivalent file. Then you'll be able to run `run` instead of `./run`.*

---

### Installation

- `git clone https://github.com/kevinbowen777/djapi-todo.git`
- `cd djapi-todo`
- Local installation
    - `poetry install`
    - `python manage.py migrate`
    - `python manage.py createsuperuser`
    - `python manage.py runserver`
- Docker installation
    - `docker compose up --build`
    - `docker compose exec web python manage.py migrate`
    - `docker compose exec web python manage.py createsuperuser`
     Additional commands:

        - `docker compose exec web python manage.py shell_plus`
         (loads Django shell autoloading project models & classes)
        - `docker run -it django-start-web bash`
         (CLI access to container)

- Browse to <http://127.0.0.1:8000> or <http://127.0.0.1:8000/resources/>
- Pre-commit:
    - To add the hook, run the following command in the poetry shell:
        - `pre-commit install`

---

### Testing

- `docker-compose exec web python manage.py test`
- `coverage run -m pytest`
- Nox (includes sessions for black, lint, typing, audit, tests)
    - testing supported for Python 3.12, 3.13, 3.14, 3.15
    - e.g. `nox`, `nox -rs lint-3.13`, `nox -s tests`
        - `nox`
        - `nox -s docs-3.14`
        - `nox -rs lint-3.12` (Use the 'r' flag to reuse existing session)
        - `nox -s pyright-3.15`
        - `nox -s audit` (will run tests against all Python versions)
        - `nox -s tests`

---

### API URLs

- Log In endpoint:
    <http://127.0.0.1:8000/api/v1/dj-rest-auth/login/>
- Log Out endpoint:
    <http://127.0.0.1:8000/api/v1/dj-rest-auth/logout/>
- Password reset:
    <http://127.0.0.1:8000/api/v1/dj-rest-auth/password/reset>
- Password reset confirmation:
    <http://127.0.0.1:8000/api/v1/dj-rest-auth/password/reset/confirm>
- User registration endpoint:
    <http://127.0.0.1:8000/api/v1/dj-rest-auth/registration/>
- User list:
    <http://127.0.0.1:8000/api/v1/users/>
- User detail:
    <http://127.0.0.1:8000/api/v1/users/1/>
- API schema download:
    <http://127.0.0.1:8000/api/schema/>
- Redoc API browser:
    <http://127.0.0.1:8000/api/schema/redoc/>
- Swagger-UI:
    <http://127.0.0.1:8000/api/schema/swagger-ui/>

---

### Application Demo

A live application demonstration:

TBD

---

### Screenshots

### Home

![Home](images/djapi-todo_home.png)

### Login Page

![Login Page](images/djapi-todo_signin.png)

### Todo API list

![Todo API detail](images/djapi-todo_list.png)

### Profile Page

![Profile Page](images/djapi-todo_profile_page.png)

### Swagger UI Response

![Swagger UI Response](images/djapi-todo_swagger_ui_response.png)

---

### Contributing

You are free to fork this repository and modify as you see fit. See
[CONTRIBUTING](https://github.com/kevinbowen777/djapi-todo/CONTRIBUTING) for details on reporting issues, etc.

---

### Reporting Bugs

   Visit the [Issues page](https://github.com/kevinbowen777/djapi-todo/issues)
      to view currently open bug reports or open a new issue.
