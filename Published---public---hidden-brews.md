This document holds information previously held by the folders document in this wiki.

We might be able to do something like having a special meta-tag which basically says "Author Eyes Only". If the user is not one of the listed authors the brew does not appear in any list, and requests return the error code `403 - Forbidden`. Actually, this would be useful even if folders were not a thing (currently all brews are publicly accessible, with some marked as "will appear in lists as published". This tag will work to mark the brew as "definitely don't reveal to anyone else".

### Published, Public, Hidden

Currently the "is-published" status is stored as `"published":true/false` , but for this feature it could hold three possible values:

- `published`: It can be seen in the userPage, and Archive/brewExplorer, sharePage IS accessible.
- `unpublished`: It cannot be seen in userPage or Archive page, sharepage IS accessible.
- `hidden`: It cannot be seen in userPage or Archive page, sharepage IS NOT accessible.

That way a creator can stash GM-eyes-only docs in e.g. `/user/erics/friday-game` folder.

Behind the scenes the 3 values could be `published`, `public`, and `hidden`. (Or `True`, `False`, `Null` to be backwards compatible yet maddeningly obscurantist).


## Patreon integration?

https://github.com/naturalcrit/homebrewery/issues/697#issuecomment-972366463

> I also just thought about this, but something that users that monetize their content might appreciate is a Patreon integration.
> 
> Creators could authorize their HB account with Patreon, and when publishing brews could mark them as locked behind certain patron tiers they have.
> 
> Patrons would also need to authorize with Patreon, but after doing so **could visit the creator's page and see all the content available to them based on their subscription tier with that creator**.
> 
> I've worked with the Patreon API in the past and it's currently undergoing a pretty big shift, just noting this for the future if the idea seems nice.

Alternatively, users could maintain a folder for each tier (possibly even a smart-folder to auto-select based on tags), and set a password on each such folder. Patrons with the password can view and access the contents. The creator can change the password monthly to restrict access from unsubbed patrons, although that sounds like a fair bit of fiddly work (but doesn't require any special coding/development).

Patreon integration should wait for folders.