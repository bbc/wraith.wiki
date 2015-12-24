Increment the version in `lib/wraith/version.rb`.

Tag the release, i.e.
```
git tag -a v3.1.0 -m "description"
git push --tags
```

Then go to GitHub and fill out the release details properly.

Push the latest gem:
```
gem build wraith.gemspec 
gem push wraith-3.1.0.gem
```
