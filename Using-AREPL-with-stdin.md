AREPL currently [does not accept user input](https://github.com/Almenon/AREPL-vscode/issues/6).  I am working on implementing it but in the meantime:

To fix this you will need to hardcode the user input.  With arepl's real-time evaluation, this is basically the same as using input() anyways. There are many ways you could hardcode input (ex: read from a file), but I suggest this approach:

```python
def inputFunc():
  yield 'first input line'
  yield 'second input line, and so on'

inputGenerator = inputFunc()

# override builtin input function
def input():
  return next(inputGenerator)

```