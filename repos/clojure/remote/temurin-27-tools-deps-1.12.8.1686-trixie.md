## `clojure:temurin-27-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:f4b5b2cb239de551f6f8c62289f5d9a41733926c95a80a5beea5fe3f99906866
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:5e37814c3ac6dffd24a7fbbe61ff7b06457b33eedc1a6ebf33552cd4358e79c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 MB (229210115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a500921b20b99316f3161a1a819a9c72f7ec93c4a60ff280d4cadab97d8d1c3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:31:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:16 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:16 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:32 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:33 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:33 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:33 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97881ec737d54e623492fb32b11c0a8314c493820fea9ba89b36d41974932db3`  
		Last Modified: Mon, 07 Dec 2026 21:31:54 GMT  
		Size: 93.6 MB (93649636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba00d051b8d50af6954536fb5a8bf015ad1087d7882a35f727a4701d5e2cc72c`  
		Last Modified: Mon, 07 Dec 2026 21:31:54 GMT  
		Size: 86.1 MB (86149652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b71df47e76cfe7048cbf7adf60f6df69b32a9b16bfe5777daa9e93ca535d237`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6269996a0f4f81385e8d7f23ac5b7dd73d0c1a1aaa4dfc6d84ce4937122652e7`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:b53fe6a389790d4babf4c32c762bee7aae86e4ca8c17a9bbbc4c7c23632ef9a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7455568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:124b1718d676b7dd8afa3c05ff53fd856400eb03fa1f64c68fdeab2717ea8b4b`

```dockerfile
```

-	Layers:
	-	`sha256:6ec4ccc8e36ba38d66a3030405b4d9828c6d452454327dbe1d9250ddabc41a0b`  
		Last Modified: Mon, 07 Dec 2026 21:31:51 GMT  
		Size: 7.4 MB (7439667 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6197067fe9e83f2ea7b5515f93cb95a9ca750dd2e88b13172789943206f685ce`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:12106efb8c156f2d5759ab9555bb967fca91cc72a83ba94a33747c9cf6b7494f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 MB (228761512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67cfb9a630a24a4fbe16b8cb47d9618284d548387fff2f628b97aef18bcc9ec2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:31:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:11 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:11 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:30 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f9d7f16435ae6a404e75211706b25954e7d294ab4f8d840d1c6226870538386`  
		Last Modified: Mon, 07 Dec 2026 21:31:53 GMT  
		Size: 92.7 MB (92662982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0806d2fe0eab7ca34cd629ec0e39429206d4bc39e7b645d11babf36f18af6d1f`  
		Last Modified: Mon, 07 Dec 2026 21:31:53 GMT  
		Size: 86.3 MB (86326902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249595df020cb9635f49a65c74b4ef54b9fb981f8d2be31f5ae2211e895c856b`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45a1c4da7e94d7a174286369b0197196b945ef125d4aef79b08fde34e5167247`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:c718f2ea305de524cc7c33022e870d1b8086c8396a2094279fe1fbe7c9c920df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7462076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dbb6eb222c31bb453f2bbab94982abc5eff2b039eac676f11ec6437d0a4006c`

```dockerfile
```

-	Layers:
	-	`sha256:6111760ccbc5914986116fde25c6c8d9633c477dc122fd9bde10cf6d6eb741e6`  
		Last Modified: Mon, 07 Dec 2026 21:31:50 GMT  
		Size: 7.4 MB (7446057 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b6b7de54d4b2413126efe6d927493b57171e925e404312f1bc6b448c45e6b2f`  
		Last Modified: Mon, 07 Dec 2026 21:31:49 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:218528ed5dfa05b97f7c7f01a6721cb9612af78af362eb96c6296284dfb2ff64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.0 MB (236973779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddbefd228e8d7b57b2bac0730c72af5ddc605e61801ec6fdabd1652675f140e0`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:53:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:53:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:53:24 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:53:24 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:53:24 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40312433ceaa85ebe2a5b8ad8bb0df95c8bca883c3659ce2b8f5aaead61abddc`  
		Last Modified: Mon, 07 Dec 2026 21:54:07 GMT  
		Size: 91.8 MB (91809072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:242baac5a1dd82e0155f16311398db921a198f40a74e315fab83048275e0704e`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc0450b486c47479d00969e8eabddcb5bf6847c12b3bc658495616937c9bf11a`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:088d2b160d10ac94077cca1df004cc94e53d9076a3104022ff6dc1a67ead2fcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5eec7b40dab2b4e37826e24f356c4eed4b5b1d3a58ac965dc2c1ae5ca0c57a34`

```dockerfile
```

-	Layers:
	-	`sha256:6c9790eede36e65c848c6bfe2c4e967e9032815eda5613e19efabd2113ec1331`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 7.4 MB (7426157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da6afbce114ff3f68e55019de963e9c1e278f5410681b9df1f50da853dacfd5a`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 15.9 KB (15949 bytes)  
		MIME: application/vnd.in-toto+json
