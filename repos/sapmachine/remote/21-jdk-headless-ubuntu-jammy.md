## `sapmachine:21-jdk-headless-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:269bd031e10c787cc19521dcdeb7e428e0a3ba73ea4cf8f5e9a04a2117653299
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-headless-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:2a57209d19158700a1d89856163fb67e11301acc144696a09a4d961195566a88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **248.0 MB (247996148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4de4fe374de3232add39ffa0d98ad9238c8d1bba7e3a86bcaf8a4c41176ac70d`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:01:44 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:44 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95239439d3d960a26aa5dbc669d0509d9e03b0992223c9669f68cb7e60d23de5`  
		Last Modified: Wed, 16 Dec 2026 03:02:33 GMT  
		Size: 218.1 MB (218118940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:fc0d266fb40fbeecf3907163fa19a670ee69001e5ccfd94110cff0014dfe043b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2405470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80acc9c89935479da6e902a18de64218fb86f9a3dd5d2b0caa8888fbe2cc6fc1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5375c14a37f2a9c794f20b59bb25d3e309d2af8a91d1e332fd0157e33d9901`  
		Last Modified: Wed, 16 Dec 2026 03:02:29 GMT  
		Size: 2.4 MB (2395832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b40077c5987e07115090baef572908621e89465fb170431c9d3ded5bcd34bf9`  
		Last Modified: Wed, 16 Dec 2026 03:02:29 GMT  
		Size: 9.6 KB (9638 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-headless-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:18221289a13f983a5d5ca3fee6558665635c3afdb7e93f6b52f8afe4c57dc9df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.1 MB (244113051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1673773ec5ea45ac2cd2d816bc9e78b360fd1ee3d185d59eefddbb0acf48920`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:15:27 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:15:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:15:27 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da09bcc9c3fa566c641deef4eb9d89a675da479689d72aa3b110fbb1055f1c07`  
		Last Modified: Wed, 16 Dec 2026 03:16:22 GMT  
		Size: 216.3 MB (216302684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:668456d92250dbfb08e69b4bc24afac0ecdb0fda3e6c52f07aae7717935499f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2405246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:242d3a3a5838a3b50f532aba60ce62bc35c81f5bb32a049eefc94025359e288d`

```dockerfile
```

-	Layers:
	-	`sha256:2f3f5a3367f7a519ef369d6dcb1934aafdad5aabc4b5df9c545de1b8a1da8ca8`  
		Last Modified: Wed, 16 Dec 2026 03:16:18 GMT  
		Size: 2.4 MB (2395504 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e54c897a4317447f511e1ce7c42a2b1fcc99e38add3434c49b9858289651662`  
		Last Modified: Wed, 16 Dec 2026 03:16:18 GMT  
		Size: 9.7 KB (9742 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-headless-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:3e581edc32193bc64fe615c6a3fcd7a35f1fde6de1db4a0cda2e569c0d82f120
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **252.5 MB (252499577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2574deea263c66358a5b3fb46e72224e72fede4c3818edab82d16c84181f347`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:58:17 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:58:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 06:58:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ab2f9c1e2fdd3d2389ad7b3854b3c41914bd04d7ec452a06f9d1abf388fd911`  
		Last Modified: Wed, 16 Dec 2026 06:59:40 GMT  
		Size: 217.7 MB (217668584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:fdcb91dd18d82adab05d57e12b0780bf3bc2b370f5ed61f6f9211ed1a78caa3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e49c5d26c26e63329fe57170c1343481c5be5016354a39ed3b14a145d7186ca`

```dockerfile
```

-	Layers:
	-	`sha256:3e5fd4498f4ec3f3412fb2091cad6e043bf379ab3600df2931325b7a21165a63`  
		Last Modified: Wed, 16 Dec 2026 06:59:35 GMT  
		Size: 2.4 MB (2392914 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbbd0ed26e8e634fa3433ab68ae038371448e0c725321c9921dd86122d496587`  
		Last Modified: Wed, 16 Dec 2026 06:59:35 GMT  
		Size: 9.7 KB (9682 bytes)  
		MIME: application/vnd.in-toto+json
