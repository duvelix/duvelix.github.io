# NEOS LAB

Network Engineering, Optimization and Security Lab at Korea Cyber University.

## Local preview

Install the bundled Ruby dependencies once:

```sh
bundle install
```

Start the local Jekyll server:

```sh
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000> in a browser. The lab site is split into separate
routes for Home (`/`), People (`/people/`), Research (`/research/`),
Publications (`/publications/`), Lectures (`/lectures/`), and Contact
(`/contact/`). The preserved printable academic CV remains available at
`/cv/`.

For automatic browser refresh while editing, use:

```sh
bundle exec jekyll serve --livereload
```
