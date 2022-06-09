General things:

- We will stick to Python 3.6 until otherwise stated here.
- Use modules that are easily available (e.g. EPEL) but preferably in the base OS, otherwise they have to be packaged.
  with the app, which usually runs afoul of distribution packaging guidelines.

We are using the following tools and standards to ensure our code quality:

- [Pre-Commit](https://pre-commit.com/): This is kind of optional since all tools are run if you open the Pull Request.
- [Black](https://black.readthedocs.io/en/stable/): This is our formatter that we run on every commit against `main` and since the 3.4.0 release
- [PEP8](https://www.python.org/dev/peps/pep-0008/): This we are checking with the help of 
- [rstcheck](http://rstcheck.rtfd.io/): With this we ensure the quality of our RST documentation that is for users.
- [pylint](https://pylint.pycqa.org/en/latest/): Ensures code quality
- [prospector](https://prospector.landscape.io/en/master/): Ensures code quality
- [bandit](https://bandit.readthedocs.io/en/latest/): Ensures code quality

The following tools on PRs will decide how good you have followed the standards:

- [GitHub CI](https://github.com/cobbler/cobbler/actions): Runs Black
- [Codecov](https://app.codecov.io/gh/cobbler/cobbler): Receives the coverage report and shows how well the code is tested. We aim to always have a positive outcome.
- [Codacy](https://app.codacy.com/gh/cobbler/cobbler/dashboard): This will run the linters we mentioned above except Black.

---

Including and pre 3.3.x standards:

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
