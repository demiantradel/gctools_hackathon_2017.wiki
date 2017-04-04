**This page is also deprecated and out of date. **
** However there is some good info in it. **


---------------------


## Installing ##

The following examples work using the current vagrantfile.
* Works: [Docker-Compose getting started example](https://docs.docker.com/compose/gettingstarted/)
* Works: [Continuous Integration Testing Environment with Docker and Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-configure-a-continuous-integration-testing-environment-with-docker-and-docker-compose-on-ubuntu-14-04)
* Works: [Install Wordpress and PhpMyAdmin with Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-and-phpmyadmin-with-docker-compose-on-ubuntu-14-04)
* Works: [Docker compose GCConnex install](https://gcconnex.gc.ca/blog/view/24394115/gcconnex-and-gccollab-development-environment)



Install Instructions:
* Make sure you have an updated operating system and an fully updated browser (Chrome preferred). Install the following Chrome plugins:
    * [HTTPS Everywhere plugin](https://chrome.google.com/webstore/detail/https-everywhere/gcbommkclmclpchllfjekcdonpmejbdp?hl=en) 
    * [uBlock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm?hl=en) 
*  Download and install the latest version of [Vagrant](https://www.vagrantup.com/) and check SHA256 digest of the download. 
    * Get the [vagrant msi file](https://www.vagrantup.com/downloads.html). 
    * At your PowerShell prompt type `openssl dgst -sha256 vagrant_1.9.2.msi`. The output of this command should be identical to what is contained inside this [ SHA256 checksums file](https://releases.hashicorp.com/vagrant/1.9.2/vagrant_1.9.2_SHA256SUMS). If the produced digest is different then what was expected, full stop and contact your administrator. 
    * Install vagrant (next, next, next, but more details to come). 
* Download and install the latest version of [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and check the SHA256 digest of the download.
    * At your PowerShell prompt type `openssl dgst -sha256 VirtualBox-5.1.14-112924-Win.exe`. The output of this command should be identical to what is contained inside this [SHA256 checksum file](https://www.virtualbox.org/download/hashes/5.1.14/SHA256SUMS). If the produced digest is different then what was expected, full stop and contact your administrator. 
* Download the [Team Pipeline Vagrantfile](http://gitlab.ssc.etg.gc.ca/GCToolsHackathonTeamPipeline/PipelineContainerization/blob/master/Vagrantfile). Place it anywhere you like. And use PowerShell to navigate to that folder.
* Type `vagrant up` inside the PowerShell prompt and sit back as your development machine is built.
* TODO - Instructions for setting up multiple monitors with ubuntu (ps, `apt-get install virutalbox-guest-x11` is already installed.)  


# Tips and FAQ
* The login/password for the vagrantbox is “vagrant”:“vagrant”.
* use the `nano` text editor inside the vagrant box to start with. `Control-O then enter` is save. `Control-X` is quit.
* Use the cmd `vagrant snapshot` often .
* Use vagrant snapshot with `--no-provision` when you restore. Saves time if you don't want to run through the update again. `vagrant snapshot restore SNAP_SHOT_NAME --no-provision`
* Use the shared sync folder that is shared with the host. That’s the "/vagrant" folder (`cd /vagrant`) folder. 
* Before putting commands in the inline shell write them in a text file and pass that text file into the interpreter to make sure they work. "sh cmds", where the cmds file has things like `curl -sSL https://get.docker.com/ | sh` in it.
* At one point the get.docker.com website wasn't available and that really messed the install up.
* To load into the GUI of the vagrant machine use the cmd `startxfce4&`.
* Sometimes the cmds in the vagrant inline shell fail. It’s really annoying. Not sure why always (get.docker.com down?, but only sometimes). So I often have to run `vagrant provision` a few times in the PowerShell prompt to make sure all the stuff gets in.
* Always use Windows PowerShell as your Windows prompt.
* You have to use the `sudo` command in front of many of your docker commands so they run. `sudo docker-compose up` for example.
* How do I find the IP address of my container so I can surf to it inside my vagrant box browser? 
    * Inside your linux shell type `ifconfig docker0 | grep "inet addr"`
    * Try the network bridge gateway IP address. For example 172.17.0.1 which is found doing something like `docker inspect CONTAINER_NAME | grep "Gateway"`
    * [See this stack exchange threat for many examples](https://stackoverflow.com/questions/17157721/getting-a-docker-containers-ip-address-from-the-host). A better and specific description should be at a later time.
* How do I copy and paste in the bash shell
    * To copy test: highlight the text the left click
    * To paste: shift + insert
* How do I get docker to work over VPN?
    * Todo: Read and apply this: [Cannot get docker-machine to work with virtualbox when using Cisco VPN AnyConnect](https://stackoverflow.com/questions/33992729/cannot-get-docker-machine-to-work-with-virtualbox-when-using-cisco-vpn-anyconnec).
* How do I get started with Docker?
    * [Docker has a series of free self-paced courses to learn aimed at both developers and operational staff.](https://training.docker.com/category/self-paced-online)

## Other things I've noticed.
* There are existing versions of mediawiki already installed using docker. I haven't reviewed it yet.
* I do believe the national research council helped the gctools team put gcconnex on docker. That’s another sample right there and kind of steps on my default idea a bit.
* Great “deep dive into docker networking” youtube video. I think this video really shows the power of the docker. https://www.youtube.com/watch?v=vb7U_9AO7Ww
 

# References
* GCTools Hackathon
    * [The game rules](https://gcconnex.gc.ca/pages/view/24574218/gctools-hackathon).
    * [Repo of gctools code](https://github.com/gctools-outilsgc/.)
    * [Current GCpedia install software, extensions, libraries.](http://www.gcpedia.gc.ca/wiki/Special:Version)
    * [GCconnex blog post on docker and gcconnex](https://gcconnex.gc.ca/blog/view/24394115/gcconnex-and-gccollab-development-environment) 
    * [INSTALL.MD on GitHub](https://github.com/gctools-outilsgc/gcconnex/blob/gcconnex/INSTALL.md)
* Security Compliance Stuff
    * [Compliance information for docker as it pertains to NIST 800-53 rev 4 (aka ITSG-33)](https://github.com/docker/ddc-opencontrol)
* Docker
    * [Automated builds - Docker Documentation](https://docs.docker.com/docker-cloud/builds/automated-build/) 
    * [Center of Internet Security (CIS) Docker 1.13.0 Benchmark - 2017-01-19](https://benchmarks.cisecurity.org/tools2/docker/CIS_Docker_1.13.0_Benchmark_v1.0.0.pdf)
    * [Dockercon 2017 Keynote](https://youtu.be/vE1iDPx6-Ok?t=2088). We start off this video where demo 1 begins.
    * [Docker's Official Blog](https://blog.docker.com/)
    * [Docker Cloud](https://docs.docker.com/docker-cloud/getting-started/intro_cloud/)
    * [Docker on github](https://github.com/docker/docker)
    * [Docker Hub](https://hub.docker.com/) contains official Docker images to build off of.
    * [Docker Machine](https://github.com/docker/machine). The Docker Machine is how we will deploy and manage our stack in the cloud.
    * [Docker Machine overview](Docker Machine Overview - Docker Documentation)
    * [Docker Machine Install](https://docs.docker.com/machine/install-machine/)
    * [Docker Newsletter Subscription](https://www.docker.com/newsletter-subscription)
    * [Docker Security Information](https://docs.docker.com/engine/security/security/). There are four major areas to consider when reviewing Docker security: the intrinsic security of the kernel and its support for namespaces and cgroups; the attack surface of the Docker daemon itself; loopholes in the container configuration profile, either by default, or when customized by users.
the “hardening” security features of the kernel and how they interact with containers.
    * [Docker Security Free E-book](http://www.oreilly.com/webops-perf/free/docker-security.csp). PS I hae this book. I will link to it better later.    
    * [Docker Security Scanning - Docker Documentation](https://docs.docker.com/docker-cloud/builds/image-scan/)
    * [Docker Swarm](https://github.com/docker/swarmkit). A toolkit for orchestrating distributed systems at any scale. It includes primitives for node discovery, raft-based consensus, task scheduling and more.
        * [Tutorial 1](https://rominirani.com/docker-swarm-tutorial-b67470cf8872#.w69zmvk6h)
    * [Manage sensitive data with Docker secrets](https://docs.docker.com/engine/swarm/secrets/)
    * [Security Best Practices for Building Docker Images - Linux Audit](https://linux-audit.com/security-best-practices-for-building-docker-images/)
    * [Understanding and Hardening Linux Containers](https://www.nccgroup.trust/us/our-research/understanding-and-hardening-linux-containers/)

    * [Multi-Server Minecraft Worlds with Docker](https://github.com/dave-tucker/minecraft-demo)
    * [How To Configure a Continuous Integration Testing Environment with Docker and Docker Compose on Ubuntu 14.04.](https://www.digitalocean.com/community/tutorials/how-to-configure-a-continuous-integration-testing-environment-with-docker-and-docker-compose-on-ubuntu-14-04). This gives a example of how to build testing into build process.
    * [Testing Strategies for Docker Containers](http://blog.terranillius.com/post/docker_testing/)
* Vagrant
    * [Vagrant downloads](Download - Vagrant by HashiCorp)
    * [Download vagrant box file locally from atlas and configuring it - Stack Overflow](https://stackoverflow.com/questions/28399324/download-vagrant-box-file-locally-from-atlas-and-configuring-it)
    * [Vagrant machine for doing MediaWiki work](https://www.mediawiki.org/wiki/MediaWiki-Vagrant)    * 
* Other
    * [The Atlassian Team Playbook](https://www.atlassian.com/team-playbook)    * 
    * [Government of Canada Cloud Adoption Strategy](https://www.canada.ca/en/treasury-board-secretariat/services/information-technology/cloud-computing/government-canada-cloud-adoption-strategy.html).
