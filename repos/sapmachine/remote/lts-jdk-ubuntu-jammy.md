## `sapmachine:lts-jdk-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:7dc83e1befc3a94b242e19b6eb4b4fcf6bff401ce06ea836a95e65ea23b5b0d9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:f65b37645e49f5bf17424d21d017548fcb4d5026416d0cbd5e9a1029d8e8a104
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.5 MB (168490688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca25b0731f705ba2354eaa2ac2b2f256e6565190e72c51dfc41e518fbb7cd62`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:32:51 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:32:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Fri, 20 Nov 2026 03:32:51 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed06b3f5d7b9419a5f2887568b5dab516a265e346c4a206ee03b9f83ff67a41a`  
		Last Modified: Fri, 20 Nov 2026 03:33:09 GMT  
		Size: 138.4 MB (138420873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:800eb9681cb1e2e19d52e8cfd51d973ba4c68c801866a895b99c74587020d363
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2591877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8198a015671acc35eb1982f0652396183918ee3eead85a7edd517e1c94278a5`

```dockerfile
```

-	Layers:
	-	`sha256:4f47d6300772ac063408c3cdbd6168679ef33efdaa458eb6d90bb800f2aa9c02`  
		Last Modified: Fri, 20 Nov 2026 03:33:06 GMT  
		Size: 2.6 MB (2579719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43cce5da8b6c391cb8583a3028f1ddc07f7375c56f3d64cbfed0434df6122787`  
		Last Modified: Fri, 20 Nov 2026 03:33:06 GMT  
		Size: 12.2 KB (12158 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:10c74f932244b49d8076fd7db1d254f7033bfcfe1410f65180491c7d0abf58e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.2 MB (165188425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:483f2fe477add8456411faad131c70531399665f87a0e4d56668c23f308b7e89`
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
# Wed, 16 Dec 2026 03:13:55 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:13:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:13:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4cdf5e8105fef5e0ba9b92c231fc2211a1b3f1f4658180861f1682bcd7e5919`  
		Last Modified: Wed, 16 Dec 2026 03:14:42 GMT  
		Size: 137.4 MB (137378058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f12465f415779949343d74b37400132487039cdc6080afd830210bf15cc2ac88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2607111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2af88b4f4099bbaa3eb8d17e5fa6a72773081d2ccca0a7eb6971c4548f529903`

```dockerfile
```

-	Layers:
	-	`sha256:462b044d6c7b21ff5195d968d31931dbc8f1c76a12587dade7e49810cb566d82`  
		Last Modified: Wed, 16 Dec 2026 03:14:39 GMT  
		Size: 2.6 MB (2594753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2f76a9e4863b267bf973288aef992e52879be2dab8bdde64eb60606b083676e`  
		Last Modified: Wed, 16 Dec 2026 03:14:39 GMT  
		Size: 12.4 KB (12358 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:f04181d7019e13ee88c8f70499f3295921afce84f2ce64db316ad47b2e3ff26d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.2 MB (171246671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3faf8a8a4666880917a7d90a3de3aabb80c81905b91825c50a954aa519b5f3d0`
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
# Fri, 20 Nov 2026 05:18:08 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:18:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Fri, 20 Nov 2026 05:18:08 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4117bbc2d41e7681a284910b8e790364e71a39d2bc3162bb05dc2ac403d9fe9e`  
		Last Modified: Fri, 20 Nov 2026 05:18:47 GMT  
		Size: 136.2 MB (136225009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:8f84ad7091c8a448079e08e6dd715552be7763e31dbc4d3fbfcaa80ce04233d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2590919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013777935d2f78dbf319c5850e265e0f4960526d7fd6cc04f09bdd04074bd9b6`

```dockerfile
```

-	Layers:
	-	`sha256:667d692e10b0e9a073b14c016b5f72ec48c4d78be8dd4b3df4a12ba1947337a9`  
		Last Modified: Fri, 20 Nov 2026 05:18:44 GMT  
		Size: 2.6 MB (2578669 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:842845a419953c5285194b9afec7545129fbceb0a2a58e2a774decccd96b9aa0`  
		Last Modified: Fri, 20 Nov 2026 05:18:44 GMT  
		Size: 12.2 KB (12250 bytes)  
		MIME: application/vnd.in-toto+json
