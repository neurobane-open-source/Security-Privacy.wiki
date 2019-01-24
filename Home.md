# **Welcome to the Neurobane Opensource Security-Privacy wiki!**
# _This is the start of my contribution to the open source community, and hopefully others will follow._
***


## The first project we will be working on is one that has already been done before, even by myself, however not easily. Lets start with some background.

### Anyone with any knowledge of cyber security/privacy is most likely familiar with the Tor Project, and probably the Tails operating system as well. If you have ever used Tails you will find one of its key features to be a wipe of the entire filesystem on shut down. They have gone about this many different ways through the years, some very fast but not effective, some effective but very slow. The method they have worked towards is both very fast, and just as effective. It's surprisingly one of the more simple concepts the they have utilized as well. 

### It relies for the most part on a configuration that was built into the Linux Kernel long ago, called memory poisoning. Sometimes this feature is enabled by default in a lot of Kernel configs nowadays, but still it can not wipe the whole file system if the the system shuts down in the default fashion. Memory poisoning wipes all freed memory on shutdown, the problem is with the normal shutdown config for lets say Debian, not all of the memory is freed. This leaves a small trace of untold data behind that could theoretically be compromising.

### Notice I said theoretically. This is because this feature was most important in the days of the cold boot attack which is now more a thing of the past. Still I do not doubt more modern extraction methods are in the works, or will be in the future. My reasoning for this is that The Tor Project still sees this as a very important security feature, and are always working to improve it. As well Whonix OS was very interested in implementing this feature in their testing distro, that is one thing this project hopes to accomplish in the near future. 

### The way this works in tails is quite simple really, for the most part it runs some service scripts that when the shutdown process is initiated the system kexecs into a new kernel allowing the the entire filesystem to be freed on shutdown, allowing the memory poisoning configuration to be most effective. The Tails team states this is just as effective as any wipe they have ever used at the very least, so if you trust Tails you trust this method in practice. I trust it compared to the alternatives which I will specify

### This process is still being currently maintained as of November 2018, so unlike the sdmem, and memtest64 approaches among others, this one is still trusted and maintained by Tails developers, and therefore trusted by the Tor Project as whole. If you do not trust those opinions of those developers I have no more reliable source aside from the academic references Tails provides in their Docs which I will link to.

### Keep in mind this is a project I mostly worked on for fun sum many months ago, so I'm a little rusty on the docs, I am refreshing as I am writing this, so bear with me if I mistype a thing or two, I will provide the official docs here, as well as on the readme page for your own reference. In a document titled "Memory Erasure" in the Tails docs the exact procedure for implementing this, as well as all required scrips, well for Gnome on Debian at least, we will worry about porting it later on. If you read this document you will find it is quite vague in a sense, nonetheless everything needed is provided. The docs for this project are gonna be one of its key features for the reason that the documentation Tails released is definitely for the more tech savvy for your average user looking into personal privacy.

### If you are not familiar systemd services, kexec commands, kernel configuration, the Watchdog service, I could go on, you will find yourself looking at a page full of links to scripts with no idea where to put them, how they work, or what they even do. As well most of the kernel features are only explained in links to old academic, cryptography, and forums that take some detective work to find the required information. Though I've looked and it seems to be one of the only ways to gather that information. I aim to use the documentation in this project to gather this information, and present it in a more straight forward, readable manner. I aim to explain every process taken to build the wipe system, as well how to test it. I aim to make this wonderful mass of information Tails has provided us with, and make it easy to follow for even a beginner. 


## Before we proceed let me share the resources I have been, and will reference.

### * [Memory Erasure Instructions From Tails](https://tails.boum.org/contribute/design/memory_erasure/)
### * [Kernel Hardening From Tails](https://tails.boum.org/contribute/design/kernel_hardening/)
### * [Academic Text On Memory Poisoning](https://outflux.net/blog/archives/2016/09/30/security-things-in-linux-v4-6/)