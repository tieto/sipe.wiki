[Tieto Sipe team](https://github.com/orgs/tieto/teams/sipe) assembles a couple of git repositories that serve as a staging area for our changes before they are contributed upstream.

### Important branches

**[sipe](https://github.com/tieto/sipe)**
* **mob** mirrors [upstream development branch](http://repo.or.cz/w/siplcs.git?a=shortlog;h=mob)
* **fixer** Sipe stable releases are in this branch (not of much concern to us)

**[pidgin](https://github.com/tieto/pidgin)**
* **default** mirrors upstream Pidgin 3.x development mercurial branch from http://hg.pidgin.im/pidgin/main/ (stable Pidgin 3.0 hasn't been released yet)
* **release-2.x.y** Pidgin 2 development (current stable, legacy)
* **launchpad** contains debian packaging for Pidgin 3. Occasionally merges latest upstream from *default*; serves as an input for build of Ubuntu DEBs on Launchpad