# Django ORM, Templates and Forms Practice

Python/Django classroom project covering routing, template rendering, forms, Django admin, and model relationships (ForeignKey, ManyToManyField and OneToOneField). Models include courses/students, actors/movies and profiles.

## Run locally

Use a compatible Python and Django version (check the generated settings and migrations). In the repository root: create a virtual environment, install Django, run `python manage.py check`, `python manage.py migrate`, `python manage.py createsuperuser`, then `python manage.py runserver`. Open http://127.0.0.1:8000/ and /admin/.

This is local training code, not a production site; use a fresh development database and configure your own secret before deployment. Existing classroom settings and database snapshots must not be reused in production. Runtime not retested in this documentation pass.
