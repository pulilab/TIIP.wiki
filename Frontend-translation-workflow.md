# Setup for Windows 10-11

Install WSL2 on Windows 10/11 as described in the [official Microsoft Guide](https://docs.microsoft.com/en-us/windows/wsl/install)

Start the WSL2 terminal and do the following: `sudo apt update`

Then go to the working directory of the project, and execute the following commands:

`sudo apt install npm`

`sudo apt install gettext`

`sudo npm install yarn --global`

# Extract translatable texts
Make sure you installed all the packages by running `yarn` in the **frontend** folder.

Run `yarn translations:extract` _(on Windows, you need to do this in the linux terminal!)_

In the project's main folder, run `docker-compose exec django python manage.py update_translations master`, this will merge all translatable text and they show up in the translation admin. _(on Windows, you need to do this in the regular terminal, not in the Linux one!)_

## Testing translations
To test translations in local development environment, after the translation is done in Rosetta (the translations admin UI), the Django needs to be restarting by running `docker-compose restart django` in the project's main folder.

## Remarks
Although it has been handled with a fix, try to avoid multiline texts.
