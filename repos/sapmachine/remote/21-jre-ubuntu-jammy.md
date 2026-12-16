## `sapmachine:21-jre-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:2a167e8a390d4aeec3bc6ff7b4fb5cb0dfc5dbcf4986030b513846871d6160a0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:c47fd9f83acf1960e40cdb735b77394fedbba88b9decfb2ce742b8049f53bf35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.5 MB (93475336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62d0b0ec69c15f90eb01d3b6af084d69f9e43f034384eea2d55a6ff3b112aafe`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 03:01:38 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:38 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0094bec4fb3a1b33bf3efa799c76876e9bcaab70f12c4fced4dc34733008d976`  
		Last Modified: Wed, 16 Dec 2026 03:02:18 GMT  
		Size: 63.6 MB (63598128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:83286f3e0c5e157c099e586358420652724102c2477af4bd724628baa625a7b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2574096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0ba8e120c50a155e41af4a12d40f86d1d66aa6ed7a360f8b4e7442cd1584fc7`

```dockerfile
```

-	Layers:
	-	`sha256:6a7300c1579adc3e4a3ddb8090dc4db7b714c51292816a6d10e0feef27ae5c0f`  
		Last Modified: Wed, 16 Dec 2026 03:02:16 GMT  
		Size: 2.6 MB (2564574 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0da761425b21513bf0854415f66ff0f743cf7af1ff3c71682704ec9895691399`  
		Last Modified: Wed, 16 Dec 2026 03:02:16 GMT  
		Size: 9.5 KB (9522 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:d49cc7ad34f9fdbb8f18d80419bcdc085a4e26ed9cabcf9616e2ed1eae80ed93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.6 MB (90565065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3410672c93c9252fa2b0d1e5644e2ad34d1ff06eb33be10f350ef000e07dedf2`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 03:15:09 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:15:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:15:09 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3593afbc71a0c1c335bce54c08f3f77b9a2936e45773b9d046ad6bd9a880eae0`  
		Last Modified: Wed, 16 Dec 2026 03:16:02 GMT  
		Size: 62.8 MB (62754698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:202e9569ee85e0abde64dd0f16b75120ec860f6e0fb0fb8d5337ee130da4a2fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2573882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3090dff3cca8c70a7ba48d9fa1e24b2d5bfb90abd2874d044da18cacabfcd38`

```dockerfile
```

-	Layers:
	-	`sha256:5f99ed5f4f1f164c84f8252d9971a955fef709b8f6d479bda2bf47b5f7335446`  
		Last Modified: Wed, 16 Dec 2026 03:16:00 GMT  
		Size: 2.6 MB (2564256 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:469e154130b73c0ec3ab6821a5d181e03d69e39113622217fd8c09ac2d959ec2`  
		Last Modified: Wed, 16 Dec 2026 03:15:59 GMT  
		Size: 9.6 KB (9626 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:b49da7f059ad4f357be6a27e95ff7ad00a48cf0b24f15a9466250a50973ce759
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.3 MB (98332807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bed99d89849569665b159fcfb16676429a5efaf27e2b46d97b256eabe3f4f42d`
-	Default Command: `["bash"]`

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
# Fri, 20 Nov 2026 05:19:42 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:19:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 05:19:42 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c389d75ebcc7550260f0c2ad907087171d9312b99009b1d92af06832356529a5`  
		Last Modified: Fri, 20 Nov 2026 05:20:10 GMT  
		Size: 63.3 MB (63311145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7618743cde95239ad2f021a705723b6fd6dcb10a102a297554c7c425c7d7073b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558413 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ca667d85b648e783f08974cfdc67cb4d3a3f41a3317af9a3b27f7b836f89ac8`

```dockerfile
```

-	Layers:
	-	`sha256:60851ae9469778347ab4bf9b506bdeb01a82c5c3753032ed7cfe2e6f12cbdbef`  
		Last Modified: Fri, 20 Nov 2026 05:20:08 GMT  
		Size: 2.5 MB (2548847 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e64d2119e7e3d6951d2fa78787644f69a8047bc19d03047f71a8541c99906fc`  
		Last Modified: Fri, 20 Nov 2026 05:20:07 GMT  
		Size: 9.6 KB (9566 bytes)  
		MIME: application/vnd.in-toto+json
