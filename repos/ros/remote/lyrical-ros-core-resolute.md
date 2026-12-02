## `ros:lyrical-ros-core-resolute`

```console
$ docker pull ros@sha256:db1376a2739e7a7b40434c38e57398842c10f7a4d88b3098ea5ac879d592b436
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:774b9fde6ffcc7a4c6a9c3e1f2e85a671364e04a55855ea3a8a3dd9d64a43398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.0 MB (190038598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff121e80e8e13d8813a0a7f3cd4b0a96cf358c98ab81f8654591af9c8785c11f`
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

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:ea744c38cced16d50794f074039161a02c100b38ad35a0b079498651e4d23d5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22784599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58627629ecb223733d5ef40e0e781b76f4442e5e1ce71e019975ba72bfb93222`

```dockerfile
```

-	Layers:
	-	`sha256:6e1ad9fd5e645ea160a63d0b4fb93d74bc79cbd3149d7909384be998c521f175`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 22.8 MB (22769016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fafdc9a4b66e6e0886f20c95b4fdb6d93f96754bf897472e34ae18b5409269e2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 15.6 KB (15583 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ba40db6a1701e7db1a2b5596b9fe921362e15e3c079aa3bc0c52991d2daf81e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.2 MB (182189158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f49826319cb504e11c60bc84ed801363a9334e3a3fe4f7931e4e92683739a7f`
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

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:75955a58c601b69fbf6640d23fac88e12d28280a7503df52412ae1f7a806f0a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22757416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a0f7fbbc65667fb3f609dec9c3524d0d2361a3fde3fcdba130ea8f2edcdc5bb`

```dockerfile
```

-	Layers:
	-	`sha256:296d180ced5bfc6ca1f89761fbdae7fc958867f0d8a07f85b6a78b96220996d4`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 22.7 MB (22741708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7145a6e7e1d400d97b63ac0052540d5d31ce568416ec8f4ad9456be9c2f9e77f`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 15.7 KB (15708 bytes)  
		MIME: application/vnd.in-toto+json
