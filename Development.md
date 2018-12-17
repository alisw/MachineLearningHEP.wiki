# Instructions for developers
If you want to contribute to this package, the workflow is basically the following
1. fork from the upstream (https://github.com/ginnocen/MachineLearningHEP)
2. create your development branch <my-awesome-development> on your fork
3. do the development
4. make local validation tests (see [below](## Local validations))
5. if you are ready, create a pull request (PR) to upstream/dev

## Commenting on PRs
From time to time it might make sense to have a look at open PRs. If you have an idea, comments etc. concerning a specific PR, comment on that. 

## Open an issue
There are different cases when opening an issue makes sense and can be done [here](https://github.com/ginnocen/MachineLearningHEP/issues), e.g.:
* There is a bug: Make clear where the bug is and under which circumstances it emerges. If you have suggestions to resolve it, dump these as well.
* In case you have a nice idea for a useful enhancement of the package, let people know. Even if you don't have time to implement this yourself, you might want to start a discussion on whether that could be useful in general. Then, also other people  who might be in charge for certain parts of the code can pick up your ideas.

To have better overview, add corresponding labels to your issue and refer to other issues, code or PRs whenever useful.

## Local validations
Make sure that what you implemented makes at least sense in your environment before opening a PR. [pylint](http://pylint.pycqa.org/en/latest/) is used to ensure the code is correctly written and in a uniform format. The parameters are specified in [.pylintrc](https://github.com/ginnocen/MachineLearningHEP/blob/master/.pylintrc) in the `upstream/dev` and `upstream/master`. Whenever you start a development from there you can directly invoke `pylint` from there. If you have setup the package correctly, you can do
```bash
pylin MachineLearningHEP
```
in the top of the software tree. At least this needs to succeed. If not your changes won't make it through the [CI](##Continuous Integration)

## Continuous Integration
Before accepting any PR, it has to pass the continuous integration facility including what you can [check already locally](##Local validations). As wip, a few common and benchmarked use cases are run to make sure, everything works as expected.