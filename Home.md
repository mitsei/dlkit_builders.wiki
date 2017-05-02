# Introduction
The `dlkit_builder` translates the `xosid` XML spec files into actual code implementations. The process is meant to be target-language agnostic, though the current templates output Python. You can see the Python implementation [here](https://github.com/mitsei/dlkit).

This wiki walks you through the overall build process, how the individual builders behave, and also describes the template and patterning system. 

# Contents
1. Repository structure
2. Required builder files
3. OSID & code patterns
4. Main builder & mixins
5. Interface builder
6. Method builder
7. Adapter builders & templates
8. Persistence builders & templates
9. Running the builder
9. Debugging and troubleshooting