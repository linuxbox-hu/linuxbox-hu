# linuxbox.hu

Source for [linuxbox.hu](https://linuxbox.hu), a Hungarian-language Linux/sysadmin blog
built with [Hugo](https://gohugo.io/) and the [Chirpy](https://github.com/geekifan/hugo-theme-chirpy)
theme. The site was migrated from an older Drupal installation, and later from Jekyll; the
`article/`, `blog/`, `node/` and `story/` legacy URLs are preserved via `aliases:` front matter
on the posts they used to point to.

## Local development

```shell
hugo mod vendor              # vendor the theme + its dependencies into _vendor/
hugo server                  # serve locally with live reload
hugo --gc --minify           # production build, output in public/
```

## Contributing

Post ideas and drafts are welcome as pull requests, see [CONTRIBUTING.md](CONTRIBUTING.md) (in Hungarian).

## Deployment

Every push to `main` deploys automatically: a GitHub Actions workflow
([deploy.yml](.github/workflows/deploy.yml)) connects to the production host over SSH, updates the
checkout and runs a Hugo build there (served by Apache). GitHub Pages is not involved.

## License

Site content is © its authors. The Hugo/Chirpy scaffolding is published under the [MIT](LICENSE) License.
