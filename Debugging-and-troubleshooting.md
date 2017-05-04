Many times it can be difficult to debug and troubleshoot the builder, because it isn't clear where the final code originated from -- a template (and if so, which one?), or a hand-written implementation? To help, we recommend that each template includes a comment about the origin, like in [jsonosid_templates/resource.py](https://github.com/mitsei/dlkit_builders/blob/880debbbc1d359eddf92199fdcac651721417bf3/jsonosid_templates/resource.py#L315):

```
    get_resources_by_query_template = """
        # Implemented from template for
        # osid.resource.ResourceQuerySession.get_resources_by_query
```

You'll notice that many templates appear in the `resource` package, while some containable things appear in `learning` or `repository`. Unfortunately the templates currently reside in the first place we see the pattern. We hope to migrate to a system where the templates are standalone, but have not made any progress towards that.

# Using the pattern maps
If there is not an obvious comment indicating the source template, you can always check the pattern maps for a specific package. For example, in the `assessment.py` pattern map, you'll see:

```
   "AssessmentProfile.init_pattern": "resource.ResourceProfile", 
   "AssessmentProfile.supports_visible_federation": {
      "pattern": "resource.ResourceProfile.supports_visible_federation", 
      "kwargs": {
         "method_name": "supports_visible_federation", 
         "module_name": "managers", 
         "var_name": "supports_visible_federation", 
         "interface_name": "AssessmentProfile", 
         "package_name": "assessment"
      }
   }, 
```

This means that this pulls from `*_templates/resource.py::ResourceProfile::supports_visible_federation_template` attribute.

If you see one with an empty `pattern` field, then that needs to be hand-written, or the pattern has not been identified.

```
   "MyAssessmentTakenSession.can_get_my_taken_assessments": {
      "pattern": "", 
      "kwargs": {
         "method_name": "can_get_my_taken_assessments", 
         "module_name": "sessions", 
         "interface_name": "MyAssessmentTakenSession", 
         "package_name": "assessment"
      }
   }, 
```

To hand-write this implementation, you would need to create a class `MyAssessmentTakenSession` in `*_templates/assessment.py`, with an attribute `can_get_my_taken_assessments`:

```
class MyAssessmentTakenSession:
    can_get_my_taken_assessments = """
        <do stuff>"""
```