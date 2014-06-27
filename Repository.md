The central object in the `git2r` package is the S4 class `git_repository`. The following three methods can instantiate a repository; `init`, `repository` and `clone`.

### Class "git_repository"
S4 class to handle a git repository

#### Slots

**path:** Path to a git repository

### Create a new repository
Create a new repository in a temporary directory using `init`

```coffee
## Create a temporary directory to hold the repository
path <- tempfile(pattern="git2r-")
dir.create(path)

## Initialize the repository
repo <- init(path)
```
Display a brief summary of the new repository
```coffee
repo
```
```coffee
#> Local:    /tmp/Rtmp7CXPlx/git2r-1ae2305c0e8d/
#> Head:     nothing commited (yet)
```
Check if repository is bare
```coffee
is_bare(repo)
```
```coffee
#> [1] FALSE
```
Check if repository is empty
```coffee
is_empty(repo)
```
```coffee
#> [1] TRUE
```

### Create a new bare repository
Create a temporary directory to hold the repository
```coffee
path <- tempfile(pattern="git2r-")
dir.create(path)
```
Initialize the repository
```coffee
repo <- init(path, bare=TRUE)
```
Check if repository is bare
```coffee
is_bare(repo)
```
```coffee
#> [1] TRUE
```
