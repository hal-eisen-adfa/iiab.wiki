On advice from Adam Holt in https://github.com/iiab/iiab/pull/4073

Just hit '3' (for a LARGE-sized IIAB install) when installing IIAB using the usual: curl iiab.io/install.txt | bash

Or, you want the test to begin with fewer interactive prompts, use curl iiab.io/fast.txt | bash which is equivalent to sudo iiab -f

OR... if you want the test to run rather instantly without apt updates, use curl iiab.io/risky.txt | bash which is equivalent to sudo iiab -r

Of course, start with a VM (or bare metal) that has at least 20 GB of disk AND 2 GB RAM to be safe!
Typically we do most of our testing on Ubuntu Server, but similar OS's are fine (e.g. Raspberry Pi OS, Debian, etc...)
About ~30 minutes later, if all goes well, you'll get to the final screen showing "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE" — and if so that's probably good enough, for now, as a quick smoke test / sanity test (:

-

mkdir /etc/iiab
curl https://raw.githubusercontent.com/iiab/iiab/refs/heads/master/vars/local_vars_large.yml > /etc/iiab/local_vars.yml
curl iiab.io/risky.txt | bash

curl iiab.io/risky.txt | bash -s 4073

-

HJE: I might want to make a Dockerfile to capture all this. I don't think I want to do it in GitHub Actions. Need to think more.
Thinking more about this, Docker probably isn't good enough because I doubt it can fake the wifi device for a full test. I'm going to need a proper VM. Do I want to use "cloud-init"? Probably need a cache so that any downloads necessary can happen lightning fast locally instead of hitting the WLAN.