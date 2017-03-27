# Overview

Managed by https://hexo.io

Currently not managed by Ansible. Hosted on gcplot.com host (88.99.84.186). 

- https://github.com/dmart28/gcplot-blog - whole installation of Hexo with .md documents, from which building could be applied. Installation process - https://www.digitalocean.com/community/tutorials/how-to-create-a-blog-with-hexo-on-ubuntu-14-04

- https://github.com/dmart28/gcplot-blog-contents - snapshot of current static content

# Commands

Create new article:

`hexo new {name}`

Run test preview server:

`hexo server`

Generate static, publish it to production and commit changes to Github.

`hexo generate && hexo deploy && ./hexo_git_deploy.sh`

