This will be a short summary of your workflow.

* Edit all `.esp`s in xEdit, and use the Serialize task before every commit.
* Run the Deserialize task after every pull from the repository.
* Save your Papyrus scripts often, and compile them often. You should use the build task for this.
* When accessing other scripts, add them to your `.ppj`. Immediately after this, add them to `build-release.yml` using the method outlined earlier. Do not let the tedium defeat you.