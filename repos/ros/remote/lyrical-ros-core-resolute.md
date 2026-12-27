## `ros:lyrical-ros-core-resolute`

```console
$ docker pull ros@sha256:f23796e56651cae1abfcace9f60d92874ff3fb55dffd20c205ae35ce2aea17ab
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:c2317d800a40b35d63bc9503cdd435c6fea7ffbce5d35b13c1e8248209b67543
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.5 MB (202468582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1d41e70ad6a1d5c8a88cbc181185a05e7b7ce11139c8f4820e40ac196a6fc80`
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

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:0c6f8172488860ca040c2f6330cf827683e00d0f8870e928614ac29ec97a17e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.1 MB (23065394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:625e7e27186bd4c01ca63fa8792175b06f18a280a1b5491f1ae4c4b6343ec402`

```dockerfile
```

-	Layers:
	-	`sha256:340e69c7bef1e472d327b247b9ef692edbd86762363928af1dcfa1380d2c3ece`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 23.0 MB (23049807 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:331841198296dba30defc986178ea4e1c42dfea23a11618d77dc4303be0703f9`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 15.6 KB (15587 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:1771d5dcbcea29a258f1e9e7b950dab8bfaf2e988ec35cfc6e4f5d685fa06d84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.7 MB (194740914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d75b4df213b117aafb9b26f19efe2fd06b158cff767023bd9a18a48b6ffee584`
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

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:54beca82d2f4547895f651f2815ce164dccb4a02beafaa2dd94d46a7f5a0eeb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.0 MB (23038211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92ce384e92641be121db4fdfc370c0230e106200cbbff1d11ec38cbbfe52b103`

```dockerfile
```

-	Layers:
	-	`sha256:bf1e40ae328d1e1fc9c756feaeb107b8cacbcd112b2871270a874270d1dde8a9`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 23.0 MB (23022499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d67a502d67264b45ce77380ef10cbd30247103557e8d0b54e884d16a2d85561`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 15.7 KB (15712 bytes)  
		MIME: application/vnd.in-toto+json
