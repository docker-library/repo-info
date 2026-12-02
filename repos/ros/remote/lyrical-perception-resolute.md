## `ros:lyrical-perception-resolute`

```console
$ docker pull ros@sha256:11384c8c4d55d5ebd6abde7a1f7cc83a5896d3db6fe192adecb235763bd63ebc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:2ad146cab395b1e816e21238ab45281be146870eced76ebb02d8daf3573f70ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530017837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0f56f5ee28dbee054b4237a7ccc9b07438e9468816a3a0f2fcc37235c72d068`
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
# Wed, 02 Dec 2026 07:15:50 GMT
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
	-	`sha256:f8b6697ea7dd77f4bbb3404c417ce015fa659a762dd125de89f4ce456c2df73d`  
		Last Modified: Wed, 02 Dec 2026 07:20:37 GMT  
		Size: 1.2 GB (1188741117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:7a0f9c9be3358c5d7044e49352b564fd5ea8438a228d86f058779d14e9246b43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64390739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afb82b930fe8e8917f81c9b41682e8ebb4ba8f3d516b8efde5c6a7b617c23878`

```dockerfile
```

-	Layers:
	-	`sha256:5412bc3853d514b375b81fda990c956a106032e626d90ca93b2dd41693feba60`  
		Last Modified: Wed, 02 Dec 2026 07:20:20 GMT  
		Size: 64.4 MB (64381046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cb748fe0a0222949a54655e4e9ef9397f46cd9045e976b9a8c9c2615ac4cb7c`  
		Last Modified: Wed, 02 Dec 2026 07:20:17 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ec492af6a1f789d7fa77bfa36bc6506e3479058bcac6efa4583cd05ad6e6b584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473114473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c9c8d1755bf08291780574a6bf6d53ae31af795b8f24a448d6b7f444d87ca3d`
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
# Wed, 02 Dec 2026 07:15:43 GMT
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
	-	`sha256:7aab9a70e405bc3ce9f5ea3cec0428460b64c32ae66cb744ecd1f7e448d3721a`  
		Last Modified: Wed, 02 Dec 2026 07:20:31 GMT  
		Size: 1.1 GB (1147327710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:ffae2a84199fdd494fcbbb2edecde672329be994b54bf67576c53c01140b7add
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.3 MB (64305037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea609f3b802e19625482c338eb13ba57fe1270aeb1a238f43ee4b0ad6f36e036`

```dockerfile
```

-	Layers:
	-	`sha256:bc7aec393c97137a26489b795d9b70d1b0fcbf1c2bf076638e00984a4cf8a523`  
		Last Modified: Wed, 02 Dec 2026 07:20:09 GMT  
		Size: 64.3 MB (64295264 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2c074f22db313ba68647f7c0eef4c475de57bd5df979c8563fe4c35221e9f3f`  
		Last Modified: Wed, 02 Dec 2026 07:20:06 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json
