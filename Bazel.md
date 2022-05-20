Bazel is very unopionioated and flexible build system. This leads to significant larning curve and complexity.
Once you will be done with core concepts and will start to dive into different roles, my best advice could be
to not mix different Bazel rules (external workspaces) into your famous "monorepository".
Keep the idea about "monorepository" for a while aside. Instead for every stack, let's say, Go, make a separate directory
and workspace. Play with `rules_go` in isolation. Make it work. Build some service. Next, create a new repository for `rules_nodejs`. Play with it.
Compile some TypeScript.
Same goes for any other rules.
If you will throw everything into your "monorepository" at very beginning, you will encounter hard to debug and reason about issues.
Keeping rules in izolation will narrow the debug surface.

Only once you are familiar with every rule set, start to combine them one with other.
Remember, that ordering in WORKSPACE file matters.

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

## NodeJS

Ideally you should use self-compiled (vendored) Yarn and Node versions. But for small projects or Solo developers
that most likely will be an overkill.

Bazel supports subset of versions of Node and Yarn. You can check the supported versions in
https://github.com/bazelbuild/rules_nodejs/blob/stable/nodejs/private/node_versions.bzl and
https://github.com/bazelbuild/rules_nodejs/blob/stable/nodejs/private/yarn_versions.bzl.

While NPM is supported, Angular team recomends to use Yarn ar package manager in Bazel reporitory. https://github.com/angular/angular/blob/989e840cce7ebe94311ae898786e09b1b41ce7f6/package.json#L13

But, ATM Yarn 2 is not supported: https://github.com/bazelbuild/rules_nodejs/issues/1599

## SASS

Look for the available versions there: https://github.com/bazelbuild/rules_sass/tags
