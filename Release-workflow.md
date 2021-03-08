# Release workflow



1. Bump the version number in the following files:

* setup.py
* cobbler.spec
* SECURITY.md
* docs/conf
* tests/xmlrpcapi/miscellaneous_test.py

2. Create release tag
3. Get insertions/deletions and number of changed files (`git diff --stat <hash1> <hash2>`)
4. Write the changelog. In the future this should be auto generated.
5. Generate the authors file. In the future this should be auto generated.
6. Update [cobbler.github.io](https://github.com/cobbler/cobbler.github.io)
7. Spread the news on Twitter
