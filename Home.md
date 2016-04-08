ToC:
======
 - [`Meteor.Files` Constructor](https://github.com/VeliovGroup/Meteor-Files/wiki/Constructor) [*Isomorphic*] - Initialize Files collection
 - [`write()`]() [*Server*] - Write `Buffer` to FS and Files collection
 - [`load()`]() [*Server*] - Write file to FS and Files collection from remote URL
 - [`addFile()`]() [*Server*] - Add local file to Files collection from FS
 - [`findOne()`]() [*Isomorphic*] - Find one file in Files collection
 - [`find()`]() [*Isomorphic*] - Create cursor for Files collection
 - [`get()`]() [*Isomorphic*] - Return results of `findOne()` or `find()` methods
 - [`fetch()`]() [*Isomorphic*] - Return results of `find()` method, as array of Objects
 - [`insert()`]() [*Client*] - Upload file to server
 - [`remove()`]() [*Isomorphic*] - Remove files from Files collection and unlink from FS
 - [`unlink()`]() [*Server*] - Unlink file from FS
 - [`link()`]() [*Isomorphic*] - Generate downloadable link
 - [`collection`]() [*Isomorphic*] - `Meteor.Collection` instance
 - [Template helper `fileURL`]() [*Client*] - Generate downloadable link in template