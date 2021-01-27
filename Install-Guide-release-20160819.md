# EPICO REST API Installation Guide (release 20160819)
## Prerequisites
In order to install and use BLUEPRINT / EPICO data loading scripts in a computer, next development tools are needed:

* Perl 5.16 or newer (version 5.20 is recommended), and its development headers
* git
* gcc
* make
* libxml2, and its development headers

If the destination computer uses Ubuntu, next command line must be run through `sudo` or as root user in order to install the tools and libraries:

```bash
apt-get install build-essential perl libperl-dev git libxml2-dev
```

## Creating the `epico-rest` user

As EPICO REST API is run on server side, it is advisable to create a separate user for it.

```bash
useradd -m -U -c 'EPICO REST API unprivileged user' epico-rest
```

As root, we can become that user for the next steps with the next command line:

```bash
su - epico-rest
```

## Downloading the code

Once we have become `epico-rest`, for EPICO REST API, we need to fetch both its code, as well as a working copy of the [Bioinformatic Pantry Schema tools](/inab/BP-Schema-tools). You can get them all at once using command line `git` from the account where the EPICO REST API is going to be used:

```bash
cd "${HOME}"
git clone -b v1.0.0 --recurse-submodules https://github.com/inab/EPICO-REST-API.git
```

## Installing BP-Schema tools dependencies
The subdirectory `EPICO-REST-API/BP-Schema-tools` contains the Bioinformatic Pantry Schema tools and libraries. These tools are written in Perl, so you need to have installed both Perl and all the modules needed by BP-Schema-tools. The updated list of needed Perl libraries is available [here](/inab/BP-Schema-tools/blob/master/INSTALL.md). Many of the modules could already be included in your standard Perl installation. This guide explains how to install them using `cpan`.

If it is the first time we are running `cpan`, we are setting it up from a shell:

```bash
# Autoconfiguration for CPAN
(echo y;echo o conf prerequisites_policy follow;echo o conf commit)|cpan
export PERL_LOCAL_LIB_ROOT="$PERL_LOCAL_LIB_ROOT:${HOME}/perl5";
export PERL_MB_OPT="--install_base ${HOME}/perl5";
export PERL_MM_OPT="INSTALL_BASE="${HOME}"/perl5";
export PERL5LIB="${HOME}/perl5/lib/perl5:$PERL5LIB";
export PATH="${HOME}/perl5/bin:$PATH";
export NO_NETWORK_TESTING=n
```

Once it has finished, we are installing the main Perl modules used by the core of BP Schema tools, as well the ones for the Elasticsearch backend:

```bash
cpan -i Archive::Zip boolean DateTime::Format::ISO8601 Digest::SHA1 Encode File::Basename File::Copy File::Spec File::Temp File::Which IO::File Log::Log4perl XML::LibXML URI Config::IniFiles JSON Sys::CPU Search::Elasticsearch Tie::IxHash
```

After these steps, you can check whether you have all the needed dependencies in place just running:

```bash
cd "${HOME}"/EPICO-REST-API/BP-Schema-tools
perl -c model-signer.pl
perl -c model-mapper.pl
```

## The EPICO REST API and its dependencies

All the needed Perl module dependencies are explained in [INSTALL.md](/inab/EPICO-REST-API/blob/master/INSTALL.md). They can be installed using next command line:

```bash
cpan -i Dancer2 Plack::Middleware::CrossOrigin Plack::Middleware::Deflater FCGI
```

## (Optional) Deploy the code

If you want to use a separate deployment directory, you have to run next command line:

```bash
mkdir -p "${HOME}"/alt-directory
cd "${HOME}"/EPICO-REST-API
cp -dpr epico-rest.cgi epico-rest.fcgi epico-rest.psgi libs BP-Schema-tools config "${HOME}"/alt-directory
```

Next step is [EPICO REST API Setup](Setup Guide)