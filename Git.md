---
key: value
---

# Git

How to implement Wiki review process:
- https://youtu.be/C69DjrWDmkc

## GitHub Wiki

If you are setup to use SSH to interact with GitHub (and you should), then don't use `https` link to clone Wiki repository.
Instead use `git clone git@github.com:USERNAME/REPOSITORY.wiki.git`. This will ensure that `push` and `pull` does not ask
for username and password.
If you already cloned repository over `https` then edit `./git/config` file of the Wiki repository and replace the `https`
link with the link pattern provided above.

## GitHub Wiki Subdirectories

GitHub uses [github/gollum](https://github.com/gollum/gollum) to handle Wiki pages.
While in the latest versions of Gollum Subdirectories are handled, they unfortunately will be flattened out in the Wiki pages.
