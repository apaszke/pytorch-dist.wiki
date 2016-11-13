# Building

## Use `ccache`

```sh
brew install ccache
export CC="ccache clang"; export CXX="ccache clang++"
```

# Debugging C code fragments in PyTorch

Start the debugger.

```sh
lldb python3
```
Set a break point with `b THPFloatTensor_pynew` and run Python with `r`. lldb will stop on the first instruction. Hit `c` to continue.

Watch for the moment when torch.FloatTensor is constructed. lldb will stop in the first line of the constructor's code. Now you can use the debugger as you'd use it in a C program.

# Git

## Tutorials

- http://learngitbranching.js.org
  - [ ] Mateusz
  - [ ] Janusz
  - [ ] Filip

## Syncing master with upstream master

```sh
git checkout master
git remote add upstream https://github.com/pytorch/pytorch
git pull upstream
git merge upstream/master
```

# Style guide

We generally try to follow https://github.com/facebook/hhvm/blob/master/hphp/doc/coding-conventions.md but...

- We do not use `m_` prefix for class private members - we just use `_` instead.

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

Sometimes a good idea is to run `pip uninstall torch` (I advise you to run it a few times in a row - it tends to find more and more files every time you run it) and then `python setup.py develop`.