Welcome to the bluepy wiki!

I intend to use the wiki as a discussion forum for contributors, rather than providing documentation (please see the docs at http://ianharvey.github.io/bluepy-doc/) or for resolving issues.

# Announcements

## Now using BlueZ 5.29

I've now merged the work I've done porting bluepy to a more modern BlueZ upstream (namely 5.29). This will be the standard going forward; any pull requests affecting bluepy-helper.c will need to build against the new source before they'll be accepted.

## Whitespace wars

Looking through the change logs it seems there are a few changes from different contributors which have swapped between tabs and spaces for indenting. This might never converge! I'll need to choose one, and people will have to live with it. In the meantime, I'm not going to accept any more whitespace-related pull requests.
