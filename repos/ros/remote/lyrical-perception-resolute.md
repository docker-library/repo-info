## `ros:lyrical-perception-resolute`

```console
$ docker pull ros@sha256:d1df9b6018bbd64880d58bb8f86e55d087db6bd28bfb25c524c0c3db0de15fea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:97064008964b6a5af51370abee8ffb9e75e8c8af04905bc5841bdc73d450f3c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1602737421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61aab32c883276acb3910ad0a6d652840541ca1337a85e6b1719662b52464642`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9ff59bf7dd06c8d82337dc84d85941316a5d96f1ab9d983e76e415a0055936`  
		Last Modified: Sun, 27 Dec 2026 00:27:05 GMT  
		Size: 1.2 GB (1245672209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:5a71520e6c8b901d65ecb1321c59fa02e8f4fa8c1f5e6b99e17ddcf5c7e2bacb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.4 MB (65404667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52828370b13c629fcef115fb3430fbaf4d23fe13423e04e8ed3175250c5edd5e`

```dockerfile
```

-	Layers:
	-	`sha256:250577d650ecd52a9bcdffe171ab73714b4313848320aca9749efb82cf4a3e19`  
		Last Modified: Sun, 27 Dec 2026 00:26:47 GMT  
		Size: 65.4 MB (65394972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0e933bda393ce75ba23fb7a40260e6ea90af3b0ba7f7cfe34a605ffe1815069`  
		Last Modified: Sun, 27 Dec 2026 00:26:44 GMT  
		Size: 9.7 KB (9695 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bebc161126bf9dc1c56a9c7202af5631ca409cfcd09867db54a4b9f7d7329bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1543962523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0871822df6ef7388f0523b768b8e4ed0b184102f4a663e9d5d449c1f74a3fe3a`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e7cfeb5375f2b3a1f22a512e5d55999b6abf9a17a6d6912efb0b70fb3da37b`  
		Last Modified: Sun, 27 Dec 2026 00:27:25 GMT  
		Size: 1.2 GB (1202361338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:154382629ba7814460362262ee9deab14d49019a7b36884370a5dab175ebbd30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.3 MB (65317202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013d349bb1df2133f9fdb770dc0bee3c58509f4758f0f1475fb55d79424b799b`

```dockerfile
```

-	Layers:
	-	`sha256:3f131bb062d36bd0f88b5c435b44865cd121e67183fd5950e0e3f7f61e774198`  
		Last Modified: Sun, 27 Dec 2026 00:27:06 GMT  
		Size: 65.3 MB (65307427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75b8d66f9e2be6a99e46bec07a924291719be341575b68b611c83f201d994dfa`  
		Last Modified: Sun, 27 Dec 2026 00:27:03 GMT  
		Size: 9.8 KB (9775 bytes)  
		MIME: application/vnd.in-toto+json
