# ansible-ex

this repo is my final ansibl excersice repo- first ill discause about prons and cons of ansible compared to AMI  images,

than im inviting you to check for the playbooks and roles;

## pros of ansible
1. easy for new setups- let say we need to change some methods on our servers, that will a lot easier if we will only

need to change our playbook and run it; using AMI we will need to create new ec2, abstract AMI image for it and use it for the new versions

2. better maintence for larger invironments- its easier using inventories to manage our all kind of servers and services

## pros of AMI (ansible cons)
1. ansible setup can take dozen of minutes even hours- AMI images fits for smaller environments

further reading https://stackoverflow.com/questions/61800774/why-should-i-use-ansible-if-i-can-use-image-to-deploy-a-system
