Description: A compilation of tasks useful for the operation and maintenance of enterprise canvas.

Please feel free to add any useful documentation!


# Logging into Deployment Box (EC2: Enterprise Canvas)

**Description**: Task walks user through the process of logging into the Deployment box for enterprise canvas.

**Requirements**:
User SSH Key added to Deployment Box


**Steps**:
1. Add deploy box to your ssh config by adding the following to `~/.ssh/config`

```bash
Host canvas-deploy
    HostName ec2-34-216-34-227.us-west-2.compute.amazonaws.com
    User ubuntu

```

2. ssh into the box by running
```bash
ssh canvas-deploy
```


# Republish Noun to Event Pipeline

**Description**: Task walks user through the process of re-publishing a noun to the Event Pipeline.

**Requirements**:
[Login into box](#logging-into-deployment-box-ec2-enterprise-canvas)

**Steps**:

1. Login to desired partner instance

```bash
sudo su -
cd canvas_deployment
./canvas_ssh.py <partner-cluster> <node id>
```
>If you're not sure of the cluster name, simply run `./canvas_ssh.py` without any arguments


2. Enter the docker container
```bash
sudo su -
cd canvas-docker
docker exec -it canvasdocker_web_1 bash
```

3. Enter the Ruby on Rails console
```bash
rails c
```

4. Republish Noun to the Event Pipeline by re-saving it

> Below is an example of republishing an `Enrollment` noun.

```irb
enrollment = Enrollment.find user_id: <user-id>
enrollment.save