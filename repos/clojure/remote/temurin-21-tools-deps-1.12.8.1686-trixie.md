## `clojure:temurin-21-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:d3fab60ee82bf0ace0e5d4a802a2743b0759b947411db1d4e566b7f9f63b9303
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:993a84cc1da60960744069d29a144b68b8cf8ec9c5b5f2c91b293748ce595f79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.0 MB (294002251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48d99d0f1f43d39364b8ff362b4e1c4583fa317ea57b75d0fe8ba6256722c5f0`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:26 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:26 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9419f8ef2a97f404e2a6117842263097876cc307269e191487f1e13ac6842aa5`  
		Last Modified: Mon, 07 Dec 2026 21:31:05 GMT  
		Size: 158.4 MB (158440934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e792f04049fc3f1c32d028a8f628c9b0ed9549a199e0a9952f77d4faf9c6443`  
		Last Modified: Mon, 07 Dec 2026 21:31:04 GMT  
		Size: 86.2 MB (86150488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252cbd08e8222517097e01ff482ba36bd4f24905fad3ec1c452910ae884e58f4`  
		Last Modified: Mon, 07 Dec 2026 21:31:00 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a47b87a4f094de06c3d4799979924e71f2e429919d563479018842aded4ee5`  
		Last Modified: Mon, 07 Dec 2026 21:31:00 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8719964b6e699ef4ca8e24be6b838df37e8b4c454aeff040e242350f28d408a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7493781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b43060258be6965dedd405bf74e972ec6a87a438e670e058df252bde43ab01ae`

```dockerfile
```

-	Layers:
	-	`sha256:cd5a10285553f54b222a74ad00bcda75281a329529534494ca87dbd421f4dbfe`  
		Last Modified: Mon, 07 Dec 2026 21:31:00 GMT  
		Size: 7.5 MB (7477873 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:450a4a98395f820e4968b744fd5d4c30c2e12075f6db415813d30595496e0dd4`  
		Last Modified: Mon, 07 Dec 2026 21:31:00 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0e93098f2bd9419468d2e23ca9806ea2e9fb95f70445cea0618388a0b9e3c758
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.8 MB (292819154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea0794cb8e3ca106a62ea7049729b9e6c331fad2585757816908174d97337f8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:17 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:17 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:17 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:17 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:36 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a1010e3911086a6b0b934d6d6232382dc5dfe1df43c7b43919ff9baedb20d87`  
		Last Modified: Mon, 07 Dec 2026 21:30:57 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc3ad8ba3568bc57fff9516604c5a2a6bf8281b65ac3aef47c770776df5f531d`  
		Last Modified: Mon, 07 Dec 2026 21:31:00 GMT  
		Size: 86.3 MB (86326901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b150719800d69c2467a29e64090d216edc93fb1db640317b361486e3b8453a8`  
		Last Modified: Mon, 07 Dec 2026 21:30:56 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cd9218065b949b76695e9e704ac1c127f29eb43e93fd29bd335552797c7632a`  
		Last Modified: Mon, 07 Dec 2026 21:30:56 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:e04f036bb5a07dde15ab211b9f5fd0d7c493d4dc8992ef0fb2042a4a71929c40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7500292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45693862a8346b657d7247d0609fbb81dcf4cb6cfc2d12c76da67ce4b0b01eb1`

```dockerfile
```

-	Layers:
	-	`sha256:c6af5659ca5e9ee003b3490b2a8114310f8014c3d0cc6c0f86499c468af6ff07`  
		Last Modified: Mon, 07 Dec 2026 21:30:57 GMT  
		Size: 7.5 MB (7484266 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d10bae8c735698997a4ed3f74e32f46702fcef984208a5876386c59aba99275f`  
		Last Modified: Mon, 07 Dec 2026 21:30:56 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:e0e388fd2988ae7ff83cd568dc0de10692722b03be62ccedea56a12124a88bd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.6 MB (302636660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445cdfabb52c926db8618754be7b65ddd96c1beb0f9d22a93ab55844d89a60b9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:45:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:45:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2680632d961bf33cd43432d40a17fd7fdf02ec7735fda42eb5ca7a786ce7474`  
		Last Modified: Mon, 07 Dec 2026 21:46:01 GMT  
		Size: 91.8 MB (91808815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48eb96fdb39a7c065b801a7d2bacb5b2eb65124ccfc29061952b37f80655e7e9`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6fa54fe9239bb7451e2a38b97e2e576e5e357f4b0ba0d561adc0579e52a600`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:556530da1b77f80b2259d61df68d3e90d6660b89b502eb5d8bb4eb320a5e9766
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7496998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcb5295f06dbe8770f01ef10fcb21dca43742dadf342c3a57d1d64de5d9d1656`

```dockerfile
```

-	Layers:
	-	`sha256:17b3c9578e1e028b8389841f5aef38c68564165e8b7642b2cbcc6299cab1ae86`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 7.5 MB (7481042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d3da0beedeb26de83a0522c087b6766b2290fe7f3004c9860428f3cdee6c9c4`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
