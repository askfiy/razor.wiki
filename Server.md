# Server

## Start

Using Razor is extremely simple, as mentioned in the [README](https://github.com/askfiy/razor#use).

Building a basic Razor server is as simple as breathing:


```python
from razor.server import Application
from razor.server import TextResponse

app = Application(__name__)

@app.route("/index/")
async def index():
    return TextResponse("hello world")

if __name__ == "__main__":
    app.run()
```
You can also use the command line of [uvicorn](https://www.uvicorn.org/) to start the project:

```python
$ uvicorn setup:app --host 127.0.0.1 --port 5200
```

Razor uses port 5200 by default.


## Route

At its current stage, Razor uses [http-route](https://github.com/klen/http-router) to build its routing system.

Below are common examples of routes. For more details, you can refer to the [http-route](https://github.com/klen/http-router) documentation:

```python
from razor.server import Application
from razor.server import TextResponse

app = Application(__name__)


@app.route("/index/")
async def index():
    return TextResponse("hello world")


@app.route("/book/{book_id:int}/")
async def book(book_id):
    return TextResponse(f"book_id : {book_id}")


@app.route(r"/page/{page:\d+}/")
async def page(page):
    return TextResponse(f"page : {page}")


if __name__ == "__main__":
    app.run()
```

Razor provides a straightforward way to handle routes for Class-Based-Views:

```python
from razor.server import Application
from razor.server import TextResponse
from razor.server import View

app = Application(__name__)


@app.route("/example/{page}/")
class Example(View):
    async def get(self, page):
        # default page type is str
        return TextResponse(f"example get ! {page}")


if __name__ == "__main__":
    app.run()
```

Razor also offers a routing mapping approach similar to [Django](https://github.com/django/django):

```python
app.add_routes(
    ("/index/", index),
    ("/example/", Example.as_view())
)
```

Unfortunately, Razor does not currently support alias parameters such as name or alias.

Even switches with a single URL strict match are not supported, but I think this is acceptable at this stage.
