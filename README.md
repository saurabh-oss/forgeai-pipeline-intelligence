# ForgeAI Pipeline Intelligence: project website

This repository holds the website for the ForgeAI Pipeline Intelligence Jenkins plugin:
**https://saurabh-oss.github.io/forgeai-pipeline-intelligence/**

The plugin itself lives in **[jenkinsci/forgeai-pipeline-intelligence-plugin](https://github.com/jenkinsci/forgeai-pipeline-intelligence-plugin)**. Report bugs, ask for features and send code changes there.

## Layout

| Path | What it is |
|---|---|
| `docs/index.html` | The whole site: one page, with its CSS and JavaScript inline |
| `docs/404.html` | Page-not-found page |
| `docs/favicon.svg`, `docs/og-image.*` | Icon and social preview image |
| `docs/_config.yml` | GitHub Pages settings |

GitHub Pages publishes `docs/` from the `main` branch, so a merge to `main` is live within a minute or two. There is no build step.

## Changing the site

Open `docs/index.html` in a browser to preview it. Keep it in step with the plugin: the quality gate simulator, the console mock and the code examples follow the plugin's actual behaviour and log messages.

## License

[MIT](LICENSE)
