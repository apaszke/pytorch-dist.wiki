# Debugging C code fragments in PyTorch

Start the debugger.

```sh
lldb python3
```
Set a break point with `b THPFloatTensor_pynew` and run Python with `r`. lldb will stop on the first instruction. Hit `c` to continue.

Watch for the moment when torch.FloatTensor is constructed. lldb will stop in the first line of the constructor's code. Now you can use the debugger as you'd use it in a C program.

# Tests

You can run all tests with

```sh
./test/run_test.sh
```

It is possible to run only some tests:

```sh
# Run one file.
python test/test_torch.py
# Run a very specific test from a specific file.
python test/test_torch.py TestTorch.test_sin
```

# Troubleshooting

Sometimes a good idea is to run `pip uninstall torch` and then `python setup.py develop`.