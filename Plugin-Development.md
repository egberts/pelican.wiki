Welcome to Pelican Plugin Development!

Let's get the non-production environment setup out of the way so that plugin development starts right away.  When I say non-production, I meant nothing gets installed, and no Python virtual environment required.

## Development Area
### Pelican

```bash
cd ~
cd work
git clone https://github.com/getpelican/pelican
```
A `pelican` repository has been installed into a newly created `pelican` directory.


### Plugin

Now for the pelican plugins:
```bash
cd ~
cd work
# do Github and fork the `getpelican/pelican-plugins` then perform
gh repo clone <your-github-username>/pelican-plugins
```

A `pelican-plugins` repository has been cloned into your newly created `pelican-plugins` directory.

### Our Very Own Website
Now for that "website", your static site-generated (SSG) website, we have a choice of where to put this website content:

* A separate directory (away from `pelican` and `pelican-plugins`)
* Hijack the `pelican` repository

Ideally, your actual SSG website would be in a directory of its own.  

But in here, we are doing rapid plugin prototyping and will do very little in the way of doing the HTML webmastering or CSS page-layout work.  So, we make the content directory right there inside your own `pelican` repo (and throw it away upon completion).

Create a website having no font, no image, no template, no support, no extra; a nice simple web site that our brand new plugin can focus on.

```bash
cd ~/work/pelican
# `git pelican` already created the pelican/plugins
mkdir content content/articles content/pages output plugins/myplugin
```

### A Nice Configuration File

Lastly before running `pelican`, seed your `pelicanconf.py` with:

```ini
DEBUG = True
PATH = 'content'   # our newly created location for our articles/pages to reside in/under
OUTPUT_PATH = 'output'
ARTICLES_PATH = ['articles']
AUTHOR = 'John'
SITENAME = 'My 1st Site'
# for 
PORT = 8000
BIND = '127.0.0.1'
```

### A Make To Rule Them All 

Copy the `Makefile` from `pelican/docs` up to `pelican`

```bash
cd ~/work/pelican
cp docs/Makefile Makefile
```

The `make` utility now can tell you what you can do with this `Makefile`:
```console
$ make help
```

Our tight, iterative, develop, run, redevelop, redevelop
```console
$ make
$ make serve
```