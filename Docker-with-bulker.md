# Preamble

Docker is great because it allows us to share a common environment for development, computation, and other tasks.  It means being able to install, use, and develop software with less [Undefined symbols for architecture x86_64: _tilde_expand_word...](https://twitter.com/mikelove/status/1141033738131738624), [Configuration failed for package xml2](https://github.com/r-lib/xml2/issues/223) and other compilation errors that make you want to say

![I just can't anymore](https://i.ibb.co/yWcgYKF/i-just-cant-anymore.jpg) 

For example, the [bioconductor/bioconductor_docker](https://github.com/bioconductor/bioconductor_docker) Docker images can allow you to run the release and development versions of Bioconductor at any time, and install nearly all Bioconductor packages, without having to install anything other than Docker (and not even libxml2)! The same holds true for many other Bioinformatic tools now available in Docker containers. They just work, without having  to install them. 

However, Docker is notoriously long on complicated options. For example just to launch an RStudio server using the instructions above involves at a minimum:

```
docker run \
        -e DISABLE_AUTH=true \
 	-p 8787:8787 \
 	bioconductor/bioconductor_docker:devel
```

(then you can access RStudio at http://localhost:8787). And you probably also want to mount one or more disk volumes so you can access files from your home directory and make packages you install available even after restarting the container. Then there's other commands for R on the command-line, or running a bash shell.  It's a steep enough learning curve that it can be discouraging, even though we've all heard how great the rewards should be. But, the rewards really are great once you get there.

## Bulker

To simplify this I am now instead using [bulker.io](https://bulker.io/) everyday Docker use on my laptop and server. It allows me to decide on the Docker images, tags, and options I want to use, to configure these, and then to forget about it and go about work using short command-line options.  For example, instead of running the above command I now just run `rstudio-server-dev` for the development version of Bioconductor or `rstudio-server` for the release version, or both at the same time. It maps your home directory and user permissions into the container, so you can continue working on your home directory (and other mount points if you wish) as if you hadn't moved into a Docker container. And I don't have to define a bunch of long aliases, this is what Bulker does.

## Bulker quick-start

This assumes you can run some things on the command line. 
Bulker has good [documentation](https://bulker.databio.org/en/latest/), but here is a very quick-start for Bioconductor users. 

1. Install bulker by doing (install `pip` using Homebrew, Linux package manager, instructions from python.org, etc):
```
pip install --user bulker
```
2. Initialize bulker. You might put the export line in your `~/.bash_profile` if you're going to continue fiddling in other shells, but this initialization only needs to be done once. I'm assuming you're working from your home directory just to simplify things a bit.
```
cd
export BULKERCFG="bulker_config.yaml"
bulker init -c $BULKERCFG
```
3. Edit your `bulker_config.yaml` file. Remove the `  crates: null` line, look at my [bulker_config.yaml](https://github.com/waldronlab/config/blob/master/bulker_config.yaml) file, and copy everything from the "crates" section to the end of the file instead. This is where you can make any other changes to how you want Docker (or Singularity) run specifically to your setup.
4. **Mac OSX users** run an extra script for compatibility, not needed for Linux users. Windows users, I don't know yet. (tip is from [here](https://bulker.databio.org/en/dev/tips/))
```
wget https://github.com/databio/bulker/blob/master/fix_mac_user.sh
chmod 755 fix_mac_user.sh
./fix_mac_user.sh
```
5. Install some crates, like my Bioconductor one:
```
bulker load waldronlab/bioconductor
```
This should work, but if you want to add / modify, download the source crate 