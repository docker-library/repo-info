## `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:ad3b3c1800bb4a33fd3a7b83f1e28b372201aaacc11e7bd70bca428a51717274
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:84d1085a714d484bfe9afa19adf40db954e0f5e28923fecba22774917a86afe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.2 MB (253199459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6438f49678af5fe9852d69f5b50c96d66317bc7f539ca396c9c512adc3aaee5c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:33:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:35 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:50 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:50 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8fac6f6c7197ef811ee55ec8f9ca60ed5a5b30c82644076de6e85e4204eea06`  
		Last Modified: Wed, 02 Dec 2026 06:34:14 GMT  
		Size: 158.4 MB (158440936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82fc5f24d21802abc123c59b46cd88f931554f8ad517532b0caa5bc527c71498`  
		Last Modified: Wed, 02 Dec 2026 06:34:12 GMT  
		Size: 66.5 MB (66509025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d6092777d71940aecd199967de4dfcd57c5078f8c1b6936bab51863034a9d66`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40682380c400a65005dcb15cab8ced2e70145774c4640591811ca9fdd4065720`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:be366526de8d6174b7d5f04f1972e3e5de7b7971bbeb9134cd171ff603b871a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5135975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1fb8edc4dc10c08e145af12e54ed7ae86489fe0173a385f1f8c062088490e03`

```dockerfile
```

-	Layers:
	-	`sha256:abef3eecd1c709022bcc30a5c752c0af370af1aa865c2d89dfdcb20833cdd9f6`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 5.1 MB (5119985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12ec0957112b2f586e1cc2085f44725bb7351071a4290cb74ada9772cf10bd7a`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:eee5abd5bb58f5e66b4b2a6553ca004da49feac9d347efa151442ea191202a96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.4 MB (251363361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31d70c94eae953414bfc0b46f930f438c1ed6f56a0edd456003cc797186c9248`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:33:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:58 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:58 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:14 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fdc6e3985cf0a0190d0c4bacb3a4b62590fa5fd36c17de9c8b67b988feab99b`  
		Last Modified: Wed, 02 Dec 2026 06:34:38 GMT  
		Size: 156.7 MB (156720638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99455e818d1b085efef788a7eb87f704cef698cbf338130a99ca6794392421c0`  
		Last Modified: Wed, 02 Dec 2026 06:34:37 GMT  
		Size: 66.5 MB (66496877 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded0d450a7c38b7e93a4d6fff4f74cfe1bd4f927d56497523ea7475b5fae3b24`  
		Last Modified: Wed, 02 Dec 2026 06:34:34 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5355ecd86cbed166ab27b054781c7d7b31d81a201802f33893a7328c68646ef4`  
		Last Modified: Wed, 02 Dec 2026 06:34:34 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:75d99dcb8bd5973aa91e631b084d9ac325b6c61f9d73856182ca970c75837653
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5141853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db8d7a1aac126f0b265a22be738d816512d6d73362afc6b272f7a36a816e5f33`

```dockerfile
```

-	Layers:
	-	`sha256:02720e8e45130aa13aa4956761b45821ef60431050a5a2eb6de790fbb8a56b9e`  
		Last Modified: Wed, 02 Dec 2026 06:34:34 GMT  
		Size: 5.1 MB (5125746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4aa600d96a348c10614acbc8cd01b3a79cf2be7936e2992a2ca924b3d0904637`  
		Last Modified: Wed, 02 Dec 2026 06:34:34 GMT  
		Size: 16.1 KB (16107 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:f14d0152e6a0232a7fd971d908c5d9c2e620b33adaacfd576e5599a3904233ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.0 MB (262033887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb3b7d0dc9021cb6c617c02f5d189e92bbd7f01f04ad92a23884ddeab3bcd57`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:47:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:47:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:47:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:47:01 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:47:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:09:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:09:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:09:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:09:28 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:09:28 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0eceb121731e51f92a26c4612289c4659679c177fcfb6f9abf5d28637835ee`  
		Last Modified: Mon, 30 Nov 2026 22:50:10 GMT  
		Size: 157.6 MB (157596500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513265c89bdd25950d877e502701d82aeaaa4030d97c4dbc919dcfc46c759e6e`  
		Last Modified: Mon, 30 Nov 2026 23:10:03 GMT  
		Size: 72.3 MB (72342345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83825bd9c108cf4d4f98a209131e5a7beb35219e8e82009af211d828b1f6f915`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d36b82ba832b8d468f3ea32e66a2f1acfcaaeaadc363e5c2a976731a62dd857`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c870ea7ad9a168c5e60b420264c073a8f02886db9f9e1e7ec5e11d57b0badb41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5139935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9eb96469331f1794f8a5fbd443abe11866c14faa3a9df6b8a08ef2bbe3a13b0f`

```dockerfile
```

-	Layers:
	-	`sha256:2135a110d4a35414f46723243674220c2c0eeb5a5da8597d86ab7596a0127b95`  
		Last Modified: Wed, 02 Dec 2026 08:20:45 GMT  
		Size: 5.1 MB (5123897 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2028f10c9f2225e5b399c179ea09c8f41415e2aea205ba524bf8ad35c8f61f6`  
		Last Modified: Wed, 02 Dec 2026 08:20:45 GMT  
		Size: 16.0 KB (16038 bytes)  
		MIME: application/vnd.in-toto+json
