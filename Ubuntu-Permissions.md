For Ubuntu 10.10 this is what I did, and I suspect this is the appropriate way to handle it for every linux distribution (substituting the admin group for whatever group it is on your boxen)

```bash

cd /usr/local

sudo chgrp -R admin bin games include lib sbin share src
sudo chmod -R g+rw bin games include lib sbin share src

```
 (not sure where to put this info, so I stuck it here)
