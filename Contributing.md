# Contributing for codecov-perl

## Environment construction method
I recommend using [plenv](https://github.com/tokuhirom/plenv) and [Carton](https://github.com/perl-carton/carton) for contribute this repository. Carton is like Ruby's Bundler for Perl.

### Install plenv

```
$ git clone git://github.com/tokuhirom/plenv.git ~/.plenv
$ git clone git://github.com/tokuhirom/Perl-Build.git ~/.plenv/plugins/perl-build/
$ echo 'export PATH="$HOME/.plenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(plenv init -)"' >> ~/.bash_profile
$ exec $SHELL -l
```

### Install Perl 5

```
$ plenv install 5.18.2
$ exec $SHELL -l
$ perl -v

This is perl 5, version 18, subversion 2 (v5.18.2) built for x86_64-linux
(with 1 registered patch, see perl -V for more detail)

Copyright 1987-2013, Larry Wall

Perl may be copied only under the terms of either the Artistic License or the
GNU General Public License, which may be found in the Perl 5 source kit.

Complete documentation for Perl, including FAQ lists, should be found on
this system using "man perl" or "perldoc perl".  If you have access to the
Internet, point your browser at http://www.perl.org/, the Perl Home Page.
```

### Install Carton

```
$ plenv install-cpanm
$ cpanm Carton
$ carton -v
carton v1.0.22
```

### Install dependencies

```
$ carton install
```

### Test

```
$ carton exec prove -r t
$ carton exec prove -r xt # lint
```