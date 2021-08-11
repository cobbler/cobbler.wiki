We're not overly picky, but please follow the python [PEP8](https://www.python.org/dev/peps/pep-0008/) standards we want to adhere to (see Makefile).

- Always use under_scores, not camelCase.
- Always four (4) spaces, not tabs.
- Avoid one line if statements.
- Validate your code by using ``make qa`` in the root project folder.
- Keep things simple, keep in mind that this is a tool for sysadmins and not python developers.
- Use modules that are easily available (e.g. EPEL) but preferably in the base OS, otherwise they have to be packaged.
  with the app, which usually runs afoul of distribution packaging guidelines.
- Since version 3.x.x, Cobbler is Python 3 only.
- Koan currently has no new release but starting with the next release we will only support Python 3, too.
- Older releases will stay with Python 2.
