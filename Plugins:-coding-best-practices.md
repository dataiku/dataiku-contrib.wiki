_This document is a draft: comment and edit as necessary._

### Generic advice
- have a very clear **and documented** set of concepts with consistent naming. Keep the number of new concepts as small as possible.
- add references
- add good comments: excellent comments warn about context information, explain why we have to take care of a specific case, etc. They do not repeat simple code (a=a+1 #increment a, def get_my_thing_with_a_crazy_complex_name_that_says_nothing: # gets the thing_with_a_crazy_complex_name_that_says_nothing)
- docstrings can use the above concepts but otherwise should be self-contained
- If someone asks something about the code (or you struggle to remember a detail of your own code), it means you need a comment or need to refactor.
- add good logging: too much is better than not enough (but **don't log the data**), logging should also use proper wording and should explain well what's going on

### V1 Development
- do not code advanced features. Stick with discussed objectives and only add functionalities when it is necessary, not because it is easy.
- don't try to add too much magic to make things "simpler" for users. "auto" modes are improvements.
- add TODO in the code everywhere something is not finished and should be for V1 (NOT for things that should be done in a future version)

### Code structure
- public plugins should have a high level of quality. Quality code takes time, don't try to cut corners
- don't repeat yourself ("DRY")
- recipes code should be small, basically no logic in there: configure IOs, validate config, run a few macro-steps, write stuff
- read and validate ALL input params before running any processing (we don't want to fail after hours for a missing param). So avoid validating params in the middle of the RUN code. You can use asserts for clarity there.
- avoid writing outputs from the library code, this is done in the recipe.
- separate classes that compute things from classes that are just the params. So you typically always have MyFeatureComputer and MyFeatureComputerParams. MyFeatureComputerParams should have a "check" method that raises an Exception with a good message if params are incorrect, it should have almost no other method (maybe getters/setters).
- user params should be read only. If you want to add logic to determine missing params, use additional parameters use another object, possibly another class for full runtime ("resolved") parameters.
- try to have few parameters to functions, create more classes for that (one class can use several parameters objects if it makes sense to split them!)
- split the libraries into files of ~50-500 lines, name them well, avoid "utils". If you have many functions that flattens, transposes a lot, you should probably improve your data model
- keep the code as simple as possible, if a functionnality requires much more complexity, rethink, refactor or even drop the idea. 
- avoid using dynamic naming (avoid concatenating strings obtain a key in a dict or even the name of a function to execute!), it gives much more complex code and it's hard to see where things are used if their identifiers uses are not hardcoded.

### Coding style
- four spaces indentation
- consistency in naming, structure, etc is extremely important. You will probably change how you write things during your project, edit the existing code to always be in a clean and consistent state.
- do not use print, use logging module (with logging.basicConfig(level=logging.INFO, format='xxx plugin %(levelname)s - %(message)s'))
- using named constants (especially in classes for "enums") is usually good, (MY_COLORS.BLUE is usually much better than "blue")
- don't try to bypass DSS functionalities (for job logs, versioning, storing input/output names, etc) without asking a developer
- you should not change the semantics of variables (candidates = [[k] for k in candidates]), you should not assign values to function attributes
- don't keep unused imports
- functions should do **one** thing, reflected in their names (then, if you have "and" or "or" in the name, it might be bad, for the "or", remember not to use bad magic), try to have small functions but don't be an extremist, use your own judgement to make things clear and decoupled. Often, it is better that functions don't act on their parameters in any way, if you can just return something.
- don't add many blank lines, don't align function parameters in a way that does not optimize for readability (the exact rule is not that important, I use two indentations from the current, not aligned to opening bracket)
- once you have a clean data model with clean APIs, don't try to workaround them for a specific reason without thinking (in particular, when objects are supposed to be read only, write only or immutable, respect that or you are a bad person)

### Naming
- this is very important! Good naming replaces all the low-quality comments about what things are. Good naming is also a global property: consistency is essential. Read your code and correct the same as you'd re-read an article.
- have simple, self-explanatory names, it's okay to have long names but don't overdo it with generic suffix (frequency_query_object_list -> frequency_queries or even queries if it is not ambiguous) if you have a very specific reason to use an obscure name, add a comment and use a simple human-readable name instead. Adding a comment or better, an assertion, on the type of a variable might be better that complexifying all names (but sometimes if you have the same concept materialized in two coexisting types, it's good to show it in the names, just be consistent)
- in particular, function parameters should be very clear (that a parameter is classically called beta or n is not enough, you should use a more explicit name OR document what it represents)
- Classes in CamelCase ( my_object = MyClass() ), CONSTANTS in upper case, underscores for private methods (local to a file)
- try also to be consistent between the UI and the code naming
- when using verbs, choose them well, in particular, to make clear if we modify the inputs, just get something, compute, etc

### Safety/reproducibility
- you should typically not use my_dict['stuff'] but rather my_dict.get('stuff', my_default_value) (even if you do want an exception: use None as default and raise an exception with explanation)
- never underestimate dates and timezone issues
- you should avoid generating code (Commands, SQL, etc) by concatenating yourself strings depending on user params (you'll run into injection or quoting issues). Be careful about that and have your code reviewed.
- don't use random numbers without seeds

### References
The standard for python coding styles is [PEP8](https://www.python.org/dev/peps/pep-0008/)