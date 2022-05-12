# Deploy Changes to Production

```bash
# sh ubuntu@ec2-34-216-34-227.us-west-2.compute.amazonaws.com
# sudo su -
# cd canvas_deploymnet
# vim prod_env
# // add targets to deploy to line by line. press <i> to insert, and :wq to save changes
# ./parallel_deploy_prod_image.sh
```