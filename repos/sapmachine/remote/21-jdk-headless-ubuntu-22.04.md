## `sapmachine:21-jdk-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:bea2ecbc6202ff07dfbd870176be7295f7d00e5e13d0f540c51b277fd3541abd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-headless-ubuntu-22.04` - linux; amd64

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

### `sapmachine:21-jdk-headless-ubuntu-22.04` - unknown; unknown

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

### `sapmachine:21-jdk-headless-ubuntu-22.04` - linux; arm64 variant v8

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

### `sapmachine:21-jdk-headless-ubuntu-22.04` - unknown; unknown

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

### `sapmachine:21-jdk-headless-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:65e706e2b5189d3f768e28cae4a9e081cfdbb092c11175fb4130acd178236c84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **252.7 MB (252682598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd817a34bcf5364044d4d8daf50beb85755fa5566321e63b977dc054cc0b07ff`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 05:20:15 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:20:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 05:20:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2d90a027055479463506d6446d72aef10c5d83f532279b6b02e3c6593b202`  
		Last Modified: Fri, 20 Nov 2026 05:21:00 GMT  
		Size: 217.7 MB (217660936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:b843a5031f7a2821e3c59d06378a0cd1c566d216508c64f22fc2c44e8b580746
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2387951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84c486e953507ab070efc507fbf7d51d4bdf01a4f6a6981edee1fce275c91f36`

```dockerfile
```

-	Layers:
	-	`sha256:61b1367c5e1eb7253d7b296326518711c7b6d69fa52eb8c0c35982fb6c5f993f`  
		Last Modified: Fri, 20 Nov 2026 05:20:55 GMT  
		Size: 2.4 MB (2378270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a878d15ba2313c1cbca73ce2034e7e9c9e12f61ac5ee27e4fcf6924a1637e6d`  
		Last Modified: Fri, 20 Nov 2026 05:20:55 GMT  
		Size: 9.7 KB (9681 bytes)  
		MIME: application/vnd.in-toto+json
