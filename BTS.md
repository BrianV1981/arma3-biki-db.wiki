From Bohemia Interactive Community

(Redirected from [BTS](index "BTS"))  

Category: [BTS](offline_stub "Category:BTS")

**Note**: [Guidelines for Admins](BTS_Guidelines "BTS Guidelines")

## Introduction

Bugs are now logged on a dedicated bug tracking system, called "[Mantis](http://www.mantisbugtracker.com/)".

Attention
:   If you encounter a bug, **first** make sure, that you started **ArmA without any mods**. You should contact the mod author, if the problem happens only with the mod.

## Logging into the system

[![BTS-Login.gif](/wikidata/images/thumb/a/a8/BTS-Login.gif/300px-BTS-Login.gif)](offline_stub)

To file a bug, you need an account on the system.

* If you have *not* filed a bug before, look *here* (dead link) for the signup process.
* If you have previously filed a bug under the Wiki, an account under the same name will have been created already. The default password is "changeme". Log into the system with those settings, and then go to "My Account" to change your password.

## Search for existing bugs

[![BTS-ViewIssues.gif](/wikidata/images/thumb/6/6f/BTS-ViewIssues.gif/300px-BTS-ViewIssues.gif)](offline_stub)

Before you file a bug, you should first check whether something similar has been submitted already.

For that you should go to the "View Issues" page, and enter a keyword into the search field (circled red on screenshot). Click on "Apply Filter", and if nothing relevant shows up, you can then go to the next step of filing a new bug.

## Filing a new bug

Attention
:   Make sure that you you file a **separate report for each independent issue** (i.e. don't put two independent bugs into the same report).

### Select Project

[![BTS-SelectProject.gif](/wikidata/images/thumb/c/c7/BTS-SelectProject.gif/300px-BTS-SelectProject.gif)](offline_stub)

The first step is to select the project you're filing a bug for.

* Armed Assault
* Armed Assault Features (for Feature Requests)

This will most likely be "Armed Assault" at the moment.

If you check "Make Default", you will not have to select the project anymore, the next time you file a bug.

### Select Category

[![BTS-ReportCategory.gif](/wikidata/images/thumb/b/b6/BTS-ReportCategory.gif/300px-BTS-ReportCategory.gif)](offline_stub)

Select which category the issue falls under.

### Select Reproducibility

[![BTS-ReportReproducibility.gif](/wikidata/images/thumb/6/6b/BTS-ReportReproducibility.gif/300px-BTS-ReportReproducibility.gif)](offline_stub)

Select whether the bug appears *all the time*, or only occasionally, etc.

### Select Severity

[![BTS-ReportSeverity.gif](/wikidata/images/thumb/a/a6/BTS-ReportSeverity.gif/300px-BTS-ReportSeverity.gif)](offline_stub)

Leave the "Severity" at the default setting of "minor". A sysop will later assign it a proper priority status.

### Select Version

[![BTS-ReportVersion.gif](/wikidata/images/d/d8/BTS-ReportVersion.gif)](offline_stub)

Select which version of ArmA this bug appears under.

The version number is visible on your main ArmA screen, at the bottom left.

### Complete Report

[![BTS-ReportComplete.gif](/wikidata/images/thumb/c/c8/BTS-ReportComplete.gif/300px-BTS-ReportComplete.gif)](offline_stub)

* insert a description to reproduce the issue
* it is often advisable to attach a file to the entry to clarify things:
  + pictures to demonstrate the error (e.g. LOD, misplaced vehicles,etc)
  + selfmade short missions for reproducing the error (e.g. scripting failures)

Attention
:   Make sure that you you file a **separate report for each independent issue** (i.e. don't put two independent bugs into the same report).

## View after Report is filed

[![BTS-ReportFiled.gif](/wikidata/images/thumb/2/20/BTS-ReportFiled.gif/300px-BTS-ReportFiled.gif)](offline_stub)

After the report is filed, you will see an updated listing of current bugs that should include your new report.

## Update/Monitor Reports

[![BTS-ReportUpdate.gif](/wikidata/images/thumb/8/88/BTS-ReportUpdate.gif/300px-BTS-ReportUpdate.gif)](offline_stub)

If you wish to receive an email notification if the status of your filed bug is changed, click on the "Monitor Issue" button.
By default you will receive email notifications on issues you did setup yourself or added notes to. If you want to change this behaviour, go to [My Account - Preferences](http://bugs.armed-assault.net/account_prefs_page.php) and configure your desired settings.

## Adding notes

After the bug report is created, it is possible to annotate comments via "Add Note".
For referencing other bug reports use the syntax "#<bugnumber>".

### Example

```
I think this is related with #1598.
```

This will be translated to

```
I think this is related with 0001598.
```

## Status Codes

The color of each bug entry indicated its current status.

* **new** (light pink): a bug that has just been filed.
* **feedback** (dark pink): a discussion is going on regarding the status of this bug.
* **acknowledged** (dark yellow): the bug is acknowledged as reproducible / real bug.
* **confirmed** (light yellow): the bug was tested and it is ready to be fixed.
* **assigned** (light purple): the bug has been assigned to a specific developer in order to be fixed.
* **resolved** (light green): the bug has been fixed in the latest patch.
* **closed** (gray): the bug has been fixed, and the reporter has closed the report.

[![BTS-ColorCodes.gif](/wikidata/images/7/78/BTS-ColorCodes.gif)](offline_stub)

## Where?

The URL for this system is **<http://www.armedassault.eu/bugtracker>**

Retrieved from "<https://community.bistudio.com/wiki?title=BTS_Instructions&oldid=349699>"

[Category](offline_stub "Special:Categories"):

* [BTS](offline_stub "Category:BTS")