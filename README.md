<p align="center"><img src="https://s33.postimg.cc/5d7j1nacf/Readme_1.jpg"></p>

[![GitHub](https://img.shields.io/badge/Open%20Source-MIT-blue.svg)](https://github.com/boazsegev/facil.io)

# facil.io

[facil.io](http://facil.io) is a C toolbox for writing fast, memory safe network applications: an evented HTTP/1.1 and WebSocket server, pub/sub, JSON, Redis connectivity and core types, such as Strings, Arrays and Hash Maps.

**facil.io 0.8.x is developed in the [facil.io C STL repo](https://github.com/facil-io/cstl).** Code, examples, tests and API documentation all live there.

## What this repo holds

This `master` branch holds no library code. It contains:

* **The [facil.io](http://facil.io) website**: the `docs` folder is published by GitHub Pages.
* **The app generator**: [`scripts/new/app`](scripts/new/app) creates a new 0.8.x application powered by the C STL.
* **The 0.7.x history**: the `0.7.x` branch, the release tags and the security advisories.

## Start a new application

Run this in the terminal (change `appname` to your app's name):

     $ bash <(curl -s https://raw.githubusercontent.com/boazsegev/facil.io/master/scripts/new/app) appname

The script downloads the C STL `edge` tag and creates a folder with:

* `fio-stl.h` - the whole C STL as a single header file (don't edit it).
* `examples/server.c` - an HTTP / WebSocket server to start your app from.
* `makefile` - the C STL makefile (auto-detects kqueue/epoll, OpenSSL and zlib).

Then run `cd appname && make examples/server`.

Already have a project? Copy [`fio-stl.h`](https://github.com/facil-io/cstl/blob/master/fio-stl.h) into it and include it. See the [C STL README](https://github.com/facil-io/cstl#readme) for details.

Credit to @benjcal for suggesting the script.

## Using the 0.7.x version

The 0.7.x code lives only in the [`0.7.x` branch](https://github.com/boazsegev/facil.io/tree/0.7.x). It receives security fixes only. Use the [latest release](https://github.com/boazsegev/facil.io/releases/latest) for production and see the [0.7.x documentation](http://facil.io/0.7.x/index).

New projects should use 0.8.x (the C STL). The 0.7.x security issues fixed in 0.7.7 don't affect 0.8.x.

## Security

See the [security policy](SECURITY.md) for how to report a vulnerability.

## Contributing

* **Library code:** open issues and pull requests in the [C STL repo](https://github.com/facil-io/cstl).
* **Website and app generator:** open them here. Website sources are in `docs/_SOURCE` (see [`docs/README.md`](docs/README.md)).
* **0.7.x fixes:** target the `0.7.x` branch.

[The contribution guide is here](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
