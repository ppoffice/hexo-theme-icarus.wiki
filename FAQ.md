### How do I change the site's language?
Edit your blog's `_config.yml`(not your theme's), change the following field:

```diff
- language: en
+ language: zh-CN
```

You can find available translation under `icarus/languages` folder.

### How to add excerpt for a post?
Add `<!-- more -->` tag in your post. Post content before this tag will be marked as excerpt.

### Why my changes aren't deployed to the Github Pages?
Please run these commands before `hexo deploy`:

```bash
$ hexo clean
$ rm -r .deploy_git
```

### How to add secondary menus?
You should look into posts' [front-matter](https://hexo.io/docs/front-matter.html). Here is an example:
```markdown
categories:
- Sports
- Baseball
```
This will render into Sports > Baseball.