AREPL works by using [jsonpickle](https://github.com/jsonpickle/jsonpickle) to [pickle](https://docs.python.org/3/library/pickle.html) your variables into json. You can control how your object gets pickled by adding a \_\_getstate\_\_(self) method, like shown below:

```python
class calculator:
    def __init__(self, num):
        self.num = 5
    def exponent(self):
        return self.num*self.num
    def __getstate__(self):
        return "custom debug info: exponent is " + str(self.exponent())

f = calculator(5)

# normally, f: {a: 5} is shown
# but instead, we see f: {py/state: "custom debug info: exponent is 25"}
```