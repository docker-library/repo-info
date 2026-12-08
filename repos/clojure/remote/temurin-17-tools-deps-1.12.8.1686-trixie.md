## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:2181e6a3bd0b9d6f7cf4645856b3deba2b92f0fc3cfb2e29c419a40400506258
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:7aefaceddd5f76bcc86152c4817f37708ec8e7f8863754da182cf05de9cc2f89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.7 MB (281675490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed1a64f4401b8e692ba9de2bc4a28534d254f5fed76b0516e55ca196e65902f8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:50 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d9ef65ef558bba6cb9cf730b1caa6406af9de4b9a5e034a14fc49c14a1b417c`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 146.1 MB (146114256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dba12615c3978c99bf9c05cd60f77d9d9878b0cd1e8122453965a40890433c8`  
		Last Modified: Mon, 07 Dec 2026 21:30:26 GMT  
		Size: 86.2 MB (86150407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b2446a6a6303a1e0115dce3cdf752897798d607deb2c95d440dfee40e2e2c6`  
		Last Modified: Mon, 07 Dec 2026 21:30:22 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e4f6f1d0eb9d3f4213309ae816983442bb5d494ce7ab73b335294e819dc84d`  
		Last Modified: Mon, 07 Dec 2026 21:30:22 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:b31c527b3439e871a108a8f6a7b2d43e060948801b6508e09e627cc530a282b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7491929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:702d34b5ba07423e070388c30b3c0239abb610c44a439378634f069ad54a27a5`

```dockerfile
```

-	Layers:
	-	`sha256:1542f55a76d5e6a136736b3c272ed1db76eb0743683141b809b28d1b0a9075ac`  
		Last Modified: Mon, 07 Dec 2026 21:30:22 GMT  
		Size: 7.5 MB (7476021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a50dbe97b02c339bae83635c177eaacefcfaae735ec05c232ecd4a6edc0838f`  
		Last Modified: Mon, 07 Dec 2026 21:30:22 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:1f06830c5e030abaa2b12474fcbd93d72c5a93435bc039562687690ac9b6b1fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.1 MB (281093203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:392c7d41293e0706e698e6fce612bf44f43e10d1e89c7ebb9270d316ac3e490f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:51 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:51 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:09 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:09 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:09 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac77161e5196e89bac00484a53f66488393c1fe753714f65484e6b14af00d30`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 145.0 MB (144994587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fd45182116df6eeb0a037383d01964c78f7006e4a4946500b0590fe42c53899`  
		Last Modified: Mon, 07 Dec 2026 21:30:32 GMT  
		Size: 86.3 MB (86326991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b98d8d14249bcdede155fd2a2ef6bbb7d26d6b92122b3d03b3567fe19a618682`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09dfbad4acd716b4671f00c3a46f4cb81f9681e36b3ec595a57d73fb1b75ff20`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:0a5c6f9a5a1ea8ced3d7171d729cdcee25fdc789a8b00599f89fc9e59a3b898c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7498440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f801d24e382bbbf0a98d169c2717c071c47442c6e93c012ebac3254b70d2385`

```dockerfile
```

-	Layers:
	-	`sha256:77a769f57d1efe91e12d5aa4c81d0a89acbf8810050f79dc5fd6ea10d0363882`  
		Last Modified: Mon, 07 Dec 2026 21:30:29 GMT  
		Size: 7.5 MB (7482414 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d87eb45a2e662209070f9a392f6b3467cf045e1b8ac2e8c2a148b7fb2a6f3344`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:9cb37abf0abc22ad7ad71d5f6a1f5a8586def03896344681d73981f08d78ca24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **289.9 MB (289933509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1751649c7fb3ee9ef23c71e513003315dbd464dfde03e7e75b105af8ad0ae42`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:09:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:09:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:09:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:09:12 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:09:13 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:40:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:40:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be4136c16389a999318e1e0c082c544bcd961db14cb25d03790a664a6a5e666`  
		Last Modified: Wed, 02 Dec 2026 08:12:23 GMT  
		Size: 144.9 MB (144893050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:828c0a8798b6762fe1dca445370bad444f4eb535aa18ca8ed91bca6f61542bbb`  
		Last Modified: Mon, 07 Dec 2026 21:41:24 GMT  
		Size: 91.8 MB (91809073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69293283c8ae95dba5b75f401cc4131b98a979a24b77a6beb7d8e292b598396c`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9def831c6ca7bf005ee29fe21915f339d677960df775494b05473cb70a8b4f26`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:bd669dfffa1170b9642e7ef0dd63431dfe8faaae447324d2235bd9d90f8eeec8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7495146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:746181b2a71743e4a7cea3642de203f9ae2007918c29d6f3e82b3b696330318c`

```dockerfile
```

-	Layers:
	-	`sha256:e415152f976587556bb238ad24e493cdbd82fe530e99ea35ae88a46535d5ee0a`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 7.5 MB (7479190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:106a2f189efab096f250ed4949eea42b7102e9c9c976d010d90932851cb5e2d9`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
