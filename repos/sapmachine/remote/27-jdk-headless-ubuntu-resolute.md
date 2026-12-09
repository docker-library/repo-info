## `sapmachine:27-jdk-headless-ubuntu-resolute`

```console
$ docker pull sapmachine@sha256:f4b329e6ec97bb2b1927a56fc1323885728fd2e90f8dfa50b7efdc32ecd488a8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-headless-ubuntu-resolute` - linux; amd64

```console
$ docker pull sapmachine@sha256:a9a08dd82618733d730e0f4a6af85718c6b0e187f36ce3b60d2d12a6901cbd0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **184.5 MB (184455590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4696a3a9d9e6588f98b04666005d13b2c390ee48aca9135725441ba20263bc16`
-	Default Command: `["jshell"]`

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
# Tue, 08 Dec 2026 22:22:43 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:22:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Tue, 08 Dec 2026 22:22:43 GMT
CMD ["jshell"]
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
	-	`sha256:1f672b3f283875722e59b7fd88b041cf24715e423ec8767324864a6b3e02d8c7`  
		Last Modified: Tue, 08 Dec 2026 22:23:04 GMT  
		Size: 142.3 MB (142287777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-resolute` - unknown; unknown

```console
$ docker pull sapmachine@sha256:79b3a5774bbb722e7d8c2a0ef5f16477f19746661293bc7a2e7717e15013a094
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4133990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c182871deb2e260a9dd64da40078842d8aa432dfec3a1043e8121b2c0064a227`

```dockerfile
```

-	Layers:
	-	`sha256:99c5f4c3e5d05edd0806587fdac649bee48c07f9847f9455e2f5eb3bdf53d45a`  
		Last Modified: Tue, 08 Dec 2026 22:23:01 GMT  
		Size: 4.1 MB (4123347 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34c1f2cfad9f0b15b1c82c2de6ad3fde88782a2de8342721c0af194faca31bfe`  
		Last Modified: Tue, 08 Dec 2026 22:23:01 GMT  
		Size: 10.6 KB (10643 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-resolute` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:1199aba06cc5e60c1e0bb1913aab374a39edcebcc423191d32ab18cc46709143
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.8 MB (182772402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c1d14ccabda1fd098785f6e534d041209bc97e906ea5d3b83e3a283f297cece`
-	Default Command: `["jshell"]`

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
# Tue, 08 Dec 2026 22:29:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:29:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Tue, 08 Dec 2026 22:29:12 GMT
CMD ["jshell"]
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
	-	`sha256:36537a5e9138aa7a2c3aa68caff51d8d67a95a0310f7ac4c818077293ee2aaae`  
		Last Modified: Tue, 08 Dec 2026 22:29:33 GMT  
		Size: 141.6 MB (141624838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-resolute` - unknown; unknown

```console
$ docker pull sapmachine@sha256:768ec1d62374e000dcbab578f63737d66960668dca4f8e596d6722af6a20b8dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4133788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f70d31f87c0ea5b02774b9d0680fea2c337864458fc7f5e826dd050ca7ce1ba`

```dockerfile
```

-	Layers:
	-	`sha256:33ecb399f8cf5448f9cf9930a8a43a84b254e30a9a965430b74f06c41a2af9c1`  
		Last Modified: Tue, 08 Dec 2026 22:29:30 GMT  
		Size: 4.1 MB (4123017 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e424aa2c08a0a6cab5f55e0abff681ad1ce5cd84938f49f6822bb016eb200a2`  
		Last Modified: Tue, 08 Dec 2026 22:29:29 GMT  
		Size: 10.8 KB (10771 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-resolute` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:fec8e685708839617a77d6f16b071ef8eeaaf8c7cf2fdf019dc6b3842ddc2d7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.3 MB (189295677 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d76f66b3d5f847626cedb21c21db9393c14bc90cd5f049af9311d020b8e8c7ec`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 15:52:59 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8875.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:00.878651+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:00.878651+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:01 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8875.tar
# Wed, 09 Dec 2026 02:00:36 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 02:00:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 09 Dec 2026 02:00:36 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b5aa7674d6c8e3b33ad5e61a4cb16513b3ed8bd500bafa8f7b9d2d507ecf3e72`  
		Last Modified: Mon, 23 Nov 2026 20:06:13 GMT  
		Size: 47.3 MB (47288186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed038ec249c9c33544e354b0b7ac6dd7ebe8253881f584449a78b685ff4fff82`  
		Last Modified: Mon, 23 Nov 2026 20:06:16 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09bc1b9d1107343d84c6beeb40078deb5c2659a5b55f67ef6763b1e8c8b194d7`  
		Last Modified: Wed, 09 Dec 2026 02:01:28 GMT  
		Size: 142.0 MB (142007099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-resolute` - unknown; unknown

```console
$ docker pull sapmachine@sha256:97114e1a2e28dac8a11b259ac38f4d4e4cc1822d2b471adf15d2b3207e0c87d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4131939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:545e40427d4ae0c4cb7a33cac7ba17424d68b431d733e37c8827999d8fc9feb6`

```dockerfile
```

-	Layers:
	-	`sha256:dea4fa006242893a99ce2fd9052371e54b45ca6cfae8f76064a51170d514bb3b`  
		Last Modified: Wed, 09 Dec 2026 02:01:24 GMT  
		Size: 4.1 MB (4121240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77a3ab67cc573dd958878aad54c9ad328ef240931446d06e7f1d1f402e772a7a`  
		Last Modified: Wed, 09 Dec 2026 02:01:24 GMT  
		Size: 10.7 KB (10699 bytes)  
		MIME: application/vnd.in-toto+json
