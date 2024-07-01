
## Development Area
### Pelican Repository
We are not making much changes, if at all, toward Pelican itself.  Just clone the repository.

<span class="pl-k">NOTE: we have an optional 1-liner change in Pelican
to greatly assist in prototyping/debugging plugins.</span>

```bash
cd ~
cd work
git clone https://github.com/getpelican/pelican
```
A `pelican` repository has been installed into a newly created `pelican` directory.


### Plugins Repository

Separately, Pelican has a single repository for all its plugins; many plugins are essentially a simple link to OTHERS' repository.

Obtain the pelican plugins by executing:
```bash
cd ~
cd work
git clone https://github.com/getpelican/pelican-plugins
```

A `pelican-plugins` repository has been cloned into your newly created `pelican-plugins` directory.  We will almost never make any changes to it.  However, some of us plugin developers are dependent on other plugins, hence ... this repo.

### Our Very Own Website
Now for that "website", your static site-generated (SSG) website, we have a choice of where to put this website content:

* A separate directory (away from `pelican` and `pelican-plugins`) (a very common choice)
* Hijack (reuse) the `pelican` repository

Ideally, your actual SSG website would be in a directory of its own.  

But this in here is rapid prototyping, we will do very little in the way of doing the HTML webmastering nor CSS page-layout work.  Instead, we make the content directory right there inside your very own `pelican` repo (and throw it away upon completion, or worse, move it to your future plugin repo).

Create a website having no font, no image, no template, no support, no extra; a nice simple web site that our brand new plugin can focus entire on and process your content files.

```bash
cd ~/work/pelican
# `git pelican` already created the pelican/plugins
mkdir content content/articles content/pages output plugins/myplugin
```

### A Nice Configuration File

Go to the `pelican` directory:
```bash
cd ~/work/pelican
```

