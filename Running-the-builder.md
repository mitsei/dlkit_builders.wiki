Once you have the `config.py` file set up and the `xosid` files in the right spot, the easiest way to build the entire `dlkit` package is to run:

```
python build_dlkit.py
```

This will by default build `dlkit` and `tests` as sibling directories to the builder:

```
dlkit_builders/
    |- build_dlkit.py
dlkit/
    |- abstract_osids/
    |- json_/
    |- services/
tests/
    |- assessment/
    |- repository/
```

# Specifying a build directory
When building for `pypi`, typically we build `dlkit` as a subdirectory, so that it can isolated and more easily packaged. For example:

```
python build_dlkit.py --buildto dlkit/dlkit
```

Outputs files in this structure:

```
dlkit_builders/
    |- build_dlkit.py
dlkit/
    |- dlkit/
        |- abstract_osid/
        |- json_/
    |- tests/
        |- assessment/
        |- repository/
```
So you could simply clone the `dlkit` repository as a sibling to `dlkit_builders/` and build into there.

# Building individual components
If you are troubleshooting a specific issue in an adapter, persistence layer, or test, you can build individual components of `dlkit`. For example, if you are only working on an issue with the `json` persistence implementation, then you can run:

```
python build_dlkit.py json
```

If you only want to build the generated tests, you can run:

```
python build_dlkit.py tests
```

For the authz adapter, you can run:

```
python build_dlkit.py authz
```

And the services convenience layer can be run with:

```
python build_dlkit.py services
```

If something changes in the pattern mapper, you will most likely need to run `pattern` as well as all the other adapters and persistence layers.

The full list of flags is:

- --all
- --buildto &lt;relative directory&gt;
- abc
- authz
- docs
- json
- mdata
- managers
- map
- patterns
- services
- stub
- tests
