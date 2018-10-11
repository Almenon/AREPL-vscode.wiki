There are two ways you can use AREPL with web frameworks:

1. Extract code from your web framework into a arepl session and mock the input

This approach works with anything. Just highlight the code you want to test, use the "open highlighted code in new arepl session" command, and mock the input.

2. Add your web framework library to pyGuiLibraries in the settings.

This will activate restart mode, so each time you make a change the webservice will restart.
Make sure you call the webservice through the code rather than the command line. For example, in flask you would use app.run().

```python
from arepldump import dump

from flask import Flask
app = Flask(__name__)

@app.route("/<a>")
def hello(a):
    html = "<b>Hello World!</b>"
    dump() # use this to inspect the state of your variables
    return html

app.run()
```