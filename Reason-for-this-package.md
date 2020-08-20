I want to write an Electron App to do some of the repetitive stuff I do with git at work:

* Create the same branch on multiple repos (usually when starting a new dev cycle)
* Checkout a repo branch to that new dev cycle branch (after my lead did the first one)
* Fetch and Pull repos during key points in the dev cycle

We don't use remote git services, like GitLab or GitHub, so most of the packages were quite bloated for my needs...especially with all the dependencies they pulled in (insert ginormous node_modules joke here)
Also, I just wanted to learn how to make an npm package
So, here I am, creating a simple git js package