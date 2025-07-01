Unlike rpm-ostree, with bootc rpm packages can't be layered [insert link to the bootc issue]. For extending the T2-Atomic bootc images, you have lots of options.
## Install flatpaks
Use flathub.org or the cli flatpak tool (flatpak search [term]) to install the flatpak version of many common GUI apps. for cli tools, see the systemd-sysext section below.
## Install systemd extensions (systemd-sysext)
travier of the Fedora team has published [a wonderful repository](https://travier.github.io/fedora-sysexts/) of sysexts, easily installed on T2-Atomic (bootc). See the initial setup and install instructions there. 
## Create your own bootc image derived FROM T2-Atomic images
In your own containerfiles, use FROM ghcr.io/kansei-os/t2-atomic-[tktk images aren't ready], and build your own image from there. If you'd like an easy template for setting this up on github using github actions, you can create a repo from this Universal Blue template https://github.com/ublue-os/image-template --the same one used to start T2-Atomic (bootc). You'll still benefit from improvements in those base images, such as future enhanced hardware support or bugfixes specific to T2 Macs.