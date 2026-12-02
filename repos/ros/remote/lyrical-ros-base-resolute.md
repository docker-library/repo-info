## `ros:lyrical-ros-base-resolute`

```console
$ docker pull ros@sha256:2c189bf7c3778598c7e3146caaad8a5bef6c68a35994656ba1374248e8bab65f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-base-resolute` - linux; amd64

```console
$ docker pull ros@sha256:d7df6116dc7a1e64723c8e5e1b8c2a2eb0bfdd3750a49a924564308ec8a85b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.3 MB (341276720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e6978f7e9d0c14ee4a8ee9d9bed257f7b69141efd4ebb63436cd67fd334657`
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
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:128056d5dbe652202904c2a49fb858556d26e6a01d2560043d9dba74cb75cf44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.2 MB (29188036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86ba729306b333aff8d61fe1b104f9c4d08523f87c568c895e1f0d40371eaf2`

```dockerfile
```

-	Layers:
	-	`sha256:d983ca71548ffe2ca0e52811cd8a4effe9b0106611e710be4583b627141c10a8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 29.2 MB (29170586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b1ef402428a98e9f2696fba7b6997dcf97e5c731cd3472aa53d48b8ab9727c`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 17.4 KB (17450 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-base-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:89d43402cd463f9fcbcac38412e502dcd65a3e77d77c693cd52a9a9020c07c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.8 MB (325786763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b86ea18437014673f1007b5e3a9c00188410b1b8db3deb287c4f4334c75b03d`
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
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:3b80451d7187f1a07d35251ad5d2ee18ba7916d0edf8c03bc771dfdeb16c2840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29252817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0d8138438d978695994e8fbda912ee916be6b37acbb1ae84a4c02a5aa2a299`

```dockerfile
```

-	Layers:
	-	`sha256:49ba4b5d88edf13411829bb57d03721cbca03bd1e2db622cbe9845c24556e053`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.2 MB (29235218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5912df05973e81b954bb8d0f01e90e5b183c68ee198287324d98d878b3435c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 17.6 KB (17599 bytes)  
		MIME: application/vnd.in-toto+json
