### Step by step to release Customify

1. Merge all pull requests to branch `master`.
2. Switch git to branch master.
3. Run `grunt release --ver={version_number}` to release new version.
4. Run `grunt zipfile` to generate a zip file, example: `customify-v0.2.6.zip`.
5. Upload the zip file in step 4 to WP.org. You can find the zip file in folder `customiy` theme.
