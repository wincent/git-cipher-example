# git-cipher-example

Example repo created to demonstrate [git-cipher](https://github.com/wincent/git-cipher).

Assumes globally installed copy of `git-cipher`; ie:

```
npm -g install git-cipher
```

Directory initialized with:

```
git cipher init
git cipher unlock --force # because of dirty worktree
```

And files added with:

```
git cipher add empty-file
git cipher add file
git cipher add fifteen-bytes
git cipher add single-byte
git cipher add 'spaces in name'
```

And everything committed:

```
git add .git-cipher .gitattributes empty-file fifteen-bytes file README.md single-byte 'spaces in name'
git ci -m 'chore: add example files'
```
