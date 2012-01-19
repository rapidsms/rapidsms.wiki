### Contributions Sought

There are a few places throughout this wiki which have been marked TODO. If you know what you're talking about, feel free to add the missing pieces there.

Other high-level missing pieces which have been requested include: translation into French and Arabic.

### Editing / Markup

This wiki allows anyone to add content on RapidSMS. You too can edit any page, just log in (you may have to create an account first) then click on the 'edit page' link.

## Offline Editing / Viewing

Github allows you to view and edit this wiki offline.

### Install Gollum

You'll need to install GitHub's Gollum wiki software, along with the parser for for MarkDown.

``` bash
% sudo gem install gollum
% sudo gem install rdiscount
```

***
**Note** _in order to run gollum, you'll need to install ruby on your machine. This comes easy with UNIX based machines. You can also use [RVM](http://beginrescueend.com/rvm/install/) (Ruby's equivalent to virtualenv in Python)._

_For ubuntu, installing Ruby is easy:_

``` bash
% sudo apt-get install ruby
```

***


### Pull down the wiki repo

Github makes the Wiki available via git.  You can click the ``Git Access`` link above for other git option links.

```bash
% git clone git://github.com/rapidsms/rapidsms.wiki.git rapidsms-wiki
```

### Start the Server

That's it, now you just need to start Gollum.  Change to the wiki directory and start it.

```bash
% cd rapidsms-wiki
% gollum
```
Open a browser and go to `http://localhost:4567` to view the Wiki.

Note that any changes you make running locally can then be submitted back. (this update was done using that very method)