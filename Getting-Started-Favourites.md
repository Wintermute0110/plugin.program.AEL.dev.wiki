The `<Favourites>` virtual launcher allows you to have a carefully curated list of Favourite ROMs.

**NOTE** Favourites is only available for *ROMs* and not *standalone launchers*.


## Adding ROMs to Favourites ##

You can add ROMs to Favourites from any *ROM launcher*, *[Browse by ...]* virtual launcher, or
*ROM Collection*.

To add a ROM to Favourites, select that ROM, open the context menu and click on **Add ROM to
AEL Favourites**. A confirmation window will show up and then click **Yes**. If the ROM is
already in Favourites, a confirmation window will ask wheter the current ROM in Favourites
should be replaced or not.


## Understanding Favourite ROMs ##

Favourite ROMs are separated entities from the ROMs in your launchers and are stored in a
separated database. Favourite ROMs also include some metadata from their launcher, like
the launching application, args, etc. If you delete a Favourite ROM from its original launcher
the Favourite ROM will launch, providing the ROM is still in the same path and that the emulator
executable exists. The *parent ROM* is the original ROM you used to create the Favourite from.
The *parent launcher* is the original launcher of the parent ROM.

A Favourite ROM will have the same metadata and artwork/assets as the parent ROM at the time of
creation. However, you can edit both the metadta and artwork of a Favourite ROM and the parent
ROM will not be affected at all. Also, Favourite ROM assets/artwork are stored in a special
directory different from the artwork directories of the parent launcher.

When Favourite ROMs are displayed, a status tag is added at the end of the ROM name,

 * **[OK]** Both the parent launcher and the parent ROM exist.
 
 * **[Unlinked ROM]** The parent launcher of the ROM is OK. Also, the ROM file name stored in the
   database can be found. However, the parent ROM fingerprint cannot be found in the parent 
   launcher ROM database. You reach this situation if you deleted the parent ROM from the parent launcher.
   
   **NOTE** Every time a ROM is added to a launcher, AEL creates a unique ROM fingerprint (romID).
   This ROM fingerprint is different even if you add the same ROM to the same launcher again!
   
 * **[Unlinked Launcher]** The parent launcher of the Favourite ROM cannot be found. Note that
   if the parent launcher cannot be found then the parent ROM does not exist in the database either.
   
 * **[Broken]** ROM filename does not exist. ROM is unplayable. Note that the parent ROM is also
   unplayable.

You can play both *Unlinked ROMs* and *Unlinked Launcher* ROMs if the ROM file exists and you have 
not changed your emulator/launcher. However, it is recommended to keep all your favourites
linked (*OK* status) because this allows to copy launching information, metadata and assets from
the parent. For example: you can change the launching application in the parent launcher because
you installed a new version of your emulator. Later, you can use AEL to update the launching
information of your Favourite ROM.


## Checking Favourite ROMs ##

To check your Favourite ROMs, open the context menu in any Favourite ROM, click on *Manage
Favourite ROMs*, *Check Favourite ROMs*. This will refresh the Favourite ROM tags.


## Repairing Favourite ROMs (batch) ##

AEL is capable of repairing Unlinked/Broken ROMs. This may be useful, for example, if a new version
of MAME is out, you replace your MAME ROMs, and it happens that a ROM you have in favourites
has been renamed.

Note that the repairing options from the *Manage Favourite ROMs* will process *all your Favourite 
ROMs in a batch. To do so, open the context menu in any Favourite ROM, click on *Manage Favourite 
ROMs*. You have the following options for repair:

 * **Repair Unlinked Launcher/Broken ROMs (by filename)**

 * **Repair Unlinked Launcher/Broken ROMs (by basename)**
 
 * **Repair Unlinked ROMs**

When you click on any of these options, you will be asked how you want to repair your Favourite
ROMs:

 1. **Relink launcherID/romID**
 
 2. **Relink and update launcher info**
 
 3. **Relink and update metadata**
 
 4. **Relink and update artwork**
 
 5. **Relink and update everything**


## Repairing Favourite ROMs (individual ROM) ##

