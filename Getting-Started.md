# Getting started #

If you followed the steps in the [installation](gs_Installation) you should have a up and running
Advanced Emulator Launcher plugin. Now it is time to configure it.

## Running AEL for the first time ##

The first time AEL runs a default configuration will be created automatically.

![welcomescreen](welcome_screen.png)

An empty category called **Emulators** has been created. Every ROM or standalone launcher in AEL must belong
to some category. You can create your emulator launchers inside **Emulators** or alternatively you can change
the name.

You can also see the `<Favourites>` special launcher.

Virtual launchers `<Browse by Title>` etc.

## Configuring a ROM launcher ##

Let's suppose you are running Kodibuntu and have installed Retroarch with the bsnes core to run SNES ROMs.
In this example we will see how to configure AEL to launch your SNES ROMs.

 1. First, create the ROMs directory.
 
 2. Create the thumb/fanart directories.
 
 3. Create the new launcher.
 
 4. Finally, scan you ROMs.

## Advanced Launcher users ##

Advanced Emulator Launcher supports importing Advanced Launcher launchers.xml

 1. Open AEL settings, go to `Advanced` tab, then click on ``
 
 2. AEL will detect if you have AL installed and begin the importing process.

    Depending on the total number of ROMs you have in your launchres.xml the importing may take some time.

 3. You are done!
 
Once you have imported your ROMs into AEL you can safely edit your ROMs metadata in AEL. Metadata changes
in AEL will not affect metadata in AL. However, if you change your artwork (thumb/fanart) usually that
will affect both AEL and AL.

You can import you launchers.xml more than once. However, keep in mind that importing launchers.xml more than once will
overwrite your previously imported Advanced Launcher categories/launcher/ROMs.

**IMPORTANT** The `platform` of all imported launchers will be set to `Unknown`. You can later edit your launcher's
platform using the `Edit Launcher` context menu.
