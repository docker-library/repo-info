## `buildpack-deps:tenacious-scm`

```console
$ docker pull buildpack-deps@sha256:cab0b10ec6688740bb6f74b9894f0f268a6a099375d817642901acc5ba2af0ab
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
$ docker pull buildpack-deps@sha256:33be8ebf8883effffd62305775786a512c3792456c7c2b5485fc5da17f4a4c25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.7 MB (117724990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:042c9d548b0f1df51d895430ea9936125f189a6fe8c3e0fe3974bd4617f4d4e2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9241.tar --tag 27.04
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:05:56.621457+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:05:56.621457+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9241.tar
# Wed, 16 Dec 2026 02:25:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:26:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:687cca50abbec36c2bbea8c11568cac630d4a6f723ae19ccd2d19a7eb1b0be52`  
		Last Modified: Tue, 15 Dec 2026 10:04:24 GMT  
		Size: 39.9 MB (39947561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1954df2c73711084787887c4ed4eb99c4405fa14ee1d14d31ec6c407b1026cc7`  
		Last Modified: Tue, 15 Dec 2026 10:04:27 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81d8593b29afe67bdda995e724516f53f5ff938f2571ae1dbd59751a70270808`  
		Last Modified: Wed, 16 Dec 2026 02:25:58 GMT  
		Size: 20.6 MB (20554872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5062609b538b14caac24050cdf7e0ee4aa8da9f52f04b1f9a9f355c9547d1ddc`  
		Last Modified: Wed, 16 Dec 2026 03:26:49 GMT  
		Size: 57.2 MB (57222168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f5b11aee4b122e51499ed0b73b8abe4e2d38ec5cc80012862e0d92cc42646694
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7845173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2a47ebcd547afeaa59f90b089c10cc10ab7a0cc9af5e052b617b63b211d7b03`

```dockerfile
```

-	Layers:
	-	`sha256:b8056f1509728f0ab7c8b0ab29808be93539584cebf9800d04ab6a95e71d498b`  
		Last Modified: Wed, 16 Dec 2026 03:26:48 GMT  
		Size: 7.8 MB (7837579 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:423ac2f496208ccb820ac8514f06542eb4cb1592e3979eaa43d59f3aeeb94cba`  
		Last Modified: Wed, 16 Dec 2026 03:26:47 GMT  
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
$ docker pull buildpack-deps@sha256:f7cca23ba637a217f46a916fb1fafb85872ca37ce9f41b5195bdb739c36f6ef9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.5 MB (115540982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b7471de1f82779df6d68c473f510b2c855e4f78b477019e9c2d3f40a753b3b1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9320.tar --tag 27.04
# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:11:08.650257+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:11:08.650257+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:11:08 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9320.tar
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:55:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e7219918f42846b5fa68e65941c67123580997e9fd5692a15d0e16957f890fb7`  
		Last Modified: Tue, 15 Dec 2026 10:04:15 GMT  
		Size: 39.0 MB (39048567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c4f5522c347ebd8265a5eb524c218105434577b6fc18bf21c6f890334946743`  
		Last Modified: Tue, 15 Dec 2026 10:04:17 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9045b6fe43e8dfa92f2cf959aee801d0276ee3f0b9d1086edcfe2b00a36e688c`  
		Last Modified: Wed, 16 Dec 2026 02:26:35 GMT  
		Size: 19.9 MB (19893632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d9b6ba64c1ada6f757a5992e3cc6ea75434825e100373f87f3346dda9793b5`  
		Last Modified: Wed, 16 Dec 2026 03:55:31 GMT  
		Size: 56.6 MB (56598391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ecab9485157aa0f74910f56c9864423810ccdea14bf0d925b64bb38d67241493
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7852516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bba1c2a90719d048d85be842ed7cf9eaaded5367a050f1457cf4f66f43f3e1e0`

```dockerfile
```

-	Layers:
	-	`sha256:8cbdd0795626b0604161233938ed7683ad7a97feb996e665c1d505abe9f457e2`  
		Last Modified: Wed, 16 Dec 2026 03:55:30 GMT  
		Size: 7.8 MB (7844842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ccfc01b6da8eb94140372308764e4c26dbacb1d4e66a144b6b1f5367d30f8578`  
		Last Modified: Wed, 16 Dec 2026 03:55:29 GMT  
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
