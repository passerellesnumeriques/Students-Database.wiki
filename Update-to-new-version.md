To update SMS to a newer version, you need first to login with a user having the Administrator role.

Once logged in as an administrator, if a newer version is available you will see the following message on the home page:

![new version message](images/new_version_message.png) 

To download the new version you need to go to the _application administration page_.
You can either click on the link, or go to the Administration section, then to the Application page.

## Download new version

On the top of the application administration page you have the _Software Update_ section, which automatically checks if newer versions are available.

If a new version is found, it automatically starts to download it:

![downloading new version](images/downloading_new_version.png)

Once the new version has been downloaded and checked, you will see the following message:

![new version ready](images/new_version_ready.png)

As indicated, to install it you need to switch the software into _maintenance mode_


## Switch to maintenance mode

The maintenance mode allows administrators to install new versions and to create or recover backups.

When the application is in maintenance mode, all connected users will be disconnected.
That's why you can schedule it in several minutes:

![maintenance schedule](images/maintenance_schedule.png)

During that time, connected users will be informed they will be disconnected:

![maintenance warning](images/maintenance_warning.png)

So they can save their current work, but they can also ask you to re-schedule it later on by clicking on the link.

Once started, the maintenance mode is protected by a password that you need to enter before to schedule it:

![maintenance password](images/maintenance_password.png)

Only the administrator who switch to maintenance mode can access it using this password, other users will the this screen:

![maintenance screen](images/maintenance_screen.png)

When clicking on the _Start_ button, a link allows you to go to the maintenance screen:

![maintenance link](images/maintenance_link.png)

The link brings you to the page /maintenance/ asking you to enter a username (maintenance) and the password:

![maintenance ask password](images/maintenance_ask_password.png)

The following message will be shown until the maintenance mode is started:

![maintenance wait](images/maintenance_wait.png)

If a user asks you to re-schedule it, you will see it on this screen, so you can click on the _Stop it_ button.

## Maintenance screen

As explained previously, the maintenance mode allows to install new versions, and to manage backups.
It is composed of a table containing the list of available versions on the left side, 
and the list of available backups on the right side:

![maintenance home](images/maintenance_home.png)

To install a new version, you can scroll down to the next version where a button _Install it_ is available:

![maintenance next version](images/maintenance_next_version.png)

The first step done when you install a new version is to create a backup, in case something goes wrong during the update, so you can recover your data before the update:

![maintenance backup created](images/maintenance_backup_created.png)

Then the new version is extracted and the database is upgraded:

![maintenance installing](images/maintenance_installing.png)

When done, the following screen id displayed, and you can click on the link _Install it_:

![new version installed](images/maintenance_new_version_installed.png)

Finally, the following screen is displayed:

![new version installed](images/maintenance_new_version_done.png)

## Leaving maintenance mode

Once the new version is correctly installed, you can leave the maintenance mode, so users can connect again:

![leave maintenance](images/maintenance_leave.png)