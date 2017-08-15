If you have 2FA on your github account, you'll need an auth token to push your gitian sigs from within the deterministic build vagrant VM. So I tend to copy them into a clone of this repo on my local computer before pushing: 

`vagrant scp :/home/vagrant/gitian.sigs/v1.0.11 ~/Zcash/gitian.sigs/`
