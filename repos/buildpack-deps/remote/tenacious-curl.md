## `buildpack-deps:tenacious-curl`

```console
$ docker pull buildpack-deps@sha256:88b83cc66a1cf16bfa45a55ebfa32aacaaa7845ec989e575dcb0e859210f5b0f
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
$ docker pull buildpack-deps@sha256:2a1b86147690dea69c4a203ddf853b3c950e2f5407df15c99ab0d484e8fc7102
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.5 MB (60502822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa29f2353fc9da40f3bd94e4c7f10a886a4b7345ae289eb41634113853120b5e`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b8b8602a505507199090290a0304cc53d0b4165add4e8541a2184baaaaf95415
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4551801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4567e55be9feac174bbab113f5966c4e929578f09d33ba61f477426de0cc8bf0`

```dockerfile
```

-	Layers:
	-	`sha256:0a42f20ce448cef8427f45b85f5ee87b4bb464371fc0e977b23f8fb473d2a6e7`  
		Last Modified: Wed, 16 Dec 2026 02:25:58 GMT  
		Size: 4.5 MB (4544549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf944be44e68b871deb72f9a5f1816d032104e3ac03828f26a1add5401756964`  
		Last Modified: Wed, 16 Dec 2026 02:25:57 GMT  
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
$ docker pull buildpack-deps@sha256:66cb74f97685ff11654ee984419158569fa420db59acaefd891f08afef1c9e9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.9 MB (58942591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5ce94909e980a987aa0b6866a9187204c01225b4243d030d2645c4b4300858a`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8fe4868de0f0d7b2787b26c0d5acac8408f0a363d1352225814850ac690071b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4553001 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fe20ac509b96010e5b131a7e49a0aa6a8e9d62e1ca0fec1f50c5d4507ade28d`

```dockerfile
```

-	Layers:
	-	`sha256:188d841032c4c140ec64cd0f6bbcffd893022dacfbcf49701fc64f28b4a0d428`  
		Last Modified: Wed, 16 Dec 2026 02:26:35 GMT  
		Size: 4.5 MB (4545669 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd67d7742d02a444d30456ed5d2511f22ae5f33facd5e0418a59d51307f92afd`  
		Last Modified: Wed, 16 Dec 2026 02:26:35 GMT  
		Size: 7.3 KB (7332 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:1d12e789571bc728f7b9378a666d7b7211691e152b558402a9972c7169ea7de8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.3 MB (67320273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feeab704bb0aba412fda13e6463702bec28027c80732b4b87363666eacf40cd4`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8ad796f3ed9a469dff66c714ea08f9d087a7321ddb2d05fa1da5d856a552c5ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4556762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9593df26a657cf130fd95ac47d6e0cc0fd07329a36ccf23599505f80a3287e1e`

```dockerfile
```

-	Layers:
	-	`sha256:0e2af4376af46e59d8a57c1a89bfd523befca2bdaf98d1ab5c27748fdbc9b0fc`  
		Last Modified: Wed, 16 Dec 2026 04:00:24 GMT  
		Size: 4.5 MB (4549478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:508f2b6c69b90fc587df1af3e4ee7a339a3aa44486540e9f1d26908c8fd7e393`  
		Last Modified: Wed, 16 Dec 2026 04:00:24 GMT  
		Size: 7.3 KB (7284 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:68099fd4b86ee3ca8729f35c452a780cd63dc86f7db62b941ab84acaf08c81a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59815813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c26ac3de484a22a2389162343bf927428fd6978c5ccd74479e7a9a8374bc053`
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

### `buildpack-deps:tenacious-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:dfa03d03255ea0ec60356f893aedfbe56dff1d6cc92869936ccf343f220754ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4547755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbb6483badf24904e2832f06728962220cd3f0bef496f12875779e36f81cbf75`

```dockerfile
```

-	Layers:
	-	`sha256:9eeabf00d63b95b42285abb22c605190c91d2b9561ef60cdea76abac8175ac40`  
		Last Modified: Wed, 16 Dec 2026 04:01:01 GMT  
		Size: 4.5 MB (4540504 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35240d95282b1cc0bacf96ed732a20f70d630289229d4a5b98b7d116c906add4`  
		Last Modified: Wed, 16 Dec 2026 04:00:59 GMT  
		Size: 7.3 KB (7251 bytes)  
		MIME: application/vnd.in-toto+json
