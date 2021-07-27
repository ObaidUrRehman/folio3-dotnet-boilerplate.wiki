Follow these git best practices if you wish to continue in Folio3. 😈
## Git Flow 🔀
* Use [Git Flow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) in your projects.
* Always make the following branches:
  * `develop`
  * `master`
* If the project is small, you can use [Github Flow](https://guides.github.com/introduction/flow/)
* Prefix your personal branches with your name so other people know who it belongs to. (E.g: `/abdullah/develop`, `sunder-pichai/feat/splat-449`)

## Merge Strategy 💣
* Merge develop as often you can to your branch.
* Follow this always when merging your branch into mainline: `merge dev into yours ---> merge yours into dev`

## Commit Authorship 👩‍💻👨‍💻
* Always set Username & email properly on git client. Always. 

**Don't:**
**`Update blah blah shitty shit fix, will break --- princessOfPersia55254<saad_bad@gmail.com>`**
<br>
**Do:**
**`Sbp.Api: Add User delete endpoint --- Ibrahim Malik<imaliky@folio3.com>`**


## Atomic commits 💥
* Commit early, commit often. You never know when you get hit by a 🚌 or your laptop gets stolen.
* Doing atomic commits will let you do revert commits easily.
* Commit each change separately instead of bundling it in one.

<img src="https://img.devrant.com/devrant/rant/r_1766050_zT1qo.jpg" alt="drawing" width="450" height="450"/>

## Commit Description
* Write meaningful commit messages.
* Avoid Long commit messages. Want to add a description? Add a line break after the commit title and description.
* If you have a mono-repo, it's a good idea to prefix the commit message with the component name.
* Whatever you decide, stick to it and make the team follow it.
* As a sample, here is what we follow:
![](https://raw.githubusercontent.com/ObaidUrRehman/folio3-dotnet-boilerplate/master/doc/git.png)

## Pull Request 🔃
* Follow this where you have lots people on your team and you want total control on code quality.
* Don't be this guy:
<img src="https://i.pinimg.com/originals/94/90/41/9490414ada06fd4cabb1ae22d94bf331.png" alt="drawing" width="450" height="450"/>

## Git Stash 📌
Learn it, use it.
<br>
<br>
<img src="https://miro.medium.com/max/500/1*PTPJrxVWTmJaHC6wzeUr4A.jpeg"/> 

## Git Client 💻
* [Git Fork](https://git-fork.com/)
* [Source Tree](https://www.sourcetreeapp.com/)


