## `sapmachine:27-jre-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:e752b7fb0cfc5ae7d9a763ad835391220dc3007f2bbffccf4e3bef042e63ca15
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:1664fe106385fbe4650deade679d3a5776aa58035f36e20cedaa1b767449232f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88869525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a4a63e17c9224ab1a4ae50e5f6e7af1f7f74ea143ea6e482e31d25368721fc5`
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
# Wed, 16 Dec 2026 02:58:36 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978d0ae8a9b1757afde02835b7e2e287af82d1889adecaeb3f3d460f15a17513`  
		Last Modified: Wed, 16 Dec 2026 02:59:16 GMT  
		Size: 59.0 MB (58992317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c6386e83068d6e3d7c05792c363b9238920b197ec688f501448566b442345681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9484e7794b0e30a96e40fd915b506e93d9537e514cffa85f0ecc99bee9c7efee`

```dockerfile
```

-	Layers:
	-	`sha256:37ff43b685293fd7f28967054c5ae6c23feb3980ff3e882d39851a6891858f50`  
		Last Modified: Wed, 16 Dec 2026 02:59:15 GMT  
		Size: 2.3 MB (2315596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ec3f5224193ca6ec821ab7965d8485c0786ee6cd7aa44051b6925d094bb07b4`  
		Last Modified: Wed, 16 Dec 2026 02:59:15 GMT  
		Size: 10.3 KB (10316 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:fd182b356713a01ad9a78aa03ec1dd30b1381f9a7b6767cc9b562e0be08d473e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.8 MB (85807749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ce4ffebf8fa9cf8bbe3aa0e3a47ab9617391a83f9e4c888356971eea33b157`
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
# Wed, 16 Dec 2026 03:10:56 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98be6e1e1784a360443d1f87168e9802fe4b41cde3b3f80509043c1c63b85678`  
		Last Modified: Wed, 16 Dec 2026 03:11:38 GMT  
		Size: 58.0 MB (57997382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1d05257b072b7a164f89eade68734ad53740b6c99395c2d1d74ead747c4775f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b57c8ea8d1133dbecc92b6166189b0395d969631deb2e0aec00a9e153cb49d05`

```dockerfile
```

-	Layers:
	-	`sha256:81dec0905915b24fc1f1a738414f129bd55c65068fc46e3262faa4d3522d934e`  
		Last Modified: Wed, 16 Dec 2026 03:11:36 GMT  
		Size: 2.3 MB (2315289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67581fee0fed2c39433869ec0c8655dbf038fe16f7949a3b50a2be71461e652b`  
		Last Modified: Wed, 16 Dec 2026 03:11:36 GMT  
		Size: 10.4 KB (10444 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:1c147fbe69daf26f0c3e5ded1ee2bc3a376782569960fae05376d95a7111dbd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.0 MB (93040540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e026650b9302761d875c6032b7b278a2ec5180d5f2593c20afe4d1b0f921eb28`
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
# Fri, 20 Nov 2026 05:13:00 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:13:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Fri, 20 Nov 2026 05:13:00 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40f4cffed8ba453fbdef15bb17945edf287ed2bbd46c9842623daa1700a2caf`  
		Last Modified: Fri, 20 Nov 2026 05:13:28 GMT  
		Size: 58.0 MB (58018878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:098da8b27d9c8868ae26555ce88842768e71f7a332a027c0d71d82612ec28d2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2309734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43dfbceb276392be2d0bc8d196710e9b238d03e60244f2dfa7e3753474770066`

```dockerfile
```

-	Layers:
	-	`sha256:90b2908f9b3b7d694eb3b775650468d07c1e52eaea2f5a9234d34200f5eaca44`  
		Last Modified: Fri, 20 Nov 2026 05:13:26 GMT  
		Size: 2.3 MB (2299362 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48ad8b2972402a9d8f187fe644775554c7fa4aa100bd86ddd7277b54223ade17`  
		Last Modified: Fri, 20 Nov 2026 05:13:26 GMT  
		Size: 10.4 KB (10372 bytes)  
		MIME: application/vnd.in-toto+json
