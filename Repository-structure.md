# Introduction
The code in this repository is organized into four types of things:

- Package mapping
- Pattern mapping
- Builder files
- Templates

These four types of things also generally follow the build process, where the OSID spec is first parsed, then methods are mapped to patterns, and code templates applied to generate the final implementation.

# Package mapping
This mapper is in the `xosid_mapper.py` file, and converts the `xosid` XML files into JSON for each package. It generates a `package_maps/` directory one level up (as a sibling to the builder directory), with a JSON file for each package. Each of the interfaces is broken out, with these characteristics:

- Methods (with arguments, doc string, and return type)
- Doc string
- Inheritance
- Category (i.e. manager, object, session)

## Example package map
An example package map for the resource service can be found [here](https://gist.github.com/cjshawMIT/b7a3fd1deb95d104524d1c5d37aed285).

## Build command
This can be run individually via `python build_dlkit.py map`.

# Pattern mapping
It is assumed that you have run the `xosid_mapper.py` already and created the package maps, before trying to run the pattern mappers. If you just run the builder generically (`python build_dlkit.py` or `python build_dlkit.py --all`), then it handles the sequence of steps for you automatically.

This mapper is in the `pattern_mapper.py` file, and scans through the package maps in the `../package_maps/` directory. It then generates a `pattern_maps/` directory as a sibling to the package maps (and sibling to the builder repo), with a JSON file for each package. For each of the interfaces and methods in the package maps, the pattern mapper uses a set of rules (located in `pattern_mappers/`) to determine if the method / interface follows a pattern. If it does, then the rules specify which package / interface / method is the base template to follow. For example, in [pattern_mappers/objects.py](https://github.com/mitsei/dlkit_builders/blob/880debbbc1d359eddf92199fdcac651721417bf3/pattern_mappers/objects.py#L15), you can see that form methods which set a single argument all follow a pattern, which is defined in the `resource` package, `Resource` interface, `set_group` template. For the persistence implementation, that is in [jsonosid_templates/resource.py](https://github.com/mitsei/dlkit_builders/blob/880debbbc1d359eddf92199fdcac651721417bf3/jsonosid_templates/resource.py#L1820).

## Example pattern map
An example pattern map for the resource service can be found [here](https://gist.github.com/cjshawMIT/037b6808fe37b4bb4a5206e03eb76b5b).

## Build command
This can be run individually via `python build_dlkit.py patterns`.

# Builders
The builders read from the pattern and package maps, then use that data to pull in either the specified template or a hand-written implementation, and output the final code into the specified directory. Hand-written implementations take precendence over templates, if provided. If no template exists and no hand-written implementation is provided, then the method / interface is not output.

There exist three "core" builder files, that provide the scaffolding and structure for the build process.

- build_dlkit.py
- interface_builders.py
- method_builders.py

There are also adapter or persistence-specific adapters which inherit from the core builders. These builders either use the default methods from the core builders or override the default methods to accommodate special conditions. Many of these builder files appear in the repository, but most are old / deprecated / experimental. The ones actively used for the Python implementation are:

- azbuilder.py
- jsonbuilder.py
- kitbuilder.py
- mdatabuilder.py
- testbuilder.py

## Core builders
The core builder classes encapsulate the generic builder workflow and provide the foundation for the adapter and platform-specific builders. The build process in general is described by this flowchart.

![Flowchart for builder code and where each file is](https://raw.githubusercontent.com/wiki/mitsei/dlkit_builders/imgs/builder_workflow.png)

For Python builders, you probably only need to override the methods from `method_builders.py` and `build_dlkit.py` -- the boxes in gray and blue.

For other languages, you may need to override certain methods from `interface_builders.py`, too. For example, you probably don't need to include the `__init__.py` file that Python requires for modules. Or for Java, you may need to include multiple levels of directories.

### build_dlkit

### Interface builder
This will create or update a set of interface map files, in `interface_maps/` located in a sibling directory to the builder. These are referred to later on in the builder to make sure inherited classes are correctly imported.

### Method builder

## Adapter builders

## Persistence builders

# Templates


