**Description**:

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