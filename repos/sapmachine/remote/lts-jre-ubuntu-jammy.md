## `sapmachine:lts-jre-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:07dc8eedf292835ff6b656e4c281c473bc784211449ed912bc627458600307ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jre-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:2a7bdff62b3da49e8308082f4ee3f4099612d78a9a1423fe95620db80e6ba4d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.5 MB (90488735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9382303df78adf6f9b7f850d8d830b679f5299c92b070796d7ac5f43b2078135`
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
# Wed, 16 Dec 2026 02:59:58 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:58 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0109c08f0364e5efcf6a8d6dd0424d09a56be09c874bb01c49cf7a5e87ed8b4`  
		Last Modified: Wed, 16 Dec 2026 03:00:39 GMT  
		Size: 60.6 MB (60611527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:fcdcc6f457c3fe66d4ce13bce3bbdc2087063a0407cf019d03042a047c58ce21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2579915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6e5d967769b41d34b737790510cf0f7b7975f9a4a0e69483a5a40b9ff7e7cf5`

```dockerfile
```

-	Layers:
	-	`sha256:94d79cb26ba38c46e7b33ff4b0bd65340bca9d479ff7971bf810acad533b51ac`  
		Last Modified: Wed, 16 Dec 2026 03:00:37 GMT  
		Size: 2.6 MB (2569730 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d162838ba11a5879c7bbddeba534524cda97777ca86c0fe730fac1fe4b74bc7`  
		Last Modified: Wed, 16 Dec 2026 03:00:37 GMT  
		Size: 10.2 KB (10185 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:e07ee6e18475b46b349358622e412faf98f39b48a1c99b2da9f05dc06aebd0e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.3 MB (87328085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:130f2d616a3ca5a069e95c3a5da9518c0ba0ca8d62e2c1d0b9b0741806cdc50d`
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
# Wed, 16 Dec 2026 03:13:09 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:13:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:13:09 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3428c4c3fb8f79d7e523929279b2f9518c442d4aaa286735ab348c2e9a10da56`  
		Last Modified: Wed, 16 Dec 2026 03:13:54 GMT  
		Size: 59.5 MB (59517718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:e16912ee2bcd9bf0f55788ce3cb457c71b4c72280b23d12371068864513f35bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2579746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d98892455757c6e766052659010caa6d916d10431f8befb1a680ae9a6800f2`

```dockerfile
```

-	Layers:
	-	`sha256:371e3b1397f2ed431a03229511f30393f1095423144d00a874f597106260bacc`  
		Last Modified: Wed, 16 Dec 2026 03:13:52 GMT  
		Size: 2.6 MB (2569433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1306acdc5a0f21a38bf0554912e866f1752b6f5b517d85a1248fe8bf29a38bca`  
		Last Modified: Wed, 16 Dec 2026 03:13:52 GMT  
		Size: 10.3 KB (10313 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:658539d030b2cd581ffaaa19e3e91f133d3c88b115e6b905ef0673b03e3da2ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93709500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e0fe0b975e05e326c266e69fa721e10bd528f8a217d93f31d3482462d900623`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 06:49:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:49:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:49:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f69738201477e23148998c2859faff7a5b4581193a2762c33b94019ad47e370b`  
		Last Modified: Wed, 16 Dec 2026 06:50:03 GMT  
		Size: 58.9 MB (58878507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:556f45b441a8d1784e94f579e48f611e4030e06d500c1abaa941b7f1aa1616ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2578471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f04083d42b07657e3f0f91377a86cc25116b0ca66f174e132d41063fb67e6f4`

```dockerfile
```

-	Layers:
	-	`sha256:bd4c694fcec28a5f732f8551774ff584ba2263232b48a44d8f6154aaef891466`  
		Last Modified: Wed, 16 Dec 2026 06:50:01 GMT  
		Size: 2.6 MB (2568230 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6935f0265c9122f4945b82ae7f6b5f01cc8b0ecadc14f63f5bb8c8c03a3a0279`  
		Last Modified: Wed, 16 Dec 2026 06:50:01 GMT  
		Size: 10.2 KB (10241 bytes)  
		MIME: application/vnd.in-toto+json
