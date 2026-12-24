# Showcase

Every image is real program output, generated offline with no network and no keys. Test data is invented and keeps the real upstream layout.

```sh
docs/showcase/make-screenshots.sh           # both stages
docs/showcase/make-screenshots.sh --text    # run the commands (needs cargo)
docs/showcase/make-screenshots.sh --render  # SVG and PNG (needs rsvg-convert, from librsvg)
```

## Income and migration totals from invented files

```sh
cargo run -q --example soi_showcase
```

![Income and migration totals from invented files](showcase/soi_showcase.png)

## A tax-exempt organization from an invented file

```sh
cargo run -q --example exempt_orgs_showcase
```

![A tax-exempt organization from an invented file](showcase/exempt_orgs_showcase.png)
