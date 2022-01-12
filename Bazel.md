# Gazelle

Gazelle by default does not handle dependencies and you should [manually](https://github.com/bazelbuild/rules_go#adding-external-repositories) add `go_repository()` of every external dependency to the WORKSPACE. While for a small projects it's doable, for the larger ones that will end up with huge mess.
To solve that, Gazelle have built in `repository_macro` which can add dependencies to dedicated .bzl file.
For example you could create `//:external.bzl` or `//:deps.bzl` (pick the name and path you like) file with the content:

```py
def go_dependencies():
    pass
```

This should be done only for fresh project, because Gazelle on its firs run will replace `pass` flag with the actual dependency list.
Then in the WORKSPACE file after `gazelle_dependencies()` add:

```py
load("//:external.bzl", "go_dependencies")

# gazelle:repository_macro external.bzl%go_dependencies
go_dependencies()
```

This loads the `external.bzl` file and calls the `go_dependencies()`. As well there is `repository_macro` Gazelle Directive which tells the Gazelle where to load Go dependencies from. If that file contains `pass` flag, Gazelle will inject all dependencies.
After that you can add script into your `package.json`

```json
    "gazelle:update-repos": "bazel run //:gazelle -- update-repos -from_file=go.mod -prune -to_macro=external.bzl%go_dependencies"
```

and to call it by `yarn run gazelle:update-repos`
In result you should see `//:external.bzl` populated like this:

```py
load("@bazel_gazelle//:deps.bzl", "go_repository")

def go_dependencies():
    go_repository(
        name = "com_github_benbjohnson_clock",
        importpath = "github.com/benbjohnson/clock",
        sum = "h1:Q92kusRqC1XV2MjkWETPvjJVqKetz1OzxZB7mHJLju8=",
        version = "v1.1.0",
    )
    go_repository(
        name = "com_github_davecgh_go_spew",
        importpath = "github.com/davecgh/go-spew",
        sum = "h1:vj9j/u1bqnvCEfJOwUhtlOARqs3+rkHYY13jYWTU97c=",
        version = "v1.1.1",
    )
   # ...... all you Go dependencies
```

You should definitely spend some time on reading whole https://github.com/bazelbuild/rules_go and https://github.com/bazelbuild/bazel-gazelle as those are really good and related docs.

Also keep eye on

```py
load("//:external.bzl", "go_dependencies")
```

vs

```py
load("//:external.bzl", "go_repositories")
```

The first one is proven to be working, but the later is met in the wild as well.
ATM i am not yet aware what the difference is. Probably the first one is the result of the newest releases.

TODO: Need extra research.
