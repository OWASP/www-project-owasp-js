# OWASP-js project website

This repository contains the source for the OWASP-js project page: <https://owasp.org/projects/owasp-js>.

The package itself lives in a separate repository: <https://github.com/quinnturner/owasp-js>.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.md` | Main project page |
| `info.md` | Sidebar project information |
| `leaders.md` | Project leaders |
| `project.owasp.yaml` | Machine-readable metadata used by the OWASP project directory |
| `assets/images/` | Images used on the project page |

## Editing the page

Content is plain Markdown. Edit `index.md` for the main page, `info.md` for the sidebar and `leaders.md` for the leader list.

Keep `project.owasp.yaml` in sync when the project's name, pitch, level, license, links or leaders change. The file follows the [OWASP Nest schema](https://github.com/OWASP/nest-schema) and is validated on every pull request.

## Preview locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/www-project-owasp-js/>.

## Contributing

Instructions for contributing to the package are in the [implementation repository](https://github.com/quinnturner/owasp-js). For changes to this website, open a pull request against this repository and follow the [OWASP Code of Conduct](https://owasp.org/www-policy/operational/code-of-conduct).
