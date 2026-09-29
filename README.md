# It Ran. Did It Work?

Source for <https://vatluri-tools.github.io> — measured findings about what cloud
platforms actually do, as opposed to what they document.

Every claim here was tested against a live system with a control that could distinguish
a real result from a broken instrument. Posts live in `_posts/` as Markdown.

Built with Jekyll on GitHub Pages — push to `main` and it deploys.

## Publishing

Drafts live in `_drafts/` and are not built. To publish one:

```
mkdir -p _posts                                        # git removes it when empty
git mv _drafts/<name>.md _posts/YYYY-MM-DD-<name>.md   # date it
# add `date: YYYY-MM-DD` back to the front matter
git commit -am "Publish: <title>" && git push
```

Pages rebuilds on push. Jekyll will not build a post dated in the future.
