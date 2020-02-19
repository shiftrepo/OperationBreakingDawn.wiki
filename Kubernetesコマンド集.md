

### サービスとポート一覧

~~~
[root@node1 skaffold_edi]# kubectl get svc --all-namespaces
NAMESPACE     NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                                        AGE
default       kubernetes             ClusterIP   10.233.0.1      <none>        443/TCP                                        20d
kube-system   coredns                ClusterIP   10.233.0.3      <none>        53/UDP,53/TCP,9153/TCP                         20d
kube-system   kubernetes-dashboard   ClusterIP   10.233.56.56    <none>        443/TCP                                        20d
nextcloud     app                    NodePort    10.233.63.108   <none>        80:30080/TCP                                   20d
nextcloud     db                     ClusterIP   10.233.3.42     <none>        3306/TCP                                       20d
nextcloud     redis                  ClusterIP   10.233.44.126   <none>        6379/TCP                                       20d
proposal      postgres               NodePort    10.233.13.43    <none>        5432:31273/TCP                                 6d1h
shift         neo4j-cp               ClusterIP   10.233.50.90    <none>        8080/TCP                                       162m
shift         neo4j-np               NodePort    10.233.33.201   <none>        80:30088/TCP                                   162m
shift         neo4j-stateful-db-np   NodePort    10.233.9.180    <none>        7473:30073/TCP,7474:30074/TCP,7687:30087/TCP   163m
~~~

## kustomizeがkubectlに統合された

不親切なkustomizeの設定方法をいちいち思い出さなくて良くなった。

~~~
kubectl kustomize dir/ のようにして、カスタマイズしたマニフェストを標準出力に出す
kubectl apply -k dir/ のようにして、カスタマイズしたマニフェストを即座に適用する
~~~
