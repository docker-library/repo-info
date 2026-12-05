## `buildpack-deps:tenacious-scm`

```console
$ docker pull buildpack-deps@sha256:2c73890dc98118e252c3795b1c456fe26fa3f5b54413b5bee3b7dc8e04158453
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:tenacious-scm` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:08ac5743282059a110406e6091c7b3345642b860e747be83e33f5d2da524d08c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.0 MB (117005003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:123dd21a9776d1e5c5fc1c16f50e80d9c8fc941f530d774e7f407b8d9de0d3f2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:10:35 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.9006.tar --tag 27.04
# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:10:36.064010+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:10:36.064010+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:10:36 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.9006.tar
# Fri, 04 Dec 2026 21:39:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:68b23ec0d07b38d3a5f2e9a784e6b6e06ef3dd2d54e2d9c06c27146605845fc2`  
		Last Modified: Sun, 29 Nov 2026 21:27:38 GMT  
		Size: 39.8 MB (39824751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaf947aaff29c5d977c9b6465d6c73e31576cca48d0a69d1caffdb32a97a2984`  
		Last Modified: Sun, 29 Nov 2026 21:27:41 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a516b5f463a79c70973edf86d9d98db9a2079b0d437a6067c4dff71cf1a783`  
		Last Modified: Fri, 04 Dec 2026 21:39:14 GMT  
		Size: 20.5 MB (20494689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b414bf319a1f953afeeca4b3437b2362640ad99599a9a8d3cfde6a8e5c95a0d7`  
		Last Modified: Fri, 04 Dec 2026 22:09:56 GMT  
		Size: 56.7 MB (56685156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2e26a746430b679fe36127c5479a7880383e9cc2dafd2c62a582b7c8d2e15675
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7670445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37681df4a58b7385d3c3da0fc8c592640ff86d2e9f4310426ddfc67d686a316e`

```dockerfile
```

-	Layers:
	-	`sha256:449e6f696630c01c15cbb18323678cea119b7aea3f04907c43aab7b131bde139`  
		Last Modified: Fri, 04 Dec 2026 22:09:54 GMT  
		Size: 7.7 MB (7662851 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53a2885d8936185cdfee91257716905ea7a9961c5acfce0d72adda0d44a18226`  
		Last Modified: Fri, 04 Dec 2026 22:09:54 GMT  
		Size: 7.6 KB (7594 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:ef7026b138951668c10b18b29aa19a238ffb8da9c9dfcc55497b4dbc4181223b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114891255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84b1132faeeaf060e7b37b1faba6c8b88a76e0b0fb8a02c5df1a71b7a9115076`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.9065.tar --tag 27.04
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:15:23.983398+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:15:23.983398+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:24 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.9065.tar
# Fri, 04 Dec 2026 21:35:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e1375e2d4ba22bfcbdf5bdaf1d983ad674b9f9b22af70361fb49efb76e6181ac`  
		Last Modified: Sun, 29 Nov 2026 21:27:20 GMT  
		Size: 37.0 MB (37045478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13d1051eab08860b110502b48522d020ac061cf7d7c21ab3664758f07a733f00`  
		Last Modified: Sun, 29 Nov 2026 21:27:23 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def264250ef09305fe279b436053cf66b720f5c580d9e4b2808a3c7b17667df7`  
		Last Modified: Fri, 04 Dec 2026 21:36:08 GMT  
		Size: 18.5 MB (18512078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46dca31253ee69b7bbaed6713273a65e0587504fe2a66abbfa382506afda12b0`  
		Last Modified: Fri, 04 Dec 2026 22:09:38 GMT  
		Size: 59.3 MB (59333311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:614a247207d6b3208855c0aba43b5b545dd6f5cd4809ce804dac2eb2cd40b597
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7671416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaf5bb1725a85493aa27bc1bc9e0ea266cc42b99beb0f01e032107a0783afc38`

```dockerfile
```

-	Layers:
	-	`sha256:a226dfc24ae91709134028b3fc2943e16600c9399a7a4b93086f6d3ef9d52838`  
		Last Modified: Fri, 04 Dec 2026 22:09:37 GMT  
		Size: 7.7 MB (7663759 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:715ffb06563cc1712c3fe7b270c9196477541064a9a209130dcf73fa571b3cb6`  
		Last Modified: Fri, 04 Dec 2026 22:09:37 GMT  
		Size: 7.7 KB (7657 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-scm` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:c407a8dd72fd5d0bd023f53e7dd378649a2a5e24366d04abd1f11c60b9a0ff7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115087436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf7e4a81077626507a7859a03ae5d1cec85fd710316f81b8309ca152d1032c7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:15:01 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.9095.tar --tag 27.04
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:15:02.187559+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:15:02.187559+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.9095.tar
# Fri, 04 Dec 2026 21:39:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:0e2b3b0bdd6750dd044bf532e793c5d35abe3d8317afbff4456c5d23e9782589`  
		Last Modified: Sun, 29 Nov 2026 21:27:29 GMT  
		Size: 39.0 MB (39013787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:803b494dff11ef3f4d14caabe1669750b8723f2a63f06720a9bbc3be10f0393f`  
		Last Modified: Sun, 29 Nov 2026 21:27:32 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1991e149bb12dd29a5a2596d4238f5f746cc50d130cacba646718ec59ecc1378`  
		Last Modified: Fri, 04 Dec 2026 21:39:26 GMT  
		Size: 19.9 MB (19870540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d5dfa057fd6193c0a21b9be6aca4ad02ad1d73a55b2a2ab688c500f85bacbcf`  
		Last Modified: Fri, 04 Dec 2026 22:09:56 GMT  
		Size: 56.2 MB (56202717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:424d02729710ec6bf49933ff0882f49c50a54b16fd91da49b6762485eb9879c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7677788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d98fd7510462e563ff5cab999ded80433e69c78d79e8742d48e8bcd1388222`

```dockerfile
```

-	Layers:
	-	`sha256:99c3d8b04b44532781f01c2c773c83017762351d97a8f6b1ef2e826021f64b20`  
		Last Modified: Fri, 04 Dec 2026 22:09:55 GMT  
		Size: 7.7 MB (7670114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:917e58197686af72ad12ce6a8e2538397cbd0e6212d7997044988201e8012977`  
		Last Modified: Fri, 04 Dec 2026 22:09:54 GMT  
		Size: 7.7 KB (7674 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:9fd95ddbc415572a06897c9e26246d5ecfb1ad9b4b5210800e8e355106e0a3f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.7 MB (131668518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e63ae756174ffceb78f7483ec6f77041cb92aecb9b4a20325e1b8421d80959bb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:13:41 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.8962.tar --tag 27.04
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:13:42.518266+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:13:42.518266+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.8962.tar
# Fri, 04 Dec 2026 21:52:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:51da39a25c96e19217537ab7368b8176e6e1d074b915a2b3bad72e9e74f923a5`  
		Last Modified: Sun, 29 Nov 2026 21:27:56 GMT  
		Size: 44.0 MB (44036266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3362a082fe7a849437e37385e592265bded2fa92ab6f7da677618af9c6e7685`  
		Last Modified: Sun, 29 Nov 2026 21:27:59 GMT  
		Size: 393.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf80c7aa0d8c629d89d115596511236384b834a9de2b84c88d0be456ba020026`  
		Last Modified: Fri, 04 Dec 2026 21:53:08 GMT  
		Size: 23.2 MB (23218214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dde9d2b77f4f9529d0ea29c0afaafa3a5ff3b517a3780bbfc32d524b7f019eb`  
		Last Modified: Fri, 04 Dec 2026 22:09:58 GMT  
		Size: 64.4 MB (64413645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d8044f462b13617bd85d8aaa419934c55b4cec10f92892324a5d064cd660d211
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7678718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eb9c82acc9c6d4763e24abaffaf9b3d4b2d7be3e5220f1bf666ab230e792b17`

```dockerfile
```

-	Layers:
	-	`sha256:ec7157e7a126c9ca8260ab8a22d7b12578fdb345906007bcee462ef668eabc23`  
		Last Modified: Fri, 04 Dec 2026 22:09:56 GMT  
		Size: 7.7 MB (7671093 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4dfdf7481fafb0a4685e4558c75f1cf27c0085680f0e68b70916e41801a09433`  
		Last Modified: Fri, 04 Dec 2026 22:09:56 GMT  
		Size: 7.6 KB (7625 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:1ecce3e9b66b871dea36178170f5e3615c7436141d7e13b85b2e3f05281d5910
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.0 MB (118034423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af50097d18d0779efb7539cd998b637e3b2f6d296eac2796a610cf8c3d92a4a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.8978.tar --tag 27.04
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:13:06.545787+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:13:06.545787+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.8978.tar
# Fri, 04 Dec 2026 21:41:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:08:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:6e1a23e42ab39a44428df2199cd4a95cded6a72f0f4baf2e13d75594c15dd110`  
		Last Modified: Sun, 29 Nov 2026 21:28:05 GMT  
		Size: 39.1 MB (39123411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd875111b0f72ee07575df1ed0f653ded72691c7f8375e9cac1407f479d10555`  
		Last Modified: Sun, 29 Nov 2026 21:28:07 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6da55aa2592393f8a80e39a384b12e854c4780baa6e58d6e87951a1386563e58`  
		Last Modified: Fri, 04 Dec 2026 21:42:01 GMT  
		Size: 20.7 MB (20663514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86792628e6cb8d2427ff18a3fb5e81a979f6e3ab5b81bb62ac952bb9f111fba5`  
		Last Modified: Fri, 04 Dec 2026 22:09:22 GMT  
		Size: 58.2 MB (58247107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d2b3794f47e40e724fab31e02b26d0f38c20ec3630f34b02d4e6bf385a74fcb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7663980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f095901d856ff1fe5677cd9651bd7cc0642580506a548e11b93488296fa675dc`

```dockerfile
```

-	Layers:
	-	`sha256:ec94e70dee39ed0f6492ebdc5a5d7e0ab1ed61a6084069daaaa2bf5fe4ab5bb2`  
		Last Modified: Fri, 04 Dec 2026 22:09:21 GMT  
		Size: 7.7 MB (7656388 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60826cc27e3d04ad2218e8a0c160a8a8cca67787bad7ab2206362b1163114ce1`  
		Last Modified: Fri, 04 Dec 2026 22:09:21 GMT  
		Size: 7.6 KB (7592 bytes)  
		MIME: application/vnd.in-toto+json
