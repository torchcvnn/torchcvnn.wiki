## Releasing a new version

To trigger the pipeline for a new release, you have to tag a commit and to push
it on the main branch.

**Step 1**

- Update the version in `src/torchcvnn/__init__.py`
- git commit & push the change 


**Step 2**

Trigger the CI pipeline for release by tagging the last commit and pushing that tag

```
[main] git tag x.x.x
[main] git push --tags
```

This will trigger the `ci-cd.yml` pipeline which builds the distribution, release it on github and on pypi.

Any commit that is not explicitly tagged with a version number does not trigger the release ci-cd pipeline.