## `buildpack-deps:tenacious-curl`

```console
$ docker pull buildpack-deps@sha256:0d36a7f53462988bfcbefef2f2a72c107a9d1e976b39b61a21b935e402ae3dec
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

### `buildpack-deps:tenacious-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:72e8b4f8228ecfde42d8ace3c78a46786bb4994054091bf28c1f0f375606b286
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 MB (60319847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d925cc3a3a2098339e1bed943101ac162db02bbee5993d936699ae335022948a`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:06e48697547ac2eb49d497ffbc6ed978d791879231050b5a535a706c3e97fdfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4396650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ec84b68ab7a568b95024f5360fc5af8aa28147ed731b1d168222accc471b8e1`

```dockerfile
```

-	Layers:
	-	`sha256:953ecf111123317e0068096d89256fa585f7933557ce5fd1e31c35deff6715d9`  
		Last Modified: Fri, 04 Dec 2026 21:39:14 GMT  
		Size: 4.4 MB (4389398 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e79a218af8b96e1746a9657c2ac842cd435795a0432ac021f9511c87365575c1`  
		Last Modified: Fri, 04 Dec 2026 21:39:13 GMT  
		Size: 7.3 KB (7252 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:43502bbb1192c2f9f648e664d0ac576c64c480bb5e5adb0f2e8e282dc9307880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55557944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:214653668a90a1aa098a9dd99aaf77f61c82eafbb3529454d5b74253621df32a`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:5d5c669e35afd373a9c19cf9f128da01a83c9c3b3c2c45524b5f86e32d1d110a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4399204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63059d7168c35787f3534269546fe3b669f2bda301dc3408a29cedd6ff1953c8`

```dockerfile
```

-	Layers:
	-	`sha256:9bfc722f7f086f7bea04aaa744a845e377d9e43f54cb0a078be3a040144424ec`  
		Last Modified: Fri, 04 Dec 2026 21:36:07 GMT  
		Size: 4.4 MB (4391888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:831fce007f6b0f21f0b711dd6d9e64193e73e788e06e1df334e94d6019df16d6`  
		Last Modified: Fri, 04 Dec 2026 21:36:07 GMT  
		Size: 7.3 KB (7316 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:9e9dce66fca4e168b5c1e1b6f14e4c3c79f597483f836438d08dee15721ec291
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.9 MB (58884719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55492c6f26eddc0c2c4e4631f11be2dbacfa68c44eaa6fae3a7b4aa9193c956b`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:fc957ec7f33ee74554b0a6f646e65d3e6c291d6955b779cf0f9c13899de6c615
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4397850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53afd8f65d2976a56d7a51aaf2a34700f4dfeb75231bc0fd489d2b7ca39b1f59`

```dockerfile
```

-	Layers:
	-	`sha256:f328a2faf6bb23ef71612a3acc4aadd9e7ca01aa79490409a3a7b436f8b39568`  
		Last Modified: Fri, 04 Dec 2026 21:39:26 GMT  
		Size: 4.4 MB (4390518 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4eb3259bf08b26b8811bcff7f3a6fe53ff56d7269d534ed662e1bdf46b5171b8`  
		Last Modified: Fri, 04 Dec 2026 21:39:26 GMT  
		Size: 7.3 KB (7332 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:0f307468f064420208d852a36e725af04822b5d4d975af2ea098f733de5b12c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.3 MB (67254873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa149e3113e84ca3f7e40b4d3c61b2f867708ccb1f03880217cf8a0cfacdbb57`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:89953d227b370f7e3d72eb9467f3bb0c6e2e4a90ecdedbd27d8c60d8a39960b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4401611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c1194ffb2880f84e8feb6600ccd0cbe8aa2376d4edb3e15ef237e5f62e9459f`

```dockerfile
```

-	Layers:
	-	`sha256:c88285597ff7b50299870348d9a9ec66f8d4561f912cb0544e5bd920c30dd19b`  
		Last Modified: Fri, 04 Dec 2026 21:53:08 GMT  
		Size: 4.4 MB (4394327 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3291ed02ecc448f8f8ff7c691d30db30d1b3ccfdb2fa5daa9f2d2bbb239595b1`  
		Last Modified: Fri, 04 Dec 2026 21:53:07 GMT  
		Size: 7.3 KB (7284 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:9d0d530325cd631c258132c5d19cc8ab2434ff83e8c9159983b7554f906e914b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59787316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31861f529d8c51db4b6b1ec67b46a05872949c213554cba42addda4bb5cf7782`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:37b5dea631e828f13bd5e2b036008ffacb7de32c19bb4bc347787909a00ab884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4392305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58463dae093803a9f6efa963e19a3f0e588ecaecd79452ace0d4a85af7f84544`

```dockerfile
```

-	Layers:
	-	`sha256:df0d1ac0e73f8cd7d0cfdfbc36d0e527fadda1c6fa02dc28f553b726e2ec9c32`  
		Last Modified: Fri, 04 Dec 2026 21:42:00 GMT  
		Size: 4.4 MB (4385053 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ab3d118fb561efd3ba61a96545f6847ec18fe527b8ed65b85da01d1b41d6062`  
		Last Modified: Fri, 04 Dec 2026 21:42:00 GMT  
		Size: 7.3 KB (7252 bytes)  
		MIME: application/vnd.in-toto+json
