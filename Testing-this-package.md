I included *Jest* for unit testing as have used it enough to get some value from it. Additionally, once I published the package, I created a separate node project to install and test this package. I think of this as more as e2e testing

I quickly realized that the publish-pull-test was a bit time consuming. So, I make a bash script to *rsync* the key parts of the package project code to the test project

```bash
#~/bin/bash

rsync --archive --recursive --verbose  --exclude /.git --exclude node_modules
 --exclude JSDocs --exclude .vscode ./ ../quickgitjs-test/node_modules/quickgitjs/
```

lots of *excludes* there

So, my test cycle is modify, rsync, test, repeat. Once things have been verified to work, then I write Jest tests as 1) separate *main* file using the package, and 2) quick re-verification after code mods (and, since I am designing on-the-fly, there are plenty of mods)