## `buildpack-deps:tenacious-scm`

```console
$ docker pull buildpack-deps@sha256:0241b37dfff8c5a7e073d340bcc6072fbfcd3a0d3f916a3292ccb2f7e8302141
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
$ docker pull buildpack-deps@sha256:f0349a77507cd845c8328d8b9e04318242838f414c47fdc0466287581007c366
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.2 MB (115222890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd5cf3dacfbd6033836e5e812107a7cf433f8ed74011528fbb0da93d41d65142`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:10:29 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9261.tar --tag 27.04
# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:10:30.527590+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:10:30.527590+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:10:30 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9261.tar
# Wed, 16 Dec 2026 02:37:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:29:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:8800b9acfcaa3eff8166f22faf2880fd56c07792b91897b38da7c9e9925c8217`  
		Last Modified: Tue, 15 Dec 2026 10:04:05 GMT  
		Size: 37.1 MB (37074448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2cae5b4afe985f27348e09fc43d49a763dd701a775125267ea128b2e13caf05`  
		Last Modified: Tue, 15 Dec 2026 10:04:07 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1d9d1faa54656de0b5735f80104e7202ae3e8661adf19793ed7215e051896fc`  
		Last Modified: Wed, 16 Dec 2026 02:37:41 GMT  
		Size: 18.5 MB (18534451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:772c8734201bf26df270d55fa8c27f111f85cbd78b562fa6ed3e54288939d985`  
		Last Modified: Wed, 16 Dec 2026 03:29:56 GMT  
		Size: 59.6 MB (59613599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ac127b806658984b47f3ff04c6fcd7d5ef0b67ff750cf2e4938dc398d18b236a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7846145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:238df6234980b2b1789040d8c0e7dc9c2b1292ce1906d51a8cea2a38882ea679`

```dockerfile
```

-	Layers:
	-	`sha256:793f0789b9cfbae0876bde4878d34ce94d20e3216503bd624d51896b49726e61`  
		Last Modified: Wed, 16 Dec 2026 03:29:54 GMT  
		Size: 7.8 MB (7838487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f6aa0d3a6a329da5b62787495c315c5c6b812918009e40ff74bdc536a3ad268`  
		Last Modified: Wed, 16 Dec 2026 03:29:54 GMT  
		Size: 7.7 KB (7658 bytes)  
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
$ docker pull buildpack-deps@sha256:5ab128dd5d52f0bbbcd3e9c48f02ef94c628c518124817de7386b168f767e40c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 MB (133709062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d85ac4df92d16f2e08f6809ff96031e988e9ddb3d8995cdcfe5591801457a499`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9277.tar --tag 27.04
# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:10:22.941082+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:10:22.941082+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:10:22 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9277.tar
# Wed, 16 Dec 2026 03:59:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 07:21:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:0165e298fe1f357530dcff055fd885869103ea4b66823b99aa38d1a86701a065`  
		Last Modified: Tue, 15 Dec 2026 10:04:34 GMT  
		Size: 44.1 MB (44068333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b7d2460fe2c7bc9b65cef819dc5c14296d81e8cb245dcab7e69994fa75ee97`  
		Last Modified: Tue, 15 Dec 2026 10:04:37 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7433e6d3d218faef5a510d35602ed1e5d396b456db1b7dd8f58a61e1d9dfebd`  
		Last Modified: Wed, 16 Dec 2026 04:00:25 GMT  
		Size: 23.3 MB (23251551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd432de664d18f45770b550412f77a2b1e029cce545d2f2d9ee0df980ed7f4b`  
		Last Modified: Wed, 16 Dec 2026 07:21:52 GMT  
		Size: 66.4 MB (66388789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:036d481ec8e2072099b2a9197da005092c53b900335ab95e1362d3048d5c7c65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7866148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e67710b478f1b2d29b959348988ef4a79d776b9177ff19f8ba0c5642096869a1`

```dockerfile
```

-	Layers:
	-	`sha256:a7f556323d2d945d2ebd370d7ea4286997a7b91ead496b5dc1e75a2840753995`  
		Last Modified: Wed, 16 Dec 2026 07:21:50 GMT  
		Size: 7.9 MB (7858522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04c3c67f9520e13dca0290387a2b642013e96a9cef5cac096b0d1e03ce4b4b2d`  
		Last Modified: Wed, 16 Dec 2026 07:21:50 GMT  
		Size: 7.6 KB (7626 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:76fbf935a4390e70c7bbdad22d4b50cd96c3207164384c2ce293a193d88125e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.8 MB (119750990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:820de187d35fb3439e8fb662fe7bcb911060be7cd4e893c47559c08e89b11edf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:11:13 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9197.tar --tag 27.04
# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:11:14.020061+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:11:14.020061+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:11:14 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9197.tar
# Wed, 16 Dec 2026 04:00:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 05:25:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:5958c15f2e79ff06656105d75bb7d830b5c13505ad87ecf73a0d36c7e6a85d87`  
		Last Modified: Tue, 15 Dec 2026 10:04:45 GMT  
		Size: 39.1 MB (39135876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4648e45a728b7935ac4f3ef225d60f9759ccd24a8da8eb4901ed3fdfbf804ab9`  
		Last Modified: Tue, 15 Dec 2026 10:04:47 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee7dfbc9e899d8f6b7ec778113f2554d3dde02363d9f849766e999b71fa7846a`  
		Last Modified: Wed, 16 Dec 2026 04:01:02 GMT  
		Size: 20.7 MB (20679548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f92d43986a7de26975ea1a80222fc6a5cb723d85c0f24dd917fdb2b9bf5ae6a`  
		Last Modified: Wed, 16 Dec 2026 05:26:19 GMT  
		Size: 59.9 MB (59935177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:0686fbaf5f475ac6f9c20f88fe8b6903d0d8c8b6d64fd65a31749cb38f46aa73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7851711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59e882bab80f31bfae1624079d8251025daca22699fdd79a8e20e6e0c02bb8d3`

```dockerfile
```

-	Layers:
	-	`sha256:d67b178291bdc377417506b4fb067ba2e933c7f6c2261a2f2a07a3fcba8c3aac`  
		Last Modified: Wed, 16 Dec 2026 05:26:18 GMT  
		Size: 7.8 MB (7844117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b62c4a6b43edeb7ce4361e22eff694f9ef1a971989e1c02ad42fed903576e042`  
		Last Modified: Wed, 16 Dec 2026 05:26:18 GMT  
		Size: 7.6 KB (7594 bytes)  
		MIME: application/vnd.in-toto+json
