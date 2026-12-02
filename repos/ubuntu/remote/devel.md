## `ubuntu:devel`

```console
$ docker pull ubuntu@sha256:ec0f92d6acd1e06954197983e05b9a9d66b1d8c34d1de4a6363242fbdfa0f28e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `ubuntu:devel` - linux; amd64

```console
$ docker pull ubuntu@sha256:8536f795731a4340110a5ea53e9636d948b89a17e0d390dc586e926710186db9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.8 MB (39825158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0a858d7ce49e16bc76c3e91ff32aae4a33c27fbb51317306d7ab9299cbc12a1`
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

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:1057f249816937b5c2b2a7b6945f75033cd5dd876747daf436f17c45f1d2dbd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3672033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a361d36fe2a44b6a874852caceb961474f204b71faabd3bf4125fbc1d894191c`

```dockerfile
```

-	Layers:
	-	`sha256:003aaee1b178f56bbd5f460a038b5f4f5c0fda53b108a452f00b2b64137ab9c6`  
		Last Modified: Wed, 02 Dec 2026 04:39:02 GMT  
		Size: 3.7 MB (3672033 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:devel` - linux; arm variant v7

```console
$ docker pull ubuntu@sha256:f1c3742c74bb23e38ff3a714fced6212b3851b772e3b0aead1378b740da9c127
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (37045866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bdc6f53dab7cc74bfb18615a4731b9cab312174ad1d7c93ea1c2b4bbe923bc8`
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

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:de50613f6360aa57d1ac1b12ed81378c3a31e833651d1009c5dcb791fe43c1a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3674397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c22472b1dd5cd2154d390f3118d3cf99508df9ff9a4b8ec95195df8a35dc327`

```dockerfile
```

-	Layers:
	-	`sha256:d091c865dc2d18e56ba4721863cd5dd4ff4183fb476c1e2d3fdb8d3f7962b366`  
		Last Modified: Wed, 02 Dec 2026 04:38:53 GMT  
		Size: 3.7 MB (3674397 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:devel` - linux; arm64 variant v8

```console
$ docker pull ubuntu@sha256:7e59bed1235aa305a2d341036902b9016f2c6d709b343d586e0e90eba9896f43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.0 MB (39014179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9a8c97998ae28b107218e2c66f3c9702e3b88b089569a4d189fb9ade45e24db`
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

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:6acdf8238da3d8b47dc21e887b4edd46b495e256642189b568e712067e453b3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3673087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:623d6f6f18232b47af0fac76b7b2ef0e2e13e001ae0594658bf7a344b325479f`

```dockerfile
```

-	Layers:
	-	`sha256:559c9dfb2959e1c70a5469d684d17eb16d8ce7340c16b2c8a4778bc1bf9c7476`  
		Last Modified: Wed, 02 Dec 2026 04:38:22 GMT  
		Size: 3.7 MB (3673087 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:devel` - linux; ppc64le

```console
$ docker pull ubuntu@sha256:791e7a16a2367f074f3290939ababe72e214944bd9ef44d7e69831827610b04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.0 MB (44036659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:477dcb16c0d301597092b0d90212eac51c33ae9fd5a3ef0595805027443a0b82`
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

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:35225d6143c14b5afa19470a1097e0a9826656b6d5f1d44232378fb59f585898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3676651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce7bd3c56d7a1167561a98df8175e8b8eb79ae3cc696fc94c675de2d96b12b22`

```dockerfile
```

-	Layers:
	-	`sha256:468c297c7dd49b56d9e5299740587d61c617182c82b3b6a376672d409b2c3200`  
		Last Modified: Wed, 02 Dec 2026 04:38:27 GMT  
		Size: 3.7 MB (3676651 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:devel` - linux; riscv64

```console
$ docker pull ubuntu@sha256:f50f86d99c29129814ba567bcda4c397ab4ee2550cbed7505a217c96f6b6e695
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45801473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2983a3dcc16c45fd30fe0982c7d27c3acce1794a21f1c1a9b03d8c10adcde0c8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 13 Sep 2026 15:14:34 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/.temp_layer.9729.tar --tag 26.10
# Sun, 13 Sep 2026 15:14:39 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Sun, 13 Sep 2026 15:14:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Sun, 13 Sep 2026 15:14:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 13 Sep 2026 15:14:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-09-13T15:14:40.321896+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 13 Sep 2026 15:14:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-09-13T15:14:40.321896+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 13 Sep 2026 15:14:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-60cd1cf8da9c0e3f5386a83c830ebaa7/images/.temp_layer.control_data.9729.tar
```

-	Layers:
	-	`sha256:864b10f5e568e494d76dcf7ba3314eabafe2514b95a294b7f543f2ac7648cc37`  
		Last Modified: Sun, 13 Sep 2026 16:04:38 GMT  
		Size: 45.8 MB (45801078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b6f2fee55364861096d4bd24daf345b6fa94f32a8f30fb7e875be7ed694831`  
		Last Modified: Sun, 13 Sep 2026 16:04:41 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:85a27d77ea2d0e7729ff68e7855bbffe0c8582e85aac48422ad87092996a257a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3744162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee58a841ccf75ea27a99f2f4e9a5907d9cc24dbeb17b3e54f55abb7ca738f2c3`

```dockerfile
```

-	Layers:
	-	`sha256:9170b0b7b5ee9b71a8b78895c8cb43dabed5f4e6768598a51e659a47ec6d681f`  
		Last Modified: Fri, 18 Sep 2026 16:00:50 GMT  
		Size: 3.7 MB (3744162 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:devel` - linux; s390x

```console
$ docker pull ubuntu@sha256:8e0388196bc5a4078d7eff7cab43efa9b75be8709aa1ce2c07b6e3114b9f56bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.1 MB (39123802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3cb9efe67015ad3c2e066d60979900cd95148af866e1826c1d9fb249d8bfd55`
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

### `ubuntu:devel` - unknown; unknown

```console
$ docker pull ubuntu@sha256:8cbb0b2e122b1c9ddf8a3baa0a7a576c55dc22bb7e33c63ef5ce58d55b150018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3674835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42ed15588ea11cc6f74a98ba5097a4f3be801e2c6b4758b12449ae437fc8b97d`

```dockerfile
```

-	Layers:
	-	`sha256:0f514a8c5f6c0648b37d5c820e65ae8cc743f04d69da78027bfb268e62cec367`  
		Last Modified: Wed, 02 Dec 2026 04:37:15 GMT  
		Size: 3.7 MB (3674835 bytes)  
		MIME: application/vnd.in-toto+json
