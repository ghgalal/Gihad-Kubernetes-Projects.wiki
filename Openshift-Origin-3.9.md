Installation problems that I faced while installing OCP Origin on GCP Compute Engine

###  Problem 1: SSH issues
I faced the following error whenever I tried to SSH from one VM instance to another:

> debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password

Also if you try to run the cluster deployment, you will get this error
> fatal: [openshift-master]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh: Warning: Permanently added 'openshift-master,10.142.0.4' (ECDSA) to the list of known hosts.\r\nPermission denied (publickey,gssapi-keyex,gssapi-with-mic).\r\n", "unreachable": true}

SSH is required for the installation to work, so I did the following

1. I had one user for all the machines that I am using and I ran the following command to generate a new key for the logged in user. That command will generate a key in the default location ~/.ssh/id_rsa.pub and ~/.ssh/id_rsa
* ssh-keygen

2. cat ~/.ssh/id_rsa.pub and copy the who key 

3. Go to the other VMs on GCP console and edit and add the SSH key to the instance metadata. You can also follow the instructions on GCP documentation if you want to use gcloud CLI (https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys)
