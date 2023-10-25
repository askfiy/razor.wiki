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
