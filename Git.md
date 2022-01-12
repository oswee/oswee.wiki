How to implement Wiki review process:

[![Using GitHub Wiki for Software Development Documentation](http://img.youtube.com/vi/C69DjrWDmkc/0.jpg)](http://www.youtube.com/watch?v=C69DjrWDmkc "Using GitHub Wiki for Software Development Documentation")

# GitHub Wiki

If you are setup to use SSH to interact with GitHub (and you should), then don't use `https` link to clone Wiki repository.
Instead use `git clone git@github.com:USERNAME/REPOSITORY.wiki.git`. This will ensure that `push` and `pull` does not ask
for username and password.
If you already cloned repository over `https` then edit `./git/config` file of the Wiki repository and replace the `https`
link with the link pattern provided above.

## Subdirectories

GitHub uses [github/gollum](https://github.com/gollum/gollum) to handle Wiki pages.
While in the latest versions of Gollum Subdirectories are handled, they unfortunately will be flattened out in the Wiki pages.

## Video

Embeded videos is not supported.

Use `[![IMAGE ALT TEXT](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE "Video Title")`

    <iframe width="560" height="315"
src="https://www.youtube.com/embed/MUQfKFzIOeU" 
frameborder="0" 
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" 
allowfullscreen></iframe>

