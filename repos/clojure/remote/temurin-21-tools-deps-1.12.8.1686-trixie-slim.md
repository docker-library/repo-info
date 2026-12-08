## `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:409995bf08397d395576129ae99a1f464cfc6e3127c578d1206a00f21f1c9876
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:7693a7d046eeb5f9ef41e717720338f2c31177a38012f3b46dc7fce7c238d708
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.3 MB (260253640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86f74bc0a187e5d6f988ff7651f7d519ecb8ef9ddd01e071063249afaee577c5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:27 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:27 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:45 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:45 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:45 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a9a63f6be39ce3d1f31ccba1f6d48c0c6ed34b538cc1088f18cc0b9072c056a`  
		Last Modified: Mon, 07 Dec 2026 21:31:09 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c55c442766543b01d4cd888ce7604bb689d1ad28c90bdc6ffbeb32abba9f2948`  
		Last Modified: Mon, 07 Dec 2026 21:31:08 GMT  
		Size: 72.0 MB (71968957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b3f4390d598c62a7caa0a076c233fca365101e24e36f15c60b1b1129ae8af6`  
		Last Modified: Mon, 07 Dec 2026 21:31:05 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0978ef09d10f3f701441f7202863c95cf4b4e2ee22b7b6eccc9edcd92d3a271f`  
		Last Modified: Mon, 07 Dec 2026 21:31:05 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:aa9c8f2eb6fb7ff3f4e7eecb3bcecb44b1a69df6d9919c08ce9deef56087d2dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5279936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a9b6dc266151766225e3963c45250f52ce2b718b950d44a8361f8409f96e8d5`

```dockerfile
```

-	Layers:
	-	`sha256:9c54402515b37a3a237e95319d879f7fe01b6d21e7fa8c86956359de2e37478e`  
		Last Modified: Mon, 07 Dec 2026 21:31:05 GMT  
		Size: 5.3 MB (5263971 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4710e19c6741e4579486c047d43a12d10dcab6dfe94221346118ce1377434342`  
		Last Modified: Mon, 07 Dec 2026 21:31:04 GMT  
		Size: 16.0 KB (15965 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a3b4ce27e90af8ca21d88eefc17484ecf58beeb9c5a993ddb6dbdeef463753a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.1 MB (259065281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d7377ce6b404e303481d40ac6e8456327a6d1ec73f36bd6d57e2b8a3ec82d08`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:14 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:14 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:33 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:33 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:33 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:33 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a1010e3911086a6b0b934d6d6232382dc5dfe1df43c7b43919ff9baedb20d87`  
		Last Modified: Mon, 07 Dec 2026 21:30:57 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd15a8433ed1bb9c59f05d3e73d35abf1e2d2375109f317a2a3d37c523803feb`  
		Last Modified: Mon, 07 Dec 2026 21:30:56 GMT  
		Size: 72.1 MB (72145083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0940416e320f03a66593f687e815c87efe42dbdb7209586045e5839be69f42d9`  
		Last Modified: Mon, 07 Dec 2026 21:30:53 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4e2df65dba7e18e128f047df0960e20b5960818d6618433d9c3171b719bc71`  
		Last Modified: Mon, 07 Dec 2026 21:30:53 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ce2f1ad83dca09b37a8548fd2eae395972a4665dcb4a473465aad0fb213d0a59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1669df0d63cd891675d46f7aeea5824e95c52cec4efbfadcbb0fdcdb5a80a72`

```dockerfile
```

-	Layers:
	-	`sha256:ece188ec55a46ad899c5c60526e2cfb259b834fa6780642a6655eda004b0a503`  
		Last Modified: Mon, 07 Dec 2026 21:30:53 GMT  
		Size: 5.3 MB (5269732 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4139bad9350c4bc574495946a9932ce58f5880e191fac5042b1cf94e17d036c2`  
		Last Modified: Mon, 07 Dec 2026 21:30:53 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e971a4ca2e80af8e0c10b005404db094c9cc06282ff56c13d301274258af97e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **268.9 MB (268876897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a57e46e01fe29d585a5be5f8d6f02642342e7423d5a46c504773eb843dffb75`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:01:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:01:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:01:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:01:43 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:01:43 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:45:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:45:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ab13fd8982888e64be1861fdc42359a17784799782c6bbb677b856aab43cee`  
		Last Modified: Mon, 30 Nov 2026 23:06:44 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a5e57a46e473bcbfc946928a47e1d9e80198c0069825dc91496a478b58e79d`  
		Last Modified: Mon, 07 Dec 2026 21:46:14 GMT  
		Size: 77.6 MB (77626263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0cb87528f7dacda572a3dce9a97bca1cbd290bc7fd0bcaf8dc861ffc2af4fa1`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:267af09356f8687caf0fe186a7f7440b0c9b3d8d25fbc9760e9a1312c0349844`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c4c27689884770f71ba415de0d4bf4521ebd33700eea33de2ed01a8cd20018a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a066e00f196cc1afecfdc1a83c0ebafa968791a117dc7eba9f418b3cad6a52c`

```dockerfile
```

-	Layers:
	-	`sha256:2222133a2e22bef26d6a8bb0241ea466a6144883eb0d3c9e839dd40b003ed8ec`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 5.3 MB (5267096 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14a7b74cd59b59910222fc2ea4e980834b48be8ea06b8339554becf3048aab24`  
		Last Modified: Mon, 07 Dec 2026 21:46:11 GMT  
		Size: 16.0 KB (16013 bytes)  
		MIME: application/vnd.in-toto+json
