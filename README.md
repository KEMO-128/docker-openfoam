当然！我会为你整理一份完整的 **Docker + waves2Foam 使用流程**（SOP），并为你总结出一个简洁的 **prompt**，方便你在新的对话中快速开始。

---

### **Docker + waves2Foam 安装与使用 SOP**

---

#### **目标**

在 Docker 容器内安装并使用 OpenFOAM v2206 和 `waves2Foam`，并通过挂载宿主机目录来保持数据的持久性。

---

### **1. 安装 Docker**

首先，安装 Docker 引擎并启动：

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
```

验证 Docker 是否安装成功：

```bash
docker --version
docker run --rm hello-world
```

---

### **2. 配置 Docker 镜像源**

由于国内网络可能无法直接访问 Docker Hub，需要配置镜像源：

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json >/dev/null <<'JSON'
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://mirror.ccs.tencentyun.com"
  ],
  "dns": ["223.5.5.5", "114.114.114.114"]
}
JSON
```

重启 Docker：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

验证镜像源配置是否生效：

```bash
docker info | sed -n '/Registry Mirrors/,+10p'
```

---

### **3. 拉取并运行 OpenFOAM v2206 镜像**

拉取 OpenFOAM v2206 镜像：

```bash
docker pull m.daocloud.io/docker.io/opencfd/openfoam-default:2206
```

启动容器并挂载宿主机目录：

```bash
docker run -it --rm \
  --user $(id -u):$(id -g) \
  -v /path/to/your/local/data:/work \
  m.daocloud.io/docker.io/opencfd/openfoam-default:2206 bash
```

验证 OpenFOAM 安装：

```bash
source /opt/openfoam-v2206/etc/bashrc
echo $WM_PROJECT_VERSION
foamInstallationTest
```

---

### **4. 安装编译依赖**

在容器中安装必要的依赖项：

```bash
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y \
  build-essential ca-certificates curl wget git subversion \
  flex bison cmake pkg-config \
  zlib1g-dev libboost-system-dev libboost-thread-dev libopenmpi-dev openmpi-bin \
  gcc-9 g++-9 gfortran-9
```

---

### **5. 下载并编译 OpenFOAM v2206 和 ThirdParty**

下载并解压 OpenFOAM 和 ThirdParty：

```bash
cd /opt/work
curl -L -O https://dl.openfoam.com/source/v2206/OpenFOAM-v2206.tgz
curl -L -O https://dl.openfoam.com/source/v2206/ThirdParty-v2206.tgz

tar -xzf OpenFOAM-v2206.tgz
tar -xzf ThirdParty-v2206.tgz
```

编译 `ThirdParty`：

```bash
cd /opt/work/ThirdParty-v2206
./Allwmake -j
```

编译 OpenFOAM：

```bash
cd /opt/work/OpenFOAM-v2206
source etc/bashrc
./Allwmake -j
```

验证 OpenFOAM 是否成功安装：

```bash
foamInstallationTest
```

---

### **6. 编译 `waves2Foam`**

在容器中 clone `waves2Foam` 仓库并进行编译：

```bash
cd /opt/work
git clone https://github.com/ogoe/waves2Foam.git
cd waves2Foam
```

修正 `WAVES_DIR` 并 source 环境：

```bash
test -f bin/bashrc || cp bin/bashrc.org bin/bashrc
sed -i "s|^export WAVES_DIR=.*|export WAVES_DIR=$(pwd)|" bin/bashrc
source bin/bashrc
echo "WAVES_DIR=$WAVES_DIR"
```

编译 `waves2Foam`：

```bash
./Allwmake 2>&1 | tee log.Allwmake
```

---

### **7. 使用容器运行 `waves2Foam`**

每次运行容器时，使用挂载的宿主机目录来保留数据：

```bash
docker run -it --rm \
  --user $(id -u):$(id -g) \
  -v /path/to/your/local/data:/work \
  m.daocloud.io/docker.io/opencfd/openfoam-default:2206 bash
```

---

## **容器退出后，如何管理数据？**

* 使用 **挂载数据卷**（`-v`）来确保容器内的数据不会丢失。容器内的计算结果和文件会直接保存在宿主机上。
* 如果没有挂载数据卷，容器退出后，数据会丢失。
* 容器停止后，数据会保存在宿主机目录中，**即使容器删除**，数据仍然存在。

---

## **8. 维护容器与镜像**

* 查看已运行的容器：

  ```bash
  docker ps
  ```

* 查看所有容器（包括停止的）：

  ```bash
  docker ps -a
  ```

* 删除一个停止的容器：

  ```bash
  docker rm <container_id>
  ```

* 删除一个镜像：

  ```bash
  docker rmi <image_id>
  ```

---

### **Docker + waves2Foam 使用总结**

这套方案使用 Docker 运行 OpenFOAM 和 `waves2Foam`，确保环境隔离、版本控制和数据持久性。通过挂载宿主机目录，容器退出时不会丢失数据。你可以在容器内自由编译和运行 `waves2Foam`，确保 OpenFOAM 版本的一致性，同时不会影响你宿主机的其他工作。

---

## **接下来要做的事情**

1. 编译完成后，你可以使用 `waves2Foam` 进行波浪模拟计算。
2. 如果容器关闭或需要重启，重新进入容器后运行你保存的数据。
3. 容器内的所有变动可以通过挂载目录保存到宿主机。

