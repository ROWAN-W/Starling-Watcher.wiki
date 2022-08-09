# Installation
- Before running the software, you need to install [docker](https://www.docker.com/) and [kubernetes](https://kubernetes.io/), Starling Watcher has been uploaded to dockerhub. users do not need to clone, just use the kubectl command to run [Aerial-Robotics-System-deploy.yaml](https://github.com/ROWAN-W/SummerProject/blob/main/Aerial-Robotics-System-deploy.yaml).
`kubectl apply -f Aerial-Robotics-System-deploy.yaml`
- To run the simulation locally you can use：
    - [Kind](https://kind.sigs.k8s.io/)
    - [minikube](https://minikube.sigs.k8s.io/docs/start/)