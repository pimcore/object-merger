#### v4.1.2
 - [Security] Merging into a published object no longer changes the published data for users without the `publish` permission; the merged data is stored as a new version instead (as in the regular object editor). In that case listeners of `plugin.ObjectMerger.postMerge` receive an object that was stored as a version only, and the save response contains `versionOnly: true`.

#### v4.1.0
 - Dropped support `pimcore/pimcore` `10.6`, bumped minimum requirement to `11.2`
