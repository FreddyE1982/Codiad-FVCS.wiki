This is just a place for me to keep you informed whats going on and keep notes right now.

Made my first few commits. All my files have to be cleaned, local settings from my development enviorment changed to dynamic variables (include paths..etc)...I'll be doing this step by step until all functions of the File Versioning System that work on my devel server are integrated. It will be a while until the first release. Keep coming back for updates.

**What I'm doing right now**

* Cleaning stuff up in preperation to commit
* commiting stuff step by step

**Functions ready on devel server but not yet committed**

* Basic FVCS database handler
* FVCS: Save file as new file version, integrated into filemanager
* FVCS: Integrated Dialog for choosing to save to new or current file version, Dialog appears when clicking save in editor
* Backend processing for creating new file versions, database stuff releated to that

**Functions in Development**

* Hook into Editors file opening and:
* Show dialog to choose to open current version or choose a version to open
* neccesary backend processing

**Planned functions**

* Integrate versioning into editors "SaveAll"
* Version Rollback
* FVCS File and Version Browser

**Things I consider adding**

* Standalone GUI for FVCS
* Option to store file version content in database instead as files