```
curl -s https://$GITHUB_AT:@api.github.com/orgs/YOURORGANIZATION/repos?per_page=1000
...
https://api.github.com/orgs/twitter/repos
https://api.github.com/orgs/intuit/repos
https://api.github.com/orgs/spring-cloud/repos
```
On Windows and all UNIX/LINUX systems, using Git Bash or any other Terminal, replace YOURUSERNAME by your username and use:
CNTX={users|orgs}; NAME={username|orgname}; PAGE=1
curl "https://api.github.com/$CNTX/$NAME/repos?page=$PAGE&per_page=100" |
grep -e 'git_url*' |
cut -d \" -f 4 |
xargs -L1 git clone
Set CNTX=users and NAME=yourusername, to download all your repositories. Set CNTX=orgs and NAME=yourorgname, to download all repositories of your organisation.
The maximum page-size is 100, so you have to call this several times with the right page number to get all your repositories (set PAGE to the desired page number you want to download).
Here is an Shell-script to a shell-script, that does the above: https://gist.github.com/erdincay/4f1d2e092c50e78ae1ffa39d13fa404e

```
curl -s https://api.github.com/orgs/buildpack/repos?per_page=1000 | jq .[].clone_url | xargs -n 1 git clone
```