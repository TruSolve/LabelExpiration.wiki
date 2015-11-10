The LabelExpiration plugin is intended to automatically label builds as a part of the build or deployment plan.  These system creates a "Grouping Label" that is used to group the builds for expirations and an "Expiration Label" that is the label that added to targeted builds on execution and removed from the build based on the expiration number.  The "Grouping Label" may be optionally removed as well.

This can be used for a number of build categorization functions.  For example, the user could use this as a part of a deployment plan to label the build with the environments that is has been deployed to.  This can then be used as a part of the build expiration plan to retain a certain number of builds that have been deployed to specified environments.

General Operation
1. The plugin runs as a post build/deployment event.
2. Within a build, it will operate on the current build.
3. Within a deployment it will operate on the build associated with the release.
4. It will label the targeted build with the "Grouping Label" and the "Expiration Label".
5. After the label is applied, it will iterate through all builds that have the "Grouping Label" applied.  It will leave the specified number of most recent builds untouched and will remove the "Expiration Label" (and optionally the "Grouping Label") from all older builds beyond that number.
6. Ignore labels can be supplied to prevent the plugin from counting or operating on builds so labeled.

Example Use Case:
1. Setup a Label Expiration plugin on a deployment task list for the dev environment
