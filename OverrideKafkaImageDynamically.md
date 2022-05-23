During development process, you might want to deploy your own Kafka image for testing. This wiki is a workable method to 
do this job.

## Prerequisites
1. An OSD is deployed using kas-installer. This OSD can be listed with `ocm` command:
```
> ocm list cluster
ID                                NAME                          API URL                                                     OPENSHIFT_VERSION   PRODUCT ID      CLOUD_PROVIDER  REGION ID       STATE
1s94hivl6n6kuki40rh4o3huni11k9s3  lukchen-osd                   https://api.lukchen-osd.qlny.s1.devshift.org:6443           4.10.12             osd             aws             us-east-1       ready
```

2. Kafka is deployed onto the OSD.
```
> kubectl get pods -n kafka-ca2a7m2f61gurg1o3h00
NAME                                          READY   STATUS    RESTARTS        AGE
lukchen-osd-admin-server-64574ff4c4-h24b5     1/1     Running   1               4d23h
lukchen-osd-canary-6ffc9fd4fb-j4q72           1/1     Running   2               4d23h
lukchen-osd-kafka-0                           1/1     Running   4 (5m49s ago)   3d20h
lukchen-osd-kafka-1                           1/1     Running   4 (5m24s ago)   3d20h
lukchen-osd-kafka-2                           1/1     Running   4 (5m43s ago)   3d20h
lukchen-osd-kafka-exporter-5774987b6f-4962p   1/1     Running   3 (6m33s ago)   4d23h
lukchen-osd-zookeeper-0                       1/1     Running   2 (6m36s ago)   3d20h
lukchen-osd-zookeeper-1                       1/1     Running   2 (6m36s ago)   3d20h
lukchen-osd-zookeeper-2                       1/1     Running   1               3d20h
```

3. install `podman` or `docker` (for M1 chip MAC users, `docker` might be a better choice because `podman` needs some workaround to 
run command in x86 container. See [here](https://github.com/containers/podman/issues/12144))

4. The targeting jar file is ready. ex: `kafka-quotas-plugin.jar`, `group-authorizer.jar`, ...

## Creating a new Kafka image
1. run an image in the container with RHOSAK Kafka image
```
podman run -it quay.io/mk-ci-cd/kafka-30@sha256:832a1a80a9cd1a36eceb98fa331e3f450de8f9137d02490dce1df3e5ce23eb9b /bin/bash
```
2. get the above container ID
```
podman ps --all | grep mk-ci-cd
```
3. replace the jar in the container with the testing one
```
podman cp target/kafka-quotas-plugin.jar CONTAINER_ID:/opt/kafka/libs/
```
4. commit the change to a new image
```
> podman container commit CONTAIN_ID
NEW_IMAGE_ID
```
5. tag the image
```
podman tag NEW_IMAGE_ID quay.io/lukchen/kafka:rhosak
```
6. push the image (you might need to login to quay.io first)
```
podman login quay.io
podman push quay.io/lukchen/kafka:rhosak
```

## Overriding the kafka image
Override the kafka image in subscription yaml
```
> oc edit  subscription -n  redhat-kas-fleetshard-operator kas-fleetshard-operator-sub
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  ...
spec:
  config:
    env:
    # add a IMAGE_KAFKA env key and value point to the image postion created above
    - name: IMAGE_KAFKA
      value: quay.io/lukchen/kafka@sha256:NEW_IMAGE_ID
```
