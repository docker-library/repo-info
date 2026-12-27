## `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:8dd18e0e944f0edd4bbe89cdcdfc857fc4bf465db8f199774d790a235499f63b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:134a85d64b7084fdc1f4f0b0fd8ffdec501302eab65ebb95dbc58b90fce200aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273043277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fdc1792109e97f5e66c39d9b78093503b7b9fb5785a798066050364b7df0768`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:10:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:10:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:10:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:10:25 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:10:25 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:10:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:10:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:10:40 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d2c83c1fe40d7fef2f056cce1ef7edbec42a98262e66ee4f7185ab4267b8edf`  
		Last Modified: Sat, 26 Dec 2026 23:11:29 GMT  
		Size: 145.9 MB (145945788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0841a3c27d35e490573f689dcb388754b86a1de476b1836ab1234af134d8b2b6`  
		Last Modified: Sat, 26 Dec 2026 23:11:28 GMT  
		Size: 78.6 MB (78563069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c0db49ddf63d972b794d2d84986096a268b4c2dd93d6456b72e33b73a050f9`  
		Last Modified: Sat, 26 Dec 2026 23:11:24 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:4ec9278d2b5e261e75906db24208becd381669ca8ab1759861ac79d741f7546a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7453654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82564eb845fed0805743720c2b7c0a9f8602f48970ca6f368910dc6f7834bd3a`

```dockerfile
```

-	Layers:
	-	`sha256:f932974ff24310f92d49456848f050c3d3796a41dd9b674baee2671d246b5060`  
		Last Modified: Sat, 26 Dec 2026 23:11:25 GMT  
		Size: 7.4 MB (7439291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb1ec0e548992ed0e426e602dfd8331693356e6caae6fb5ec0b65fefe53b69b1`  
		Last Modified: Sat, 26 Dec 2026 23:11:24 GMT  
		Size: 14.4 KB (14363 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0d212be13ebf5d8cea75446fd48678d37bdbeb4437c70c9c02d704c6b33eba6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.7 MB (269656060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86e93c44428048273cdf9cfee9cd95500cac0dd582233bff188553648a94972b`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:16:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:16:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:16:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:16:44 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:16:44 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:16:59 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:16:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:16:59 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d07ffef23f512cd04f35133ba06ecef554ab6791011338c72b694ae2ea65e53`  
		Last Modified: Sat, 26 Dec 2026 23:17:51 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:633f11e2398e8f78e99025c37cddd361736a78b88ff73f512eeb791ea646aab5`  
		Last Modified: Sat, 26 Dec 2026 23:17:50 GMT  
		Size: 78.6 MB (78559873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13161e16655119e15871a1c3bc47cc825c3e2f38f26b8bd4cd810cc15db6b454`  
		Last Modified: Sat, 26 Dec 2026 23:17:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:107784e55a36d12c6acb31bae938e37c6775f4664a22729f94d9b7a11de80db9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7460153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33149be4a5e0c7aa2598aa6c510279c5ea2d778238aaced37356824134de0bf1`

```dockerfile
```

-	Layers:
	-	`sha256:a1d4d3cd988f300511b5770f1e4014d64c34dc1179a709085df1c5f257be8391`  
		Last Modified: Sat, 26 Dec 2026 23:17:47 GMT  
		Size: 7.4 MB (7445672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b93dee12b7a07ff4f2600e0e9ab2a9fd0b3ca7ad546d426909aad9d62e4ff57d`  
		Last Modified: Sat, 26 Dec 2026 23:17:47 GMT  
		Size: 14.5 KB (14481 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:20ade3f322822a9a901fe52f3f1086d7ec14e3f6eb2369de234ed04fb1017f1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.1 MB (269086335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe9e873c26854dbd10980d9329067d38ea1e6ccd4133ddbbe05e29644b7574d7`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:03:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:03:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:03:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:03:50 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:03:51 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:46:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:46:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:46:57 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:565ea638035448e2580d7452273321ddb413f91ff9cd147e97c8b47983679bc7`  
		Last Modified: Sat, 19 Dec 2026 10:07:55 GMT  
		Size: 132.3 MB (132316752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:202348e73422e6361744090338e53eba67a2d9a27ebfdb9ce9ccbce409aeb0ad`  
		Last Modified: Sat, 26 Dec 2026 23:48:43 GMT  
		Size: 84.4 MB (84402144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1382fab373a6785a1f1fd858d700cb1ef9d5d0872f1ef4f05bf24a32585f3bc`  
		Last Modified: Sat, 26 Dec 2026 23:48:40 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:da7a95ac4e6cd10865b78f37e72cba48570666d9669ae35b0ef8b8cfc8e77fe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7456390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e699384760e3086a9dd168b7dca2948e78d0299e8765c22fd1e231a89c63361a`

```dockerfile
```

-	Layers:
	-	`sha256:e01e595c9cd5f8e6106dced0749c32430197dc349ef46664496297aebd14416e`  
		Last Modified: Sat, 26 Dec 2026 23:48:40 GMT  
		Size: 7.4 MB (7442934 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f192c0068f0bd52c2adfcba9ceab2ae87b2c9f8db729dbf24cee9f98df0fea9c`  
		Last Modified: Sat, 26 Dec 2026 23:48:40 GMT  
		Size: 13.5 KB (13456 bytes)  
		MIME: application/vnd.in-toto+json
