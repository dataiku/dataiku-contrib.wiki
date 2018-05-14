_This document is a draft: comment of edit as necessary._

### Before you start
- document correctly the goal of your plugin, talk to PM and a developer
- discuss the scope of a minimal first version
- discuss general architecture with a developer
- do not reimplement complex processing already done by DSS (for example SQL generation), if we don't have an API, talk to a developer (it does not mean we'll add if for you of course :) )
- if you need additional functionality from DSS or a relatively independent library, consult R&D to discuss a proper API and the possibility to integrate to DSS
- make sure there is no licensing issue


### V1 Development
- do not code advanced features. Stick with discussed objectives and only add functionalities when it is necessary, not because it is easy.
- have a very clear **and documented** set of concepts with consistent naming. Keep the number of new concepts as small as possible.
- add references
- do NOT try to add too much magic to make things "simpler" for users. "auto" modes are improvements.
- add TODO in the code everywhere something is not finished and should be for V1 (NOT for things that should be done in a future version)
- add good comments: excellent comments warn about context information, explain why we have to take care of a specific case, etc. It does not repeat simple code (a=a+1 #increment a, def get_my_thing_with_a_crazy_complex_name_that_says_nothing: # gets the thing_with_a_crazy_complex_name_that_says_nothing)
- docstrings can use the above concepts but otherwise should be self-contained
- If someone asks something about the code (or you forgot a detail!), it means you need a comment.
- add good logging: too much is better than not enough (but DO NOT log the data!), logging also should use proper wording and should explain well what's going on


### Code structure
- public plugins should have a high level of quality. Quality code takes time, don't try to cut corners
- don't repeat yourself ("DRY")
- recipes code should be small, basically no logic in there: configure IOs, validate config, run a few macro-steps, write stuff
- read and validate ALL input params before running any processing (we don't want to fail after hours for a missing param). So avoid validating params in the middle of the RUN code. You can use asserts for clarity there.
- avoid writing outputs from the library code, this is done in the recipe.
- separate classes that compute things from classes that are just the params. So you typically always have MyFeatureComputer and MyFeatureComputerParams. MyFeatureComputerParams should have a "check" method that raises an Exception with a good message if params are incorrect, it should have almost no other method (maybe getters/setters).
- try to have few parameters to functions, create more classes for that (one class can use several parameters objects if it makes sense to split them!)
- split the libraries into files of ~50-400 lines, name them well, avoid "utils". If you have many functions that flattens, transposes a lot, you should probably improve your data model

### Coding style
- four spaces indentation
- do not use print, use logging module (with logging.basicConfig(level=logging.INFO, format='xxx plugin %(levelname)s - %(message)s'))
- using named constants (especially in classes for "enums") is usually good, (MY_COLORS.BLUE is usually much better than "blue")
- don't try to bypass DSS functionalities (for job logs, versioning, storing input/output names, etc) without asking a developer
- you should not change the semantics of variables (candidates = [[k] for k in candidates]), you should not assign values to function attributes
- don't keep unused imports
- functions should do one thing, reflected in their names (then, if you have "and" or "or" in the name, it might be bad, for the "or", remember not to use bad magic), try to have small functions but don't be an extremist, use your own judgement to make things clear and decoupled
- don't add many blank lines, don't align function parameters in a way that does not optimize readability (two indentations from the current, not aligned to opening bracket)
- once you have clean APIs, don't try to workaround them for a specific reason without thinking (in particular, when objects are supposed to be write only and you try to access private stuff, you are a bad person)

### Naming
- this is very important!
- have simple, self-explanatory names, it's okay to have long names but don't overdo it with generic suffix (frequency_query_object_list -> frequency_queries) if you have a very specific reason to use an obscure name, add a comment and use a simple human-readable name instead.
- in particular, function parameters should be very clear (that a parameter is classically called beta is not enough, you should use a more explicit name OR document what it represents)
- be consistent!
- try also to be consistent between the UI and the code naming
- Classes in CamelCase ( my_object = MyClass() ), CONSTANTS in upper case, underscores for private methods (local to a file)
- when using a verb, choose them well, in particular, to make clear if we modify the inputs, just get something, compute, etc (ex: add_where_condition_expr should be make_where_condition)

### Safety/reproducibility
- you should typically not use my_dict['stuff'] but rather my_dict.get('stuff', my_default_value) (even if you do want an exception: use None as default and raise an exception with explanation)
- never underestimate dates and timezone issues
- you should mostly never generate code (Commands, SQL, etc) by concatenating yourself strings depending on user params (you'll run into injection or quoting issues)
- don't use random numbers without seed

### Before asking for a full review
- finish ALL things that should be implemented, remove ALL dead code (logging is okay)
- test reasonably your stuff. What if you have unexpected inputs (incorrect, too large, too small, empty dataset, int vs float, etc) You DON'T need to handle fully all cases but if possible it's better to fail with "Not implemented: parameter a should be positive" than with a cryptic message.
- test with python 3
- do not continue to commit without telling reviewers before, even if the review takes a long time (which it should not...)

### Before and after technical review
- have functional reviews from colleagues and users