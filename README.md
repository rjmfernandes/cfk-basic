# CFK Basic Example

- [CFK Basic Example](#cfk-basic-example)
  - [Disclaimer](#disclaimer)
  - [Intro](#intro)
  - [K8s](#k8s)
  - [CFK Operator](#cfk-operator)
  - [Deploy CP](#deploy-cp)
  - [Deploy Schema Regisry](#deploy-schema-regisry)
  - [Deploy Control Center](#deploy-control-center)
  - [Cleanup](#cleanup)

## Disclaimer

The code and/or instructions here available are **NOT** intended for production usage. 
It's only meant to serve as an example or reference and does not replace the need to follow actual and official documentation of referenced products.

## Intro

This is a small example of running locally a CP cluster with CFK.

## K8s

For quick setup:

```shell
kind create cluster --image kindest/node:v1.31.0
```

For installing dashboard:

```shell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml --context kind-kind
kubectl create serviceaccount -n kubernetes-dashboard admin-user
kubectl create clusterrolebinding -n kubernetes-dashboard admin-user --clusterrole cluster-admin --serviceaccount=kubernetes-dashboard:admin-user
token=$(kubectl -n kubernetes-dashboard create token admin-user)
echo $token
kubectl proxy
```

You should be able to access the dashboard using the token on: http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login 

You may need to wait a couple of seconds for dashboard to become available.

Let it run and open another terminal.

## CFK Operator

```shell
kubectl create namespace confluent
kubectl config set-context --current --namespace=confluent
helm repo add confluentinc https://packages.confluent.io/helm
helm repo update
helm upgrade --install operator confluentinc/confluent-for-kubernetes
```

Check the operator pod has started:

```shell
kubectl get pods --namespace confluent
```

## Deploy CP

Once the operator pod is ready we install our Confluent KRaft broker:

```shell
kubectl apply -f kraft.yaml
```

And wait for all pods (kraft and kafka) to be ready:

```shell
kubectl get pods --namespace confluent
```

Check topics listed include `demotopic`:

```shell
kubectl exec kafka-0 -- kafka-topics --bootstrap-server localhost:9092 --list
```

## Deploy Schema Regisry 

First let's deploy the Schema Registry:

```shell
kubectl apply -f schema-registry.yaml
```

Check the pods are ready:

```shell
kubectl get pods --namespace confluent
```

We create a schema config first:

```shell
kubectl apply -f demo-schema.yaml
```

Next we apply to the value of the originally created topic `demotopic`:

```shell
kubectl apply -f demotopic-value-schema.yaml
```

Now we can check the schema for our topic:

```shell
kubectl exec schemaregistry-0 -- curl -s http://localhost:8081/subjects/demotopic-value/versions/latest | jq '.schema|fromjson[]'
```

## Deploy Control Center

For deploying C3:

```shell
kubectl apply -f control-center.yaml
```

Check the pods are ready:

```shell
kubectl get pods --namespace confluent
```

Now we can forward the port of Control Center Next Generation:

```shell
kubectl -n confluent port-forward controlcenter-ng-0 9021:9021 > /dev/null 2>&1 &
```

And then open http://localhost:9021 and check topic `demotopic` is listed with corresponding schema.

## Cleanup

```shell
kind delete cluster 
```