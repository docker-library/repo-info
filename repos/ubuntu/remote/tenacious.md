## `ubuntu:tenacious`

```console
$ docker pull ubuntu@sha256:7fec79927483b230c88ff0ef4e434fa3d30845463f0fb4a6eba711034f0b5079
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

### `ubuntu:tenacious` - linux; amd64

```console
$ docker pull ubuntu@sha256:ffebdb996e106cd47c03be9e840c7fb3bb020a00e7cd4d27920dadd75b86a7da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.9 MB (39947950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cd75b2a5432a3c5a9ab695f39d201ab97e0f5689b59fc426593f9ecc84acdda`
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

### `ubuntu:tenacious` - unknown; unknown

```console
$ docker pull ubuntu@sha256:256f5eb9e6b2ad00791055bab4bcd7d58e6e22d6ab87f423f5fe3d2c49427618
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3824512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:729b4749a613ff7ccf7f7afe562fef210d97529da2fcb2198a4bfea6ac014af2`

```dockerfile
```

-	Layers:
	-	`sha256:8862114ba20de41ad038966ed2fd0ea68d2cd338431918e1af7339dd200eab04`  
		Last Modified: Wed, 16 Dec 2026 01:14:52 GMT  
		Size: 3.8 MB (3824512 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:tenacious` - linux; arm variant v7

```console
$ docker pull ubuntu@sha256:5f7d498082a16063ccc09192e1ef2646319fe260d7425eb41de71c11bee99357
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.1 MB (37074840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d93b2f9564447aaee4cff72eb26375c393dcfb681341cbdbf4a2f3f7adc6dc8`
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

### `ubuntu:tenacious` - unknown; unknown

```console
$ docker pull ubuntu@sha256:f1ad22e715411c8f6cdc2e7d100b2db86d0665e3c3aa4e8f1ff6333589eefa3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3826876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3aa1a2f9513ee923b1156b111adf182c116e4ac76fec9b4d0b9df7cf456342e8`

```dockerfile
```

-	Layers:
	-	`sha256:8afbb40f62d3a5b8d29bbe5a4cb0c3358239e1adc757ca6e38b634107dcfb13b`  
		Last Modified: Wed, 16 Dec 2026 01:26:23 GMT  
		Size: 3.8 MB (3826876 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:tenacious` - linux; arm64 variant v8

```console
$ docker pull ubuntu@sha256:5ef0ceb8d03c008b6ca6af81fbf4d752b6eeb361e15b4d0407e26511e983018c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.0 MB (39048959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18d88fb666ca076f59fb86280978d42e7635db4688b3e4c830ded3b58c9005a0`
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

### `ubuntu:tenacious` - unknown; unknown

```console
$ docker pull ubuntu@sha256:9a89f18f3a3d87f8b6a80d46bb64b45a257e546d088afaf18f475dc7f703a83c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3825566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c86fb22326115e0968e77baaf489f356e317df1921460c1f28ff5baf4888c78`

```dockerfile
```

-	Layers:
	-	`sha256:6021887647579ae3abda461c7b37942319394dc2baa47af069e765af067c4bd9`  
		Last Modified: Wed, 16 Dec 2026 01:14:36 GMT  
		Size: 3.8 MB (3825566 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:tenacious` - linux; ppc64le

```console
$ docker pull ubuntu@sha256:bdc37405198d942825207f7c1f394abad168f4b948103ef38a0a196074fdc530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.1 MB (44068722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac9f01c2a69cc8fde54cdc08799e91cc4bba65d303966f3a75cc9622167fe82e`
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

### `ubuntu:tenacious` - unknown; unknown

```console
$ docker pull ubuntu@sha256:ad012d0afe885ad1f3d0d26e591cc72db3fa3470dc65ef73e17569a969ec402b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3829130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32543e4f32eac9a63d5022c0314e7efe5ba6e8c85f2ecf5ccb74ecf431d604b9`

```dockerfile
```

-	Layers:
	-	`sha256:c76af33763751852be854f608e8bfb6d3661b8005ecc49de650995e0a0b0ceed`  
		Last Modified: Wed, 16 Dec 2026 01:27:34 GMT  
		Size: 3.8 MB (3829130 bytes)  
		MIME: application/vnd.in-toto+json

### `ubuntu:tenacious` - linux; s390x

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

### `ubuntu:tenacious` - unknown; unknown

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
