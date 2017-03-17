First, go to the VM instances page in compute engine


https://developers.google.com/identity/protocols/application-default-credentials?hl=en_US
create a new service account. 
make sure that's the account associated with the vm instance

support external ip addresses
https://cloud.google.com/compute/docs/configure-instance-ip-addresses

make sure the firewall will allow ipython notebook connections (https://cloud.google.com/compute/docs/networking#firewalls)
gcloud compute firewall-rules create allow-http --description "Incoming http allowed." --allow tcp:8889 --format json

