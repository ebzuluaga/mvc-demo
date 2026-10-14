# MVC Design Pattern Demo

## Setup

-   Clone the repo
    ```bash
    git clone https://github.com/estebanbedoyazuluaga/mvc-demo.git
    cd mvc-demo
    ```
-   using [uv](https://docs.astral.sh/uv/) is recommended
    ```bash
    uv sync
    ```

	Now flask should be installed

### If you don't have UV installed

[Go and install it](https://docs.astral.sh/uv/getting-started/installation/).

If you still don't want to install it, at least use [the vnenv module](https://docs.python.org/3/library/venv.html).

```sh
# btw, make sure you're cd'ed into the project
python -m venv .venv
.venv/bin/activate
```

After that (or not, if you want to install flask globally like a sabage), install the flask module:

```sh
pip install flask
```

## Running

```bash
uv run flask run  --debug --host '0.0.0.0' --port 7777
# or
uv run app.py

# or if you're not using uv:
python -m flask run  --debug --host '0.0.0.0' --port 7777
# or
python app.py
```

## UML Diagram

![](./mvc_flask.png)
