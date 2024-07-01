## Populate your `pelican` executable file:

There are several support (but missing) files needed for rapid prototyping of Pelican plugins:

1.  The `pelican` executable, to be located in your `pelican` repository
2. Configuration settings file
3. Makefile

Since the rollout of `invoke` by some Python developer, many development environments were impeded and hindered because `pelican` executable is now gone.  We need to put that back in for rapid-prototyping:

Add an executable file in the `pelican/pelican` directory (ya, the executable will be `pelican/pelican/pelican`).
```bash
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import re
import sys
import logging
from pelican.__main__ import main
if __name__ == "__main__":
    sys.argv[0] = re.sub(r"(-script\.pyw|\.exe)?$", "", sys.argv[0])
    sys.exit(main())

```


## A Nice Pelican Configuration Settings File

Nearly all of Pelican's settings go into `pelicanconf.py` settings file.

Lastly before running `pelican`, ensure that you are in the right `pelican/pelican` subdirectory:
```bash
cd ~/work
cd pelican/pelican
```

NOTE: We are putting our configuration settings file along with the website content files inside the `pelican` repository as a quick setup method (because they are not a deliverable set of files).

Create your Pelican configuration `pelicanconf.py` file:

```bash
vi pelicanconf.py
```
Then fill the Pelican configuration file with the following content:

```ini
DEBUG = True
PATH = 'content'   # our newly created location for our articles/pages to reside in/under
OUTPUT_PATH = 'output'
ARTICLES_PATH = ['articles']
PLUGIN_PATHS = [ '~/work/pelican/plugins', '~/work/pelican-plugins', '~/work/my_plugin/pelican/plugins' ]
PLUGINS = [
        'my_plugin'
        ]
AUTHOR = 'John'
SITENAME = 'My 1st Site'
# for 
PORT = 8000
BIND = '127.0.0.1'
```

### First Web Article
Create the first article in which your plugin needs to work upon in the `pelican/content/articles` subdirectory:
```bash
cd ~/work/pelican/content/articles
vi my_first_article.md
```
And pour your Markdown stuff into this file:
```markdown
Title: Machine Learning Checklist
Date: 2018-02-21T11:49
Modified: 2022-07-24T09:53
Status: published
Tags: ml, checklist
Category: research
summary: A checklist for Machine Learning.

System architecture
===================

Assuming a system architecture that extracts features from raw
input data, it can be fed into a training system that produces a model,
which is then read into a serving system to make inferences and affect
the user-facing behavior of the system. 

Assuming typical software
engineering practice such as a source repository, continuous automated
test framework, and an ability can then be experimentally conducted to comparing
different system versions.

[jtable th=1 ai=0 separator="|"]
header, header1, header2
row1, row1-value1, row1-value2
row2, row2-value1, row2-value2
row3, row3-value1, row3-value2
[/jtable]

```
## A Make To Rule Them All 

While modern Python developers are trying out the heavy `invoke` baggage, the simpler `Makefile` remains all that we need.

Go to the `~/work/pelican/pelican` directory and edit the `Makefile` file:

```bash
cd ~/work/pelican/pelican
vi Makefile

```
Pour the following content into the `Makefile`, save and exit the editor:
```make
PY?=python3
PELICAN?=pelican
PELICANOPTS=

BASEDIR=$(CURDIR)
INPUTDIR=$(BASEDIR)/content
OUTPUTDIR=$(BASEDIR)/output
CONFFILE=$(BASEDIR)/pelicanconf.py
PUBLISHCONF=$(BASEDIR)/publishconf.py

DEBUG ?= 0
ifeq ($(DEBUG), 1)
        PELICANOPTS += -D
endif

RELATIVE ?= 0
ifeq ($(RELATIVE), 1)
        PELICANOPTS += --relative-urls
endif

help:
        @echo 'Makefile for a pelican Web site                                           '
        @echo '                                                                          '
        @echo 'Usage:                                                                    '
        @echo '   make html                           (re)generate the web site          '
        @echo '   make clean                          remove the generated files         '
        @echo '   make validate                       validate the generated files       '
        @echo '   make regenerate                     regenerate files upon modification '
        @echo '   make serve [PORT=8000]              serve site at http://localhost:8000'
        @echo '   make devserver [PORT=8000]          serve and regenerate together      '
        @echo '                                                                          '
        @echo 'Set the DEBUG variable to 1 to enable debugging, e.g. make DEBUG=1 html   '
        @echo 'Set the RELATIVE variable to 1 to enable relative urls                    '
        @echo '                                                                          '

html:
        $(PELICAN) $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS)

clean:
        [ ! -d $(OUTPUTDIR) ] || rm -rf $(OUTPUTDIR)

regenerate:
        $(PELICAN) -r $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS)

serve:
ifdef PORT
        $(PELICAN) -l $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS) -p $(PORT)
else
        $(PELICAN) -l $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS)
endif

devserver:
ifdef PORT
        $(PELICAN) -lr $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS) -p $(PORT)
else
        $(PELICAN) -lr $(INPUTDIR) -o $(OUTPUTDIR) -s $(CONFFILE) $(PELICANOPTS)
endif

validate: publish
        html5validator --root $(OUTPUTDIR)


.PHONY: html help clean regenerate serve devserver validate publish

```


The `make` utility now can tell you what you can do with this `Makefile`:
```console
$ make help
Makefile for a pelican Web site                                           
                                                                          
Usage:                                                                    
   make html                           (re)generate the web site          
   make clean                          remove the generated files         
   make regenerate                     regenerate files upon modification 
   make publish                        generate using production settings 
   make serve [PORT=8000]              serve site at http://localhost:8000
   make serve-global [SERVER=0.0.0.0]  serve (as root) to :80    
   make devserver [PORT=8000]          serve and regenerate together      
   make ssh_upload                     upload the web site via SSH        
   make rsync_upload                   upload the web site via rsync+ssh  
                                                                          
Set the DEBUG variable to 1 to enable debugging, e.g. make DEBUG=1 html   
Set the RELATIVE variable to 1 to enable relative urls  
```

Our tight, iterative, develop, run, redevelop, redevelop
```console
$ cd ~/work/pelican/pelican
$ vi content/articles/my_table.md
# # edit and save the file
$ make html
$ make serve
# and go back up to the top again, for your classical development cycle
```