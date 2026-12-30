# PizzaDelivery

A small Django app for ordering pizza and following each order's status.

## What it does

- Lists the pizzas on offer and lets a signed-in user place an order.
- Moves each order through five stages, from received to delivered. Staff change the stage in Django admin.
- Gives every order its own page showing its current stage.
- Pushes each status change to a Redis channel layer when the order is saved. The WebSocket consumer that reads it is in `home/consumer.py`, but its route is commented out in `pizza/asgi.py`, so the page doesn't update live yet.

## Stack

Django, Django Channels, Redis, SQLite

## Run it locally

You need Python 3.10 or newer, and Redis on `localhost:6379`.

```sh
git clone https://github.com/yashchandak101/PizzaDelivery.git
cd PizzaDelivery/Pizza
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install "django>=5.0,<6" channels channels-redis
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

`requirements.txt` is a full freeze of the original environment and lists packages this app doesn't use, so the command above installs only what it needs.

Sign in at `http://127.0.0.1:8000/admin/`, add a few pizzas, then order from `http://127.0.0.1:8000/`.
