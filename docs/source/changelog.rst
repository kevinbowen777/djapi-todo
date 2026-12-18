.. _`changelog`:

=========
Changelog
=========

``djapi-todo`` issues are filed on `GitHub <https://github.com/kevinbowen777/djapi-todo/issues>`_, and each ticket number here corresponds to a closed GitHub issue.

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_, and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

This project uses `towncrier <https://towncrier.readthedocs.io/>`_ for keeping
the changelog. DO NOT commit any changes to this file.

Backward incompatible (breaking) changes should only be introduced in major versions
with advance notice in the **Deprecations** section of releases.


..
    You should *NOT* be adding new change log entries to this file, this
    file is managed by towncrier. You *may* edit previous change logs to
    fix problems like typo corrections or such.
    To add a new change log entry, please see
    https://pip.pypa.io/en/latest/development/contributing/#news-entries
    but note that in toolbox the "news/" directory is named "changelog/".

.. towncrier release notes start

djapi-todo 0.3.10 (2026-12-18)
==============================

New features
------------

-  (`#603 <https://github.com/kevinbowen777/djapi-todo/issues/603>`_): Upgrade Django to 6.1.4

-  (`#603 <https://github.com/kevinbowen777/djapi-todo/issues/603>`_): Add support for Python 3.15


Security updated
----------------

-  (`#600 <https://github.com/kevinbowen777/djapi-todo/issues/600>`_): Rewrite GitHub actions with zizmor remediation


Contributor-facing changes
--------------------------

-  (`#599 <https://github.com/kevinbowen777/djapi-todo/issues/599>`_): Upgrade BitBucket remote repo URL

djapi-todo 0.3.9 (2026-11-06)
=============================

Security updated
----------------

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update certifi to 2026.10.23

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update pip to 26.3

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update django-allauth to 65.21.1

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update .python-version with 3.14.10, 3.13.18, 3.12.16

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update pillow to 13.0.0

-  (`#662 <https://github.com/kevinbowen777/djapi-todo/issues/662>`_): Update psycopg to 3.3.8

-  (`#662 <https://github.com/kevinbowen777/djapi-todo/issues/662>`_): Update Django to 6.1.3


Improved documentation
----------------------

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Remove legacy license classifier


Contributor-facing changes
--------------------------

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update djlint to 1.49.9

-  (`#597 <https://github.com/kevinbowen777/djapi-todo/issues/597>`_): Update coverage to 7.17.2

-  (`#600 <https://github.com/kevinbowen777/djapi-todo/issues/600>`_): Upgrade BitBucket remote repo URL

djapi-todo 0.3.8 (2026-10-19)
=============================

Security updated
----------------

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update djangorestframework

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update django-allauth to 65.20.0

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update pillow to 13.0.0

-  (`#595 <https://github.com/kevinbowen777/djapi-todo/issues/595>`_): Update Django to 6.1.2


Contributor-facing changes
--------------------------

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update ruff rules & fix reported errors

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update djlint to 1.46.4

-  (`#593 <https://github.com/kevinbowen777/djapi-todo/issues/593>`_): Update testing for Python 3.14.8, 3.13.16, 3.12.15

djapi-todo 0.3.7 (2026-10-05)
=============================

Security updated
----------------

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update django-allauth to 65.19.7


Improved documentation
----------------------

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Link CHANGELOG to Sphinx documentation

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Restructure documentation

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Add CONTRIBUTING document

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Add myst-parser dependency


Contributor-facing changes
--------------------------

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Fix UnorderedObjectListWarning

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Fix FactoryBoy DeprecationWarning messages

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update django-countries to 9.1.0

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update djlint to 1.46.2

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update werkzeug to 3.1.9

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Fix Coverage context warnings

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update factory-boy to 3.3.3

-  (`#543 <https://github.com/kevinbowen777/djapi-todo/issues/543>`_): Update psycopg to 3.3.6

djapi-todo 0.3.6 (2026-09-14)
=============================

Contributor-facing changes
--------------------------

-  (`#581 <https://github.com/kevinbowen777/djapi-todo/issues/581>`_): Initial zizmor remediation. Pin GitHub actions to hashes.

-  (`#584 <https://github.com/kevinbowen777/djapi-todo/issues/584>`_): Update nox to 2026.8.17

-  (`#584 <https://github.com/kevinbowen777/djapi-todo/issues/584>`_): Update testing to Python 3.14.7, 3.13.15, and 3.12.14

-  (`#584 <https://github.com/kevinbowen777/djapi-todo/issues/584>`_): Update django-debug-toolbar to 7.1.1

-  (`#584 <https://github.com/kevinbowen777/djapi-todo/issues/584>`_): Update gunicorn to 26.1.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update django-allauth to 65.19.3

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update django-countries to 9.1.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update psycopg to 3.3.5

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Upgrade gunicorn to 26.2.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Upgrade environs to 15.2.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update towncrier to 26.9.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update django-debug-toolbar to 8.0.0

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Update djlint to 1.46.1

-  (`#590 <https://github.com/kevinbowen777/djapi-todo/issues/590>`_): Replace master with main in static gh action

-  (`#591 <https://github.com/kevinbowen777/djapi-todo/issues/591>`_): Upgrade GitHub actions to latest versions


New features
------------

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Upgrade Django to 6.1.1

-  (`#589 <https://github.com/kevinbowen777/djapi-todo/issues/589>`_): Upgrade djangorestframework to 3.18.1

djapi-todo 0.3.5 (2026-08-24)
=============================

Improved documentation
----------------------

-  (`#558 <https://github.com/kevinbowen777/djapi-todo/issues/558>`_): Add towncrier 25.8.0.


New features
------------

-  (`#583 <https://github.com/kevinbowen777/djapi-todo/issues/583>`_): Upgrade to Django 6.0.8

djapi-todo 0.3.4 (2026-07-31)
=============================

Contributor-facing changes
--------------------------

- : Add Python 3.14 support.

-  (`#576 <https://github.com/kevinbowen777/djapi-todo/issues/576>`_): Update with Python 3.14.6 & 3.13.14.

-  (`#579 <https://github.com/kevinbowen777/djapi-todo/issues/579>`_): Rename default branch to main.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#573 <https://github.com/kevinbowen777/djapi-todo/issues/573>`_): Drop support for Python 3.11.


New features
------------

-  (`#542 <https://github.com/kevinbowen777/djapi-todo/issues/542>`_): Upgrade Django to 6.0.7.

djapi-todo 0.3.3 (2025-05-08)
=============================

Contributor-facing changes
--------------------------

-  (`#477 <https://github.com/kevinbowen777/djapi-todo/issues/477>`_): Upgrade PostgreSQL to 15.11.

-  (`#488 <https://github.com/kevinbowen777/djapi-todo/issues/488>`_): Update Poetry to 2.1.2.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#483 <https://github.com/kevinbowen777/djapi-todo/issues/483>`_): Drop Python 3.10 support.


Improved documentation
----------------------

-  (`#482 <https://github.com/kevinbowen777/djapi-todo/issues/482>`_): Update Sphinx to 8.2.3.


New features
------------

-  (`#426 <https://github.com/kevinbowen777/djapi-todo/issues/426>`_): Upgrade Docker image to Python 3.13

-  (`#487 <https://github.com/kevinbowen777/djapi-todo/issues/487>`_): Upgrade Django Rest Framework to 3.16.0.

-  (`#489 <https://github.com/kevinbowen777/djapi-todo/issues/489>`_): Upgrade Django to 5.2.


Security updated
----------------

-  (`#492 <https://github.com/kevinbowen777/djapi-todo/issues/492>`_): Replace safety package with pip-audit.

djapi-todo 0.3.2 (2025-01-24)
=============================

Contributor-facing changes
--------------------------

-  (`#420 <https://github.com/kevinbowen777/djapi-todo/issues/420>`_): Add support for Python 3.13

-  (`#465 <https://github.com/kevinbowen777/djapi-todo/issues/465>`_): Re-build pyproject for Poetry 2.0.


New features
------------

-  (`#456 <https://github.com/kevinbowen777/djapi-todo/issues/456>`_): Upgrade Django to 5.1.4

djapi-todo 0.3.0 (2023-12-25)
=============================

Contributor-facing changes
--------------------------

-  (`#167 <https://github.com/kevinbowen777/djapi-todo/issues/167>`_): Migrate to non-root Docker user & venv.

-  (`#326 <https://github.com/kevinbowen777/djapi-todo/issues/326>`_): Upgrade Poetry to 1.7.1.

-  (`#337 <https://github.com/kevinbowen777/djapi-todo/issues/337>`_): Update Python to 3.12.1.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#323 <https://github.com/kevinbowen777/djapi-todo/issues/323>`_): Drop support for Python 3.9.


Improved documentation
----------------------

- : Update Sphinx theme to Furo


New features
------------

-  (`#334 <https://github.com/kevinbowen777/djapi-todo/issues/334>`_): Upgrade to Django 5.0.

djapi-todo 0.2.0 (2023-05-16)
=============================

Contributor-facing changes
--------------------------

-  (`#204 <https://github.com/kevinbowen777/djapi-todo/issues/204>`_): Install ruff. Drop flake8-* packages.

djapi-todo 0.1.0 (2023-05-08)
=============================

Contributor-facing changes
--------------------------

- : Add django-debug-toolbar.

- : Implement Swagger-UI API View

- : Migrate from pipenv to Poetry

- : Mirror to GitLab.

-  (`#164 <https://github.com/kevinbowen777/djapi-todo/issues/164>`_): Migrate from SQLite to PostgreSQL

-  (`#176 <https://github.com/kevinbowen777/djapi-todo/issues/176>`_): Add support for Python 3.12.

-  (`#183 <https://github.com/kevinbowen777/djapi-todo/issues/183>`_): Re-write for compatibility with Poetry 1.4.1.

-  (`#187 <https://github.com/kevinbowen777/djapi-todo/issues/187>`_): Upgrade PostgreSQL to 15.2

-  (`#205 <https://github.com/kevinbowen777/djapi-todo/issues/205>`_): Upgrade Django to 4.2.1

-  (`#3 <https://github.com/kevinbowen777/djapi-todo/issues/3>`_): Implement nox for testing


Improved documentation
----------------------

- : Add Sphinx for documentation

djapi-todo 0.0.1 (2022-07-22)
=============================

Contributor-facing changes
--------------------------

- : Add support for Python 3.10


New features
------------

- : Build Docker support for Heroku deployment.

- : Support Django 4.0.6


Miscellaneous internal changes
------------------------------

- : Initial commit
