## `sapmachine:27-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:92b80c1033c2307e2f3f12e8d1202f83291c50bf8686220d0c6144cb8fee48d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:5c433fb44571d630bc0c9b2d8e793394ca9a96e5d6457eea9b564b781296bff6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.6 MB (91610641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d53e94252590f84214d9330e36a2044b5570d0e1e33476dcfdb15b0381f62441`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:22:14 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:14 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6283f86c5e48cad904d7658f46aa195eaa24d083d3a48c8087ed1aafda0a3b7d`  
		Last Modified: Wed, 02 Dec 2026 05:22:27 GMT  
		Size: 61.8 MB (61816820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:907d4c597e148d8397d4c779e90c3b32c7d4f23f620c7c2115c6cb71a9bcaa43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2292235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fb0eb2ea6a550fff53b74438dfab2a798c32794435ff2c4ccd9a5ae75535458`

```dockerfile
```

-	Layers:
	-	`sha256:7ecf068807058b40e9f8d2e3f45382f369703d86219644be73912c432dfaa4e0`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 2.3 MB (2279921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0a5cd7ea31d54f173626b0e70283f1552dbdb14c11cfdcb432b05f7f731bc89`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 12.3 KB (12314 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:d8691cd596f4197477b4d18b775de3ed1324cbc47b41657e5db1cafb484290ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.7 MB (89670232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fb0cb89ee7f7a5b450b912300a6274736db64861fdc2fdcf0aac86efe1754e2`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:22:18 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ceb7834c6eafb328f57bbd8ebd3575a5262a2ddd646a755bf7603680316e362`  
		Last Modified: Wed, 02 Dec 2026 05:22:32 GMT  
		Size: 60.7 MB (60705853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:6d928162abe0e44e87cb0166832fed5c66f6534f4393fd1c55ef83ee15cb81db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2292987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e6052a1e8d163625c256fd7b451bf80917556b88f38094f09f1cd663988aa0f`

```dockerfile
```

-	Layers:
	-	`sha256:54b05dab7870a2cd04bbf5fd501c00f0268f37adb2790d318579df9deb12698c`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 2.3 MB (2280473 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f1c4cd055ff1b209ad4fc0d7025b45dd0f7e91a106fe105ae864148a3da6e10`  
		Last Modified: Wed, 02 Dec 2026 05:22:30 GMT  
		Size: 12.5 KB (12514 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:8b2d63611ce21b1d23955dae2be2449805ce418049728d392b5b931bccb14767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.6 MB (95607308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7e00c56f947b7153b21a919be9c11dad5ed35aabbc34802a570adb43ede0444`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 06:26:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:26:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:26:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b389108815ea0560e6ad0e7eb2be2ef53496c8907b5ca5c03a71a5b8dab78992`  
		Last Modified: Wed, 02 Dec 2026 06:26:35 GMT  
		Size: 61.2 MB (61197523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:cbe6f1a3ca741ca024d6ebab83cb428ce5b2ea08276c5bd0f51cb8f97d8356f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2291138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33c32dc680dbf0ca6e24f908942849b6ed7c62920c120b2624b1f5ca07c2ef60`

```dockerfile
```

-	Layers:
	-	`sha256:ba9d3dd709fd84134c606941e3f29cf998eb7fc820270608249ac8692254605c`  
		Last Modified: Wed, 02 Dec 2026 06:26:34 GMT  
		Size: 2.3 MB (2278732 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c75a5db70178b994ce8554485e7c7c3ac90f119757d87c1087799805cb065527`  
		Last Modified: Wed, 02 Dec 2026 06:26:33 GMT  
		Size: 12.4 KB (12406 bytes)  
		MIME: application/vnd.in-toto+json
