## Deployment

This is a checklist for when a new build is deployed.

### Run the `deploy.sh` bash script in the root of the repository.

If something goes wrong, remember to remove the tag that was created:

```bash
git push --delete upstream tagname
git tag --delete tagname
```

### Create new release on github.

Use the format Version {version}.

### Add wheel to releases.

```
asreview-{version}-py3-none-any.whl
asreview-{version}.tar.gz
```

### Update documentation

Go to readthedocs and build/deploy the newest version of the documentation.