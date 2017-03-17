## Testing code and docs

- Run unit tests

This runs all tests in the tests directory.
```
nosetests tests
```

- Generate docs locally

This generates a local copy of the docs and serves them on port 1337.
```
sphinx-autobuild docs/source/ docs/build/ -H 0.0.0.0 -p 1337
```