### 1、Pod

如果在生产环境中运行的都是独立的单体服务，那么 Container (容器) 也就够用了，但是在实际的生产环境中，维护着大规模的集群和各种不同的服务，服务之间往往存在着各种各样的关系。而这些关系的处理，才是手动管理最困难的地方。

**Pod** 是我们将要创建的第一个 k8s 资源，也是可以在 Kubernetes 中创建和管理的、最小的可部署的计算单元。在了解 `pod` 和 `container` 的区别之前，我们可以先创建一个简单的 pod 试试，

我们先创建 `nginx.yaml` 文件，编写一个可以创建 `nginx` 的 Pod。
```yaml
# nginx.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx-container
      image: nginx
```
其中 `kind` 表示我们要创建的资源是 `Pod` 类型， `metadata.name` 表示要创建的 pod 的名字，这个名字需要是唯一的。 `spec.containers` 表示要运行的容器的名称和镜像名称。镜像默认来源 `DockerHub`。
我们运行第一条 k8s 命令 `kubectl apply -f nginx.yaml` 命令来创建 `nginx` Pod。
![](images/Pasted%20image%2020261013143432.png)
最后通过 `kubectl port-forward nginx-pod 4000:80` 命令将 `nginx` 默认的 `80` 端口映射到本机的 `4000` 端口，打开浏览器或者 `curl` 来访问 `http://127.0.0.1:4000` , 查看是否成功访问 `nginx` 默认页面！
![](images/Pasted%20image%2020261013143938.png)


![](images/Pasted%20image%2020261013143951.png)
```bash
kubectl exec -it nginx-pod -- /bin/bashecho "hello kubernetes by nginx!" > /usr/share/nginx/html/index.htmlkubectl port-forward nginx-pod 4000:80
```
最后可以通过浏览器或者 `curl` 来访问 `http://127.0.0.1:4000` , 查看是否成功启动 `nginx` 和返回字符串 `hello kubernetes by nginx!`。![](images/Pasted%20image%2020261013144327.png)
#### Pod 与 Container 的不同

回到 `pod` 和 `container` 的区别，我们会发现刚刚创建出来的资源如下图所示，在最内层是我们的服务 `nginx`，运行在 `container` 容器当中， `container` (容器) 的本质是进程，而 `pod` 是管理这一组进程的资源。
![](images/Pasted%20image%2020261013144357.png)
所以自然 `pod` 可以管理多个 `container`，在某些场景例如服务之间需要文件交换(日志收集)，本地网络通信需求(使用 localhost 或者 Socket 文件进行本地通信)，在这些场景中使用 `pod` 管理多个 `container` 就非常的推荐。而这，也是 k8s 如何处理服务之间复杂关系的第一个例子，如下图所示：
![](images/Pasted%20image%2020261013144444.png)
#### pod其他命令
我们可以通过 `logs` 或者 `logs -f` 命令查看 pod 日志，可以通过 `exec -it` 进入 pod 或者调用容器命令，通过 `delete pod` 或者 `delete -f nginx.yaml` 的方式删除 pod 资源。这里可以看到 [kubectl 所有命令](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)。
```bash
kubectl logs --follow nginx-pod
                              
kubectl exec nginx-pod -- ls

kubectl delete pod nginx
# pod "nginx" deleted

kubectl delete -f nginx.yaml
# pod "nginx" deleted
```
最后，根据我们在 `container` 的那节构建的 `hellok8s:v1` 的镜像，同时参考 `nginx` pod 的资源定义，你能独自编写出 `hellok8s:v1` Pod 的资源文件吗？并通过 `port-forward` 到本地的 `3000` 端口进行访问，最终得到字符串 `[v1] Hello, Kubernetes!`。
![](images/Pasted%20image%2020261013145505.png)


### Deployment
在生产环境中，我们基本上不会直接管理 pod，我们需要 `kubernetes` 来帮助我们来完成一些自动化操作，例如自动扩容或者自动升级版本。可以想象在生产环境中，我们手动部署了 10 个 `hellok8s:v1` 的 pod，这个时候我们需要升级成 `hellok8s:v2` 版本，我们难道需要一个一个的将 `hellok8s:v1` 的 pod 手动升级吗？

这个时候就需要我们来看 `kubeates` 的另外一个资源 `deployment`，来帮助我们管理 pod。
### 扩容

首先可以创建一个 `deployment.yaml` 的文件。来管理 `hellok8s` pod。
```bash
apiVersion: apps/v1 # Kubernetes API 版本，Deployment 属于 apps API 组
kind: Deployment # 资源类型，表示创建 Deployment 控制器
metadata:
  name: hellok8s-deployment # Deployment 名称
spec:
  replicas: 1 # 副本数量，表示希望 Kubernetes 始终保持 1 个 Pod 运行
  selector:
    matchLabels:
      app: hellok8s # 选择拥有 app=hellok8s 标签的 Pod
  template: # Pod 模板，Deployment 根据模板创建 Pod
    metadata:
      labels:
        app: hellok8s # 给 Pod 添加标签，需要和 selector.matchLabels 保持一致
    spec:
      containers:
        - name: hellok8s-container # 容器名称
          image: hellok8s:v1 # 容器使用的镜像
```
其中 `kind` 表示我们要创建的资源是 `deployment` 类型， `metadata.name` 表示要创建的 deployment 的名字，这个名字需要是**唯一**的。

`template` 的内容是用来定义 `pod` 资源的，你会发现和作业一：Hellok8s Pod 资源的定义是差不多的，唯一的区别是我们需要加上 `metadata.labels` 来和上面的 `selector.matchLabels` 对应起来。来表明 pod 是被 deployment 管理，不用在`template` 里面加上 `metadata.name` 是因为 deployment 会主动为我们创建 pod 的唯一`name`。

接下来输入下面的命令，可以创建 `deployment` 资源。通过 `get` 和 `delete pod` 命令，我们会初步感受 deployment 的魅力。**每次创建的 pod 名称都会变化，某些命令记得替换成你的 pod 的名称**
![](images/Pasted%20image%2020261013152804.png)
我们会发现一个有趣的现象，当手动删除一个 `pod` 资源后，deployment 会自动创建一个新的 `pod`，这和我们之前手动创建 pod 资源有本质的区别！这代表着当生产环境管理着成千上万个 pod 时，我们不需要关心具体的情况，只需要维护好这份 `deployment.yaml` 文件的资源定义即可。

接下来我们通过自动扩容来加深这个知识点，当我们想要将 `hellok8s:v1` 的资源扩容到 3 个副本时，只需要将 `replicas` 的值设置成 3，接着重新输入 `kubectl apply -f deployment.yaml` 即可。如下所示：
![](images/Pasted%20image%2020261013152939.png)

可以在 `kubectl apply` 之前通过新建窗口执行 `kubectl get pods --watch` 命令来观察 pod 启动和删除的记录，想要减少副本数时也很简单，你可以尝试将副本数随意增大或者缩小，再通过 `watch` 来观察它的状态。
![](images/Pasted%20image%2020261013160158.png)

#### 升级版本

我们接下来尝试将所有 `v1` 版本的 `pod` 升级到 `v2` 版本。首先我们需要构建一份 `hellok8s:v2` 的版本镜像。唯一的区别就是字符串替换成了 `[v2] Hello, Kubernetes!`。

```go
package main

import (
	"io"
	"net/http"
)

func hello(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "[v2] Hello, Kubernetes!")
}

func main() {
	http.HandleFunc("/", hello)
	http.ListenAndServe(":3000", nil)
}
```

```bash
docker build . -t hellok8s:v2

minikube image load hellok8s:v2
```
v2 deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hellok8s-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hellok8s
  template:
    metadata:
      labels:
        app: hellok8s
    spec:
      containers:
        - image: guangzhengli/hellok8s:v2
          name: hellok8s-container
```
```bash
kubectl apply -f deployment.yaml
# deployment.apps/hellok8s-deployment configured

kubectl get pods                
# NAME                                   READY   STATUS    RESTARTS   AGE
# hellok8s-deployment-66799848c4-kpc6q   1/1     Running   0          3s
# hellok8s-deployment-66799848c4-pllj6   1/1     Running   0          3s
# hellok8s-deployment-66799848c4-r7qtg   1/1     Running   0          3s

kubectl port-forward hellok8s-deployment-66799848c4-kpc6q 3000:3000
# Forwarding from 127.0.0.1:3000 -> 3000
# Forwarding from [::1]:3000 -> 3000

# open another terminal
curl http://localhost:3000
# [v2] Hello, Kubernetes!
```
![](images/Pasted%20image%2020261013163354.png)

#### Rolling Update(滚动更新)
如果我们在生产环境上，管理着多个副本的 `hellok8s:v1` 版本的 pod，我们需要更新到 `v2` 的版本，像上面那样的部署方式是可以的，但是也会带来一个问题，就是所有的副本在同一时间更新，这会导致我们 `hellok8s` 服务在短时间内是不可用的，因为所有 pod 都在升级到 `v2` 版本的过程中，需要等待某个 pod 升级完成后才能提供服务。

这个时候我们就需要滚动更新 (rolling update)，在保证新版本 `v2` 的 pod 还没有 `ready` 之前，先不删除 `v1` 版本的 pod。
在 deployment 的资源定义中, `spec.strategy.type` 有两种选择:

- **RollingUpdate:** 逐渐增加新版本的 pod，逐渐减少旧版本的 pod。
- **Recreate:** 在新版本的 pod 增加前，先将所有旧版本 pod 删除。

大多数情况下我们会采用滚动更新 (RollingUpdate) 的方式，滚动更新又可以通过 `maxSurge` 和 `maxUnavailable` 字段来控制升级 pod 的速率，具体可以详细看[官网定义](https://kubernetes.io/zh-cn/docs/concepts/workloads/controllers/deployment/)。：
```bash
kubectl rollout undo deployment hellok8s-deployment

kubectl get pods                                    
# NAME                                   READY   STATUS    RESTARTS   AGE
# hellok8s-deployment-77bffb88c5-cvm5c   1/1     Running   0          39s
# hellok8s-deployment-77bffb88c5-lktbl   1/1     Running   0          41s
# hellok8s-deployment-77bffb88c5-nh82z   1/1     Running   0          37s

kubectl describe pod hellok8s-deployment-77bffb88c5-cvm5c
# Image: guangzhengli/hellok8s:v1
```
![](images/Pasted%20image%2020261013164253.png)
除了上面的命令，还可以用 `history` 来查看历史版本，`--to-revision=2` 来回滚到指定版本。
```bash
kubectl rollout history deployment hellok8s-deployment
kubectl rollout undo deployment/hellok8s-deployment --to-revision=2
```
接着设置 `strategy=rollingUpdate` , `maxSurge=1` , `maxUnavailable=1` 和 `replicas=3` 到 deployment.yaml 文件中。这个参数配置意味着最大可能会创建 4 个 hellok8s pod (replicas + maxSurge)，最小会有 2 个 hellok8s pod 存活 (replicas - maxUnavailable)。
```yaml
apiVersion: apps/v1 # Kubernetes API 版本，Deployment 属于 apps API 组
kind: Deployment # 资源类型，表示创建 Deployment 控制器
metadata:
  name: hellok8s-deployment # Deployment 名称
spec:
  strategy:  # 更新策略
      rollingUpdate: #  使用滚动更新策略
        maxSurge: 1  # 最多允许超出replicas数量多少个pod 3+1=4
        maxUnavailable: 1 # 更新过程中，最多允许多少个 Pod 不可用。
  replicas: 3 # 副本数量，表示希望 Kubernetes 始终保持 1 个 Pod 运行
  selector:
    matchLabels:
      app: hellok8s # 选择拥有 app=hellok8s 标签的 Pod
  template: # Pod 模板，Deployment 根据模板创建 Pod
    metadata:
      labels:
        app: hellok8s # 给 Pod 添加标签，需要和 selector.matchLabels 保持一致
    spec:
      containers:
        - name: hellok8s-container # 容器名称
          image: hellok8s:v2 # 容器使用的镜像
```
![](images/Pasted%20image%2020261013165255.png)
####  存活探针 (livenessProb)

> 存活探测器来确定什么时候要重启容器。 例如，存活探测器可以探测到应用死锁（应用程序在运行，但是无法继续执行后面的步骤）情况。 重启这种状态下的容器有助于提高应用的可用性，即使其中存在缺陷。-- [LivenessProb](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

在生产中，有时候因为某些 bug 导致应用死锁或者线程耗尽了，最终会导致应用无法继续提供服务，这个时候如果没有手段来自动监控和处理这一问题的话，可能会导致很长一段时间无人发现。[kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/) 使用存活探测器 (livenessProb) 来确定什么时候要重启容器。

接下来我们写一个 `/healthz` 接口来说明 `livenessProb` 如何使用。 `/healthz` 接口会在启动成功的 15s 内正常返回 200 状态码，在 15s 后，会一直返回 500 的状态码。
```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"time"
)

func hello(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "[v2] Hello, Kubernetes!")
}

func main() {
	started := time.Now()
	http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		duration := time.Since(started)
		if duration.Seconds() > 15 {
			w.WriteHeader(500)
			w.Write([]byte(fmt.Sprintf("error: %v", duration.Seconds())))
		} else {
			w.WriteHeader(200)
			w.Write([]byte("ok"))
		}
	})

	http.HandleFunc("/", hello)
	http.ListenAndServe(":3000", nil)
}
```
构建镜像 Dockerfile不用修改
```bash
docker build . -t hellok8s:liveness
minikube image load hellok8s:liveness
```
最后编写 deployment 的定义，这里使用存活探测方式是使用 HTTP GET 请求，请求的是刚才定义的 `/healthz` 接口，`periodSeconds` 字段指定了 kubelet 每隔 3 秒执行一次存活探测。 `initialDelaySeconds` 字段告诉 kubelet 在执行第一次探测前应该等待 3 秒。如果服务器上 `/healthz` 路径下的处理程序返回成功代码，则 kubelet 认为容器是健康存活的。 如果处理程序返回失败代码，则 kubelet 会杀死这个容器并将其重启。
```yaml
apiVersion: apps/v1 # Kubernetes API 版本，Deployment 属于 apps API 组
kind: Deployment # 资源类型，表示创建 Deployment 控制器
metadata:
  name: hellok8s-deployment # Deployment 名称
spec:
  strategy:  # 更新策略
      rollingUpdate: #  使用滚动更新策略
        maxSurge: 1  # 最多允许超出replicas数量多少个pod 3+1=4
        maxUnavailable: 1 # 更新过程中，最多允许多少个 Pod 不可用。
  replicas: 3 # 副本数量，表示希望 Kubernetes 始终保持 1 个 Pod 运行
  selector:
    matchLabels:
      app: hellok8s # 选择拥有 app=hellok8s 标签的 Pod
  template: # Pod 模板，Deployment 根据模板创建 Pod
    metadata:
      labels:
        app: hellok8s # 给 Pod 添加标签，需要和 selector.matchLabels 保持一致
    spec:
      containers:
        - name: hellok8s-container # 容器名称
          image: hellok8s:liveness # 容器使用的镜像
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 3 # 第一次探针延时时间
            periodSeconds: 3  # 每隔3s执行一次探针
```

![](images/Pasted%20image%2020261013170957.png)

#### 就绪探针 (readiness)

> 就绪探测器可以知道容器何时准备好接受请求流量，当一个 Pod 内的所有容器都就绪时，才能认为该 Pod 就绪。 这种信号的一个用途就是控制哪个 Pod 作为 Service 的后端。 若 Pod 尚未就绪，会被从 Service 的负载均衡器中剔除。-- [ReadinessProb](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

在生产环境中，升级服务的版本是日常的需求，这时我们需要考虑一种场景，即当发布的版本存在问题，就不应该让它升级成功。kubelet 使用就绪探测器可以知道容器何时准备好接受请求流量，当一个 pod 升级后不能就绪，即不应该让流量进入该 pod，在配合 `rollingUpate` 的功能下，也不能允许升级版本继续下去，否则服务会出现全部升级完成，导致所有服务均不可用的情况。

这里我们将应用的 `/healthz` 接口直接设置成返回 500 状态码，代表该版本是一个有问题的版本。

```go
package main

import (
	"io"
	"net/http"
)

func hello(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "[v2] Hello, Kubernetes!")
}

func main() {
	http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
			w.WriteHeader(500)
	})

	http.HandleFunc("/", hello)
	http.ListenAndServe(":3000", nil)
}

```
接着编写 deployment 资源文件，[Probe](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.25/#probe-v1-core) 有很多配置字段，可以使用这些字段精确地控制就绪检测的行为：

- `initialDelaySeconds`：容器启动后要等待多少秒后才启动存活和就绪探测器， 默认是 0 秒，最小值是 0。
- `periodSeconds`：执行探测的时间间隔（单位是秒）。默认是 10 秒。最小值是 1。
- `timeoutSeconds`：探测的超时后等待多少秒。默认值是 1 秒。最小值是 1。
- `successThreshold`：探测器在失败后，被视为成功的最小连续成功数。默认值是 1。 存活和启动探测的这个值必须是 1。最小值是 1。
- `failureThreshold`：当探测失败时，Kubernetes 的重试次数。 对存活探测而言，放弃就意味着重新启动容器。 对就绪探测而言，放弃意味着 Pod 会被打上未就绪的标签。默认值是 3。最小值是 1。
```yaml
apiVersion: apps/v1 # Kubernetes API 版本，Deployment 属于 apps API 组
kind: Deployment # 资源类型，表示创建一个 Deployment 控制器
metadata:
  name: hellok8s-deployment # Deployment 名称
spec:
  strategy: # Deployment 更新策略配置
    rollingUpdate: # 滚动更新策略，逐步替换旧 Pod
      maxSurge: 1 # 更新过程中最多允许额外创建 1 个 Pod（超过 replicas 数量）
      maxUnavailable: 1 # 更新过程中最多允许 1 个 Pod 不可用
  replicas: 3 # Pod 副本数量，表示期望同时运行 3 个 Pod
  selector: # Deployment 管理 Pod 的选择器
    matchLabels:
      app: hellok8s # 选择具有 app=hellok8s 标签的 Pod
  template: # Pod 模板，Deployment 根据该模板创建 Pod
    metadata:
      labels:
        app: hellok8s # 给创建出来的 Pod 添加标签，必须和 selector.matchLabels 保持一致
    spec: # Pod 的具体配置
      containers: # 容器列表
        - image: guangzhengli/hellok8s:bad # 容器使用的镜像地址和版本标签
          name: hellok8s-container # 容器名称
          readinessProbe: # 就绪探针，用于判断 Pod 是否可以接收流量
            httpGet: # 使用 HTTP 请求方式检测服务健康状态
              path: /healthz # 健康检查接口路径
              port: 3000 # 健康检查访问的容器端口
            initialDelaySeconds: 1 # 容器启动后等待 1 秒再开始第一次探测
            successThreshold: 5 # 连续成功 5 次后，才认为 Pod 已经 Ready
```
![](images/Pasted%20image%2020261013172436.png)
#### Service

经过前面几节的练习，可能你会有一些疑惑：

- 为什么 pod 不就绪 (Ready) 的话，`kubernetes` 不会将流量重定向到该 pod，这是怎么做到的？
- 前面访问服务的方式是通过 `port-forword` 将 pod 的端口暴露到本地，不仅需要写对 pod 的名字，一旦 deployment 重新创建新的 pod，pod 名字和 IP 地址也会随之变化，如何保证稳定的访问地址呢？。
- 如果使用 deployment 部署了多个 Pod 副本，如何做负载均衡呢？

`kubernetes` 提供了一种名叫 `Service` 的资源帮助解决这些问题，它为 pod 提供一个稳定的 Endpoint。Service 位于 pod 的前面，负责接收请求并将它们传递给它后面的所有pod。一旦服务中的 Pod 集合发生更改，Endpoints 就会被更新，请求的重定向自然也会导向最新的 pod。
####  ClusterIP

我们先来看看 `Service` 默认使用的 `ClusterIP` 类型，首先做一些准备工作，在之前的 `hellok8s:v2` 版本上加上返回当前服务所在的 `hostname` 功能，升级到 `v3` 版本。

```yaml
apiVersion: apps/v1 # Kubernetes API 版本，Deployment 属于 apps API 组
kind: Deployment # 资源类型，表示创建一个 Deployment 控制器
metadata:
  name: hellok8s-deployment # Deployment 名称
spec:
  strategy: # Deployment 更新策略配置
    rollingUpdate: # 滚动更新策略，逐步替换旧 Pod
      maxSurge: 1 # 更新过程中最多允许额外创建 1 个 Pod（超过 replicas 数量）
      maxUnavailable: 1 # 更新过程中最多允许 1 个 Pod 不可用
  replicas: 3 # Pod 副本数量，表示期望同时运行 3 个 Pod
  selector: # Deployment 管理 Pod 的选择器
    matchLabels:
      app: hellok8s # 选择具有 app=hellok8s 标签的 Pod
  template: # Pod 模板，Deployment 根据该模板创建 Pod
    metadata:
      labels:
        app: hellok8s # 给创建出来的 Pod 添加标签，必须和 selector.matchLabels 保持一致
    spec: # Pod 的具体配置
      containers: # 容器列表
        - image: hellok8s:v3 # 容器使用的镜像地址和版本标签
          name: hellok8s-container # 容器名称
          readinessProbe: # 就绪探针，用于判断 Pod 是否可以接收流量
            httpGet: # 使用 HTTP 请求方式检测服务健康状态
              path: /healthz # 健康检查接口路径
              port: 3000 # 健康检查访问的容器端口
            initialDelaySeconds: 1 # 容器启动后等待 1 秒再开始第一次探测
            successThreshold: 5 # 连续成功 5 次后，才认为 Pod 已经 Ready
```

接下来是 `Service` 资源的定义，我们使用 `ClusterIP` 的方式定义 Service，通过 `kubernetes` 集群的内部 IP 暴露服务，当我们只需要让集群中运行的其他应用程序访问我们的 pod 时，就可以使用这种类型的Service。首先创建一个 service-hellok8s-clusterip.yaml 文件。
```yaml
apiVersion: v1 # Kubernetes API 版本，Service 属于核心 API 组 v1
kind: Service # 资源类型，表示创建一个 Service 服务
metadata:
  name: service-hellok8s-clusterip # Service 名称
spec:
  type: ClusterIP # Service 类型，ClusterIP 表示只在集群内部提供访问
  selector: # Service 使用标签选择器关联后端 Pod
    app: hellok8s # 选择带有 app=hellok8s 标签的 Pod 作为流量目标
  ports: # Service 暴露的端口配置
    - port: 3000 # Service 对外提供的端口（集群内部访问 Service 的端口）
      targetPort: 3000 # 转发到 Pod 容器的端口
```
![](images/Pasted%20image%2020261013175400.png)

首先通过 `kubectl get endpoints` 来看看 Endpoint。被 selector 选中的 Pod，就称为 Service 的 Endpoints。它维护着 Pod 的 IP 地址，只要服务中的 Pod 集合发生更改，Endpoints 就会被更新。通过 `kubectl get pod -o wide` 命令获取 Pod 更多的信息，可以看到 3 个 Pod 的 IP 地址和 Endpoints 中是保持一致的，你可以试试增大或减少 Deployment 中 Pod 的 replicas，观察 Endpoints 会不会发生变化。

```bash
kubectl apply -f service-hellok8s-clusterip.yaml

kubectl get endpoints
```
```
# NAME                         ENDPOINTS                                          AGE
# service-hellok8s-clusterip   172.17.0.10:3000,172.17.0.2:3000,172.17.0.3:3000   10s

kubectl get pod -o wide
# NAME                                   READY   STATUS    RESTARTS   AGE    IP           NODE 
# hellok8s-deployment-5d5545b69c-24lw5   1/1     Running   0          112s   172.17.0.7   minikube 
# hellok8s-deployment-5d5545b69c-9g94t   1/1     Running   0          112s   172.17.0.3   minikube
# hellok8s-deployment-5d5545b69c-9gm8r   1/1     Running   0          112s   172.17.0.2   minikube
# nginx                                  1/1     Running   0          112s   172.17.0.9   minikube

kubectl get service
# NAME                         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
# service-hellok8s-clusterip   ClusterIP   10.104.96.153   <none>        3000/TCP   10s
```
![](images/Pasted%20image%2020261013175616.png)

接着我们可以通过在集群其它应用中访问 `service-hellok8s-clusterip` 的 IP 地址 10.108.14.99  来访问 `hellok8s:v3` 服务。

这里通过在集群内创建一个 `nginx` 来访问 `hellok8s` 服务。创建后进入 `nginx` 容器来用 `curl` 命令访问 `service-hellok8s-clusterip` 。
![](images/Pasted%20image%2020261013180747.png)
可以看到，我们多次 `curl 10.104.96.153:3000` 访问 `hellok8s` Service IP 地址，返回的 `hellok8s:v3` `hostname` 不一样，说明 Service 可以接收请求并将它们传递给它后面的所有 pod，还可以自动负载均衡。

![](images/Pasted%20image%2020261013180902.png)
调用过程如下图所示：
![](images/Pasted%20image%2020261013180952.png)

除了上述的 `ClusterIp` 的方式外，Kubernetes `ServiceTypes` 允许指定你所需要的 Service 类型，默认是 `ClusterIP`。`Type` 的值包括如下：

- `ClusterIP`：通过集群的内部 IP 暴露服务，选择该值时服务只能够在集群内部访问。 这也是默认的 `ServiceType`。
- [`NodePort`](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport)：通过每个节点上的 IP 和静态端口（`NodePort`）暴露服务。 `NodePort` 服务会路由到自动创建的 `ClusterIP` 服务。 通过请求 `<节点 IP>:<节点端口>`，你可以从集群的外部访问一个 `NodePort` 服务。
- [`LoadBalancer`](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer)：使用云提供商的负载均衡器向外部暴露服务。 外部负载均衡器可以将流量路由到自动创建的 `NodePort` 服务和 `ClusterIP` 服务上。
- [`ExternalName`](https://kubernetes.io/docs/concepts/services-networking/service/#externalname)：通过返回 `CNAME` 和对应值，可以将服务映射到 `externalName` 字段的内容（例如，`foo.bar.example.com`）。 无需创建任何类型代理。
#### NodePort
我们知道`kubernetes` 集群并不是单机运行，它管理着多台节点即 [Node](https://kubernetes.io/docs/concepts/architecture/nodes/)，可以通过每个节点上的 IP 和静态端口（`NodePort`）暴露服务。如下图所示，如果集群内有两台 Node 运行着 `hellok8s:v3`，我们创建一个 `NodePort` 类型的 Service，将 `hellok8s:v3` 的 `3000` 端口映射到 Node 机器的 `30000` 端口 (在 30000-32767 范围内)，就可以通过访问 `http://node1-ip:30000` 或者 `http://node2-ip:30000` 访问到服务。
![](images/Pasted%20image%2020261013181405.png)
这里以 `minikube` 为例，我们可以通过 `minikube ip` 命令拿到 k8s cluster node IP地址。下面的教程都以我本机的 192.168.58.2 为例，需要替换成你的 IP 地址。


使用 Docker Desktop（minikube start --driver=docker）的话，那你大概率无法通过`minikube ip`获取到的ip地址来请求,因为 docker 部分网络限制导致无法通过 ip 直连 docker container，这代表 NodePort 类型的 Service、Ingress 组件都无法通过 minikube ip 提供的 ip 地址来访问。无法直接访问Node IP。你可以通过`minikube service service-hellok8s-nodeport --url`来公开服务，然后通过`curl`或者浏览器访问。

![](images/Pasted%20image%2020261013182710.png)
![](images/Pasted%20image%2020261013182702.png)

#### LoadBalancer

[`LoadBalancer`](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer) 是使用云提供商的负载均衡器向外部暴露服务。 外部负载均衡器可以将流量路由到自动创建的 `NodePort` 服务和 `ClusterIP` 服务上，假如你在 [AWS](https://aws.amazon.com/) 的 [EKS](https://aws.amazon.com/eks/) 集群上创建一个 Type 为 `LoadBalancer` 的 Service。它会自动创建一个 ELB ([Elastic Load Balancer](https://aws.amazon.com/elasticloadbalancing)) ，并可以根据配置的 IP 池中自动分配一个独立的 IP 地址，可以供外部访问。

这里因为我们使用的是 `minikube`，可以使用 `minikube tunnel` 来辅助创建 LoadBalancer 的 `EXTERNAL_IP`，具体教程可以查看[官网文档](https://minikube.sigs.k8s.io/docs/handbook/accessing/#loadbalancer-access)，但是和实际云提供商的 LoadBalancer 还是有本质区别，所以 [Repository](https://github.com/guangzhengli/kubernetes_workshop) 不做更多阐述，有条件的可以使用 [AWS](https://aws.amazon.com/) 的 [EKS](https://aws.amazon.com/eks/) 集群上创建一个 ELB ([Elastic Load Balancer](https://aws.amazon.com/elasticloadbalancing)) 试试。

下图显示 LoadBalancer 的 Service 架构图。
![](images/Pasted%20image%2020261013182841.png)
### Ingress
[Ingress](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.25/#ingress-v1beta1-networking-k8s-io) 公开从集群外部到集群内[服务](https://kubernetes.io/docs/concepts/services-networking/service/)的 HTTP 和 HTTPS 路由。 流量路由由 Ingress 资源上定义的规则控制。Ingress 可为 Service 提供外部可访问的 URL、负载均衡流量、 SSL/TLS，以及基于名称的虚拟托管。你必须拥有一个 [Ingress 控制器](https://kubernetes.io/zh-cn/docs/concepts/services-networking/ingress-controllers) 才能满足 Ingress 的要求。 仅创建 Ingress 资源本身没有任何效果。 [Ingress 控制器](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers) 通常负责通过负载均衡器来实现 Ingress，例如 `minikube` 默认使用的是 [nginx-ingress](https://minikube.sigs.k8s.io/docs/tutorials/nginx_tcp_udp_ingress/)，目前 `minikube` 也支持 [Kong-Ingress](https://minikube.sigs.k8s.io/docs/handbook/addons/kong-ingress/)。

Ingress 可以“简单理解”为服务的网关 Gateway，它是所有流量的入口，经过配置的路由规则，将流量重定向到后端的服务。
在 `minikube` 中，可以通过下面命令开启 Ingress-Controller 的功能。默认使用的是 [nginx-ingress](https://minikube.sigs.k8s.io/docs/tutorials/nginx_tcp_udp_ingress/)。

hellok8s.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: service-hellok8s-clusterip
spec:
  type: ClusterIP
  selector:
    app: hellok8s
  ports:
  - port: 3000
    targetPort: 3000

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: hellok8s-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hellok8s
  template:
    metadata:
      labels:
        app: hellok8s
    spec:
      containers:
        - image: hellok8s:v3
          name: hellok8s-container
```
nginx.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: service-nginx-clusterip
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 4000
    targetPort: 80

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx-container
```
```bash
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   18:50  ❯ kubectl get service
NAME                         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
kubernetes                   ClusterIP   10.96.0.1        <none>        443/TCP    5m56s
service-hellok8s-clusterip   ClusterIP   10.100.162.178   <none>        3000/TCP   4m12s
service-nginx-clusterip      ClusterIP   10.105.32.155    <none>        4000/TCP   4m7s

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   18:50  ❯ kubectl get pods
NAME                                   READY   STATUS    RESTARTS   AGE
hellok8s-deployment-77dc4655c6-gm66l   1/1     Running   0          4m17s
hellok8s-deployment-77dc4655c6-jnr6c   1/1     Running   0          4m17s
hellok8s-deployment-77dc4655c6-mqf7p   1/1     Running   0          4m17s
nginx-deployment-77b4f5b649-x5jv4      1/1     Running   0          4m12s
nginx-deployment-77b4f5b649-zgzsz      1/1     Running   0          4m12s

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   18:50  ❯
```
这样在 k8s 集群中，就有 3 个 `hellok8s:v3` 的 pod，2 个 `nginx` 的 pod。并且`hellok8s:v3` 的端口映射为 `3000:3000`，`nginx` 的端口映射为 `4000:80`。在这个基础上，接下来编写 Ingress 资源的定义，`nginx.ingress.kubernetes.io/ssl-redirect: "false"` 的意思是这里关闭 `https` 连接，只使用 `http` 连接。
匹配前缀为 `/hello` 的路由规则，重定向到 `hellok8s:v3` 服务，匹配前缀为 `/` 的跟路径重定向到 `nginx`。
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-ingress
  annotations:
    # We are defining this annotation to prevent nginx
    # from redirecting requests to `https` for now
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  rules:
    - http:
        paths:
          - path: /hello
            pathType: Prefix
            backend:
              service:
                name: service-hellok8s-clusterip
                port:
                  number: 3000
          - path: /
            pathType: Prefix
            backend:
              service:
                name: service-nginx-clusterip
                port:
                  number: 4000

```
```bash
 vim ingress.yaml

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 4m14s   18:55  ❯ kubectl apply -f ingress.yaml
ingress.networking.k8s.io/hello-ingress created

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   18:56  ❯ kubectl get ingress
NAME            CLASS   HOSTS   ADDRESS        PORTS   AGE
hello-ingress   nginx   *       192.168.58.2   80      9s

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   18:56  ❯ curl http://192.168.58.2/hello
^C⏎                                                                                                    
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 6s   18:56  ✘130 ❯ minikube service list
┌───────────────┬────────────────────────────────────┬──────────────┬─────┐
│   NAMESPACE   │                NAME                │ TARGET PORT  │ URL │
├───────────────┼────────────────────────────────────┼──────────────┼─────┤
│ default       │ kubernetes                         │ No node port │     │
│ default       │ service-hellok8s-clusterip         │ No node port │     │
│ default       │ service-nginx-clusterip            │ No node port │     │
│ ingress-nginx │ ingress-nginx-controller           │ http/80      │     │
│               │                                    │ https/443    │     │
│ ingress-nginx │ ingress-nginx-controller-admission │ No node port │     │
│ kube-system   │ kube-dns                           │ No node port │     │
└───────────────┴────────────────────────────────────┴──────────────┴─────┘

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 1s   18:56  ❯ minikube service ingress-nginx-control
ler -n ingress-nginx --url
http://127.0.0.1:41213
http://127.0.0.1:40017
❗  Because you are using a Docker driver on linux, the terminal needs to be open to run it.

```

这里和service一样，如果本地使用 Docker Desktop（minikube start --driver=docker）的话，那你大概率无法通过minikube ip获取到的ip地址来请求，你可以先通过`minikube service list`来查看服务列表，然后通过`minikube service ingress-nginx-controller -n ingress-nginx --url`来公开服务，然后通过`curl`或者浏览器来访问。
```bash
░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube  󰔛 51s   18:57  ❯ curl http://127.0.0.1:41213
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>

░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube   18:57  ❯ curl http://127.0.0.1:41213/hello
[v3] Hello, Kubernetes!, From host: hellok8s-deployment-77dc4655c6-gm66l⏎                              
░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube   18:58  ❯
```
上面的教程中将所有流量都发送到 Ingress 中，如下图所示：
![](images/Pasted%20image%2020261013185926.png)


### NameSpace

在实际的开发当中，有时候我们需要不同的环境来做开发和测试，例如 `dev` 环境给开发使用，`test` 环境给 QA 使用，那么 k8s 能不能在不同环境 `dev` `test` `uat` `prod` 中区分资源，让不同环境的资源独立互相不影响呢，答案是肯定的，k8s 提供了名为 Namespace 的资源来帮助隔离资源。

在 Kubernetes 中，**名字空间（Namespace）** 提供一种机制，将同一集群中的资源划分为相互隔离的组。 同一名字空间内的资源名称要唯一，但跨名字空间时没有这个要求。 名字空间作用域仅针对带有名字空间的对象，例如 Deployment、Service 等。

前面的教程中，默认使用的 namespace 是 `default`。

下面展示如何创建一个新的 namespace， `namespace.yaml` 文件定义了两个不同的 namespace，分别是 `dev` 和 `test`。
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  
---

apiVersion: v1
kind: Namespace
metadata:
  name: test
```

可以通过`kubectl apply -f namespaces.yaml` 创建两个新的 namespace，分别是 `dev` 和 `test`。

```bash
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 14s   19:04  ❯ kubectl get ns
NAME              STATUS   AGE
default           Active   4h32m
ingress-nginx     Active   33m
kube-node-lease   Active   4h32m
kube-public       Active   4h32m
kube-system       Active   4h32m
test              Active   101s

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   19:04  ❯ kubectl apply -f namespace.yaml
namespace/dev created
namespace/test unchanged

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   19:04  ❯ kubectl get ns
NAME              STATUS   AGE
default           Active   4h32m
dev               Active   4s
ingress-nginx     Active   33m
kube-node-lease   Active   4h32m
kube-public       Active   4h32m
kube-system       Active   4h32m
test              Active   108s

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   19:04  ❯
```
那么如何在新的 namespace 下创建资源和获取资源呢？只需要在命令后面加上 `-n namespace` 即可。例如根据上面教程中，在名为 `dev` 的 namespace 下创建 `hellok8s:v3` 的 deployment 资源。
```bash
kubectl apply -f deployment.yaml -n devkubectl get pods -n dev
```


### ConfigMap
上面的教程提到，我们在不同环境 `dev` `test` `uat` `prod` 中区分资源，可以让其资源独立互相不受影响，但是随之而来也会带来一些问题，例如不同环境的数据库的地址往往是不一样的，那么如果在代码中写同一个数据库的地址，就会出现问题。

K8S 使用 ConfigMap 来将你的配置数据和应用程序代码分开，将非机密性的数据保存到键值对中。ConfigMap 在设计上不是用来保存大量数据的。在 ConfigMap 中保存的数据不可超过 1 MiB。如果你需要保存超出此尺寸限制的数据，你可能考虑挂载存储卷。

下面我们可以来看一个例子，我们修改之前代码，假设不同环境的数据库地址不同，下面代码从环境变量中获取 `DB_URL`，并将它返回。
```bash
package main

import (
	"fmt"
	"io"
	"net/http"
	"os"
)

func hello(w http.ResponseWriter, r *http.Request) {
	host, _ := os.Hostname()
	dbURL := os.Getenv("DB_URL")
	io.WriteString(w, fmt.Sprintf("[v4] Hello, Kubernetes! From host: %s, Get Database Connect URL: %s", host, dbURL))
}

func main() {
	http.HandleFunc("/", hello)
	http.ListenAndServe(":3000", nil)
}
```
构建 `hellok8s:v4` 的镜像
```bash
docker build . -t hellok8s:v4
minikube image load hellok8s:v4
```
接下来创建不同 namespace 的 configmap 来存放 `DB_URL`。
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hellok8s-config
data:
  DB_URL: "http://DB_ADDRESS_DEV"
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hellok8s-config
data:
  DB_URL: "http://DB_ADDRESS_TEST"
```

分别在 `dev` `test` 两个 namespace 下创建相同的 `ConfigMap`，名字都叫 hellok8s-config，但是存放的 Pair 对中 Value 值不一样。
```yaml
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 45s   19:30  ❯ vim hellok8s_pod.yaml

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 30s   19:31  ❯ kubectl apply -f hellok8s_pod.yaml -n
 dev
pod/hellok8s-pod created

░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   19:31  ❯ kubectl apply -f hellok8s_pod.yaml -n test
```
接着使用 POD 的方式来部署 `hellok8s:v4`，其中 `env.name` 表示的是将 configmap 中的值写进环境变量，这样代码从环境变量中获取 `DB_URL`，这个 KEY 名称必须保持一致。`valueFrom` 代表从哪里读取，`configMapKeyRef` 这里表示从名为 `hellok8s-config` 的 `configMap` 中读取 `KEY=DB_URL` 的 Value。
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hellok8s-pod
spec:
  containers:
    - name: hellok8s-container
      image: hellok8s:v4
      env:
        - name: DB_URL
          valueFrom:
            configMapKeyRef:
              name: hellok8s-config
              key: DB_URL
```

```bash
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube   19:31  ❯ kubectl port-forward hellok8s-pod 3000:3000
-n dev
Forwarding from 127.0.0.1:3000 -> 3000
Forwarding from [::1]:3000 -> 3000
Handling connection for 3000
^C⏎                                                                                                    
░▒▓ 󰕈  ~/kubectlnetes/ingress  ☸ minikube  󰔛 15s   19:32  ❯ kubectl port-forward hellok8s-pod 300
0:3000 -n test
Forwarding from 127.0.0.1:3000 -> 3000
Forwarding from [::1]:3000 -> 3000
Handling connection for 3000

░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube   19:00  ❯ curl http://localhost:3000
[v4] Hello, Kubernetes! From host: hellok8s-pod, Get Database Connect URL: http://DB_ADDRESS_DEV⏎      
░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube   19:32  ❯ curl http://localhost:3000
[v4] Hello, Kubernetes! From host: hellok8s-pod, Get Database Connect URL: http://DB_ADDRESS_TEST⏎     
░▒▓ 󰕈  ~/kubectlnetes/pod  ☸ minikube   19:32  ❯
```

### Secret

上面提到，我们会选择以 configmap 的方式挂载配置信息，但是当我们的配置信息需要加密的时候， configmap 就无法满足这个要求。例如上面要挂载数据库密码的时候，就需要明文挂载。

这个时候就需要 Secret 来存储加密信息，虽然在资源文件的编码上，只是通过 Base64 的方式简单编码，但是在实际生产过程中，可以通过 pipeline 或者专业的 [AWS KMS](https://aws.amazon.com/kms/) 服务进行密钥管理。这样就大大减少了安全事故。

> Secret 是一种包含少量敏感信息例如密码、令牌或密钥的对象。由于创建 Secret 可以独立于使用它们的 Pod， 因此在创建、查看和编辑 Pod 的工作流程中暴露 Secret（及其数据）的风险较小。 Kubernetes 和在集群中运行的应用程序也可以对 Secret 采取额外的预防措施， 例如避免将机密数据写入非易失性存储。
> 
> 默认情况下，Kubernetes Secret 未加密地存储在 API 服务器的底层数据存储（etcd）中。 任何拥有 API 访问权限的人都可以检索或修改 Secret，任何有权访问 etcd 的人也可以。 此外，任何有权限在命名空间中创建 Pod 的人都可以使用该访问权限读取该命名空间中的任何 Secret； 这包括间接访问，例如创建 Deployment 的能力。
> 
> 为了安全地使用 Secret，请至少执行以下步骤：
> 
> 1. 为 Secret [启用静态加密](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)；
> 2. [启用或配置 RBAC 规则](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)来限制读取和写入 Secret 的数据（包括通过间接方式）。需要注意的是，被准许创建 Pod 的人也隐式地被授权获取 Secret 内容。
> 3. 在适当的情况下，还可以使用 RBAC 等机制来限制允许哪些主体创建新 Secret 或替换现有 Secret。

Secret 的资源定义和 ConfigMap 结构基本一致，唯一区别在于 kind 是 `Secret`，还有 Value 需要 Base64 编码，你可以通过下面命令快速 Base64 编解码。当然 Secret 也提供了一种 `stringData`，可以不需要 Base64 编码。


### Helm
> 在 Kubernetes（K8s）中，**Helm 是一个 Kubernetes 包管理工具**，可以理解为 Kubernetes 世界里的 `apt`、`yum` 或 Docker Compose 的增强版。

它主要解决的问题是：**如何快速部署、配置、升级和卸载一整套 Kubernetes 应用。**

Helm 主要有三个核心概念：
![](images/Pasted%20image%2020261127164907.png)
下载并安装 helm:
```bash
# ① 下载（走华为云国内镜像，直连快）
curl -fsSL https://mirrors.huaweicloud.com/helm/v3.22.1/helm-v3.22.1-linux-amd64.tar.gz -o /tmp/helm.tgz

# ② 解压（解出一个 linux-amd64 目录）
tar -zxf /tmp/helm.tgz -C /tmp

# ③ 安装到系统路径（install 命令会自动处理权限+重命名）
sudo install /tmp/linux-amd64/helm /usr/local/bin/helm

# ④ 验证：能打印版本号就是装好了
helm version
```
![](images/Pasted%20image%2020261127165133.png)

试着安装一个k8s集群：

ES 是有状态应用，每个 Pod 都要一块自己的磁盘。没有 StorageClass 的话你得手动建 PV，特别麻烦。装 **local-path-provisioner** 后，PVC 申请会自动变成对应节点上的一个目录（存在 `/opt/local-path-provisioner`），数据落在本机磁盘上，Pod 重建数据不丢。
```bash
# ① 部署（走刚才验证过的加速站拉 manifest）
kubectl apply -f https://gh-proxy.com/https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml

# ② 等 30 秒左右，看 Pod 变 Running
kubectl -n local-path-storage get pod -w
# 看到 local-path-provisioner-xxxxx   1/1   Running 后按 Ctrl+C 退出

# ③ 设为"默认存储类"——以后所有没指定 storageClass 的 PVC 都用它
kubectl patch storageclass local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# ④ 验证：NAME 后面有 (default) 标记就成功了
kubectl get sc
```
![](images/Pasted%20image%2020261127171718.png)
**概念对照**：`kubectl get sc` 里那行 `local-path (default)` 就是"集群的网盘服务商”。等会儿 Helm 装 ES 时，每个 ES 节点会交一张 30Gi 的“申请单”（PVC），local-path 自动在节点磁盘上划个目录兑现（PV）——全程你不用碰 PV。

添加es官方helm仓库
```bash
# 添加仓库（helm repo 就像手机上的"应用商店源"）
helm repo add elastic https://helm.elastic.co

# 刷新仓库索引
helm repo update

# 看看 elasticsearch chart 有哪些版本
helm search repo elastic/elasticsearch --versions | head -5
```
![](images/Pasted%20image%2020261127172243.png)
创建文件：
values-es.yaml
```yaml
# 三个 Elasticsearch 节点
replicas: 3

# ES 7+ 已不再使用 minimumMasterNodes
# 不需要配置

# 镜像加速
image: docker.m.daocloud.io/docker.elastic.co/elasticsearch/elasticsearch
imageTag: "8.5.1"

# 保留默认安全认证和 TLS
secret:
  enabled: true

createCert: true

# JVM Heap
esJavaOpts: "-Xms1g -Xmx1g"

# 资源限制
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "1"
    memory: "2Gi"

# 持久化存储
persistence:
  enabled: true

volumeClaimTemplate:
  storageClassName: local-path
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

# 默认硬反亲和性：尽量保证一个节点一个 ES Pod
antiAffinity: hard

# 如果有三个 Worker，不需要容忍 Control Plane 污点
# 如果只有两个 Worker，才添加下面的容忍配置
tolerations: []
```
安装：
```bash
helm install es-cluster elastic/elasticsearch \
  --version 8.5.1 \
  --namespace es \
  --create-namespace \
  -f ~/values-es.yaml
```
![](images/Pasted%20image%2020261127173526.png)


