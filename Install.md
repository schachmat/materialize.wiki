
# Clone

Can't use `--bare`, because it won't create tracking branches or map refs.

```
mkdir -p $HOME/code/materialize
git clone --no-checkout https://github.com/schachmat/materialize.git $HOME/code/materialize/
mv $HOME/code/materialize/.git $HOME/code/materialize.git
rmdir $HOME/code/materialize
```

# Create Diff

Checkout into `$HOME` dir without overwriting pre-existing files under `$HOME`.

```
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME reset
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME checkout-index -a
```

# Manual Steps

Resolve all "changed" files. This should not show a diff anymore:

```
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME status
```

For each `$FILE`, either:

### Merge:

```
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME add -p $FILE
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME commit $FILE
```

### Use From Repo

To use a single (multiple impossible) file (e.g. `~/.profile`) from the repo and overwrite the existing local file completely:

```
git --git-dir=$HOME/code/materialize.git --work-tree=$HOME checkout HEAD -- $FILE
```

# (Optional) Verify git Configuration

```
cat $HOME/code/materialize.git/config
```

```
[core]
 repositoryformatversion = 0
 filemode = true
 bare = false
 logallrefupdates = true
[remote "origin"]
 url = https://github.com/schachmat/materialize.git
 fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
 remote = origin
 merge = refs/heads/master
```

# Launch

```
materialize
```