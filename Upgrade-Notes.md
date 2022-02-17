Documented here is information on upgrading across releases of Custom Weapons X.

You'll want to skim the changes in case you need to do any additional things besides unpack and copy the plugin / gamedata / translations over an existing version.

Note that versions specified are the earliest versions required to upgrade to successfully load the plugin at the time of the release; of course you should be using the latest versions of each when possible (which may be newer than the ones specified).

Changes in older versions that have been formatted with a ~~strikethrough~~ have newer overriding changes, so the happy path of updating from your current to the latest version should be to read over the line items that weren't stricken out.

### X.0.9 (rr-53, 2022-02-17)
- Upgraded [Econ Data][] dependency: 0.17.1 &rarr; 0.18.0

### X.0.8 (rr-47, 2021-10-20)
- With the addition of shared plugin functionality, the admin equip commands have been moved to an optional separate plugin.  If you are using those, you will need to install that plugin.  If you're only using the menu interface to apply items, you likely do not need to install the admin equip commands plugin.

### X.0.7 (rr-42, 2021-08-05)
- Configs are now loaded within nested directories, excluding directories named `disabled`.  This is considered a breaking change, as it will affect server operators if they placed files in nested directories expecting them to not be loaded.

### X.0.7 (rr-37, 2021-05-04)
- Upgraded [TF2 Utils][] dependency: 0.10.0 &rarr; 0.11.0
- Removed [TF2 Wearable Tools][] dependency.

### X.0.3 (rr-1, 2021-03-12)
- Added [DHooks2][] dependency: 2.2.0-detours14
- ~~Added [Econ Data][] dependency: 0.17.1~~
- Added [TF2Attributes][] dependency: 1.7.0
- Added [TF2 Custom Attributes][] dependency.
- ~~Added [TF2 Utils][] dependency: 0.10.0~~
- ~~Added [TF2 Wearable Tools][] dependency: 1.1.1~~

[DHooks2]: https://github.com/peace-maker/DHooks2
[Econ Data]: https://github.com/nosoop/SM-TFEconData
[TF2Attributes]: https://github.com/nosoop/tf2attributes
[TF2 Custom Attributes]: https://github.com/nosoop/SM-TFCustAttr
[TF2 Utils]: https://github.com/nosoop/SM-TFUtils
[TF2 Wearable Tools]: https://github.com/nosoop/sourcemod-tf2wearables