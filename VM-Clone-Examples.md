## Cloning Examples
As of 1.2.5 there are certain scenarios that appear to work better than others. This document will lay out some examples that users have had success with. Substitute with your own folder/file names. 

### Cloning a Linux vm
Using Linux (vs Windows), features like `--datastore` and `--linked-clone` appear to work best. 

#### Simple clone
``` bash
knife vsphere vm clone --random-vmname --folder 'Templates/Linux' --template 'tmpl_centos7_x64' --dest-folder 'Infrastructure/Linux/Testing' --resource-pool 'Cluster-Name/Normal' --ccpu 1 --cram 1 --cspec 'cust_centos7_x64'
```

