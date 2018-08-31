AREPL currently [does not accept user input](https://github.com/Almenon/AREPL-vscode/issues/6).  Many coding challenges like leetcode rely on user input, so if you directly copy and paste the question into AREPL it will be stuck waiting on user input and become unresponsive.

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