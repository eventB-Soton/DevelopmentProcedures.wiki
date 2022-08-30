# How to develop and test software changes

To  develop software you need to set up an Eclipse IDE with a Rodin installation as a target platform. 
In order for the API tools to check semantic versioning, you also need to install a Rodin platform as an API baseline.
(See ..)

As soon as you change the source code the API tools will detect versioning errors.
Reset the version number qualifier section of any changed plugin from .release to .qualifier and increment the version number according to the semantic versioning rules.

Develop and test the code by running from source against the target installation.


