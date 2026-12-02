## `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:cdf724bb61331c7138337dd86f4fc0cfe2ff833e8873ef6ad1020e8e58fd3278
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:2f32d34c2b1e13d09b5cbf9700be38d2a0c97237eff8d871b38722089adf65ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.9 MB (244947853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:897d43b113720eb6405e1ee0fbb0d908deb1cb409606d37f4eae7c90a5fd9335`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:46 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:46 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:01 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:01 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:01 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a047d958ec99ddc152d954fc3b0305d727448dcd27134e4c3e605c9b855d1ce`  
		Last Modified: Wed, 02 Dec 2026 06:33:23 GMT  
		Size: 146.1 MB (146114245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bea7916d4e6ad5815deddb028fab7c783d0ba47c3f40449f6f7f2a9e9e56e681`  
		Last Modified: Wed, 02 Dec 2026 06:33:22 GMT  
		Size: 69.0 MB (68989893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd888a899f4b47a3bfd4e173ed4244847c609b510d11ed289561a011b0561535`  
		Last Modified: Wed, 02 Dec 2026 06:33:19 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940332ecc47963572dfca40a62280d0c1f8b310abe305d1ab6ae5f08f9dd51e4`  
		Last Modified: Wed, 02 Dec 2026 06:33:19 GMT  
		Size: 892.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c4c9c3fe4bef18bcd1e45a0851fbc97631ad2fc363d49eeb4ae6bde792208cec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d9df887cee94304201c5e9979d8ec738b652803eaffdf80dbcb893d44d4720c`

```dockerfile
```

-	Layers:
	-	`sha256:a56f2e890ab799296ad518d6ec8222077359b1a9ec0d13c2e9b449e2b7ed2a70`  
		Last Modified: Wed, 02 Dec 2026 06:33:19 GMT  
		Size: 5.3 MB (5262113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a9e11416aa392c3cf3390eebf77b87842f3f6316dad57b048c8d3a1d9f62803d`  
		Last Modified: Wed, 02 Dec 2026 06:33:19 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:5df765c62a456aaf0e67f436245d2369b6b83c96d80439309a331155f2848660
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.0 MB (244001836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8abb6b31cfead8ab281278fb62f255c22f34d1c9d14445d1242fc16f6915763`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:14 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:14 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:32 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:32 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:32 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:32 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:32 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e63e75ea44c53a0b753018d96ad742e62b8faa130764bccafbc21debb6cdaa`  
		Last Modified: Wed, 02 Dec 2026 06:33:54 GMT  
		Size: 145.0 MB (144994594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab743167639f7088f13fccbeb2ea46bf1fa873554941efc31d75aff87641fbf2`  
		Last Modified: Wed, 02 Dec 2026 06:33:53 GMT  
		Size: 68.8 MB (68807668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b2101942e0feadf4b37c02c54da2a1fd910d730f887d3e5a13965da73578a71`  
		Last Modified: Wed, 02 Dec 2026 06:33:50 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84f9e399a55f315a96847910f8a346de580591e536dd08e542b21ee2dff80993`  
		Last Modified: Wed, 02 Dec 2026 06:33:50 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:30735d48337d15da6820c3af050d8d8fa44d2ad88cffcadbe8c8c149d329023b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e16d1630ff7764ed75b28c3fc33277af6b971a3aaa7e2c7812ef6ce4d3ba2b25`

```dockerfile
```

-	Layers:
	-	`sha256:2917897557506e3e066e96b5dfcf21b6c89ca318d58fb2c442f7bc5bb4c64076`  
		Last Modified: Wed, 02 Dec 2026 06:33:50 GMT  
		Size: 5.3 MB (5267874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ce3c7d3724ee98b6611ecf17df10580ea34e9622560546aef8aec2f26c671a8`  
		Last Modified: Wed, 02 Dec 2026 06:33:50 GMT  
		Size: 16.1 KB (16083 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:8b5e74f45e4226da5f9b3a20687d195f56d902a884e421df90f36a1cd1b3b833
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.0 MB (252957735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db2927878009acb58ef5cc9eafa5149a8b8943684369b55ad15f164e0747e52b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:11:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:11:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:11:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:11:24 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 08:11:24 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:17:12 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:17:13 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:17:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:17:15 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:17:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfd9e512cbac89139b40af12c2a5e0d553287b270deb27df0f1b9c8b146fd633`  
		Last Modified: Wed, 02 Dec 2026 08:15:00 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4b49f8bbaec8dd4c89f5ff5c482669b0d98e30d4afa64b8c904f4076a5248df`  
		Last Modified: Wed, 02 Dec 2026 08:17:52 GMT  
		Size: 74.4 MB (74410484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a460bb9cd15bb540016186d82207b5552fc62742a59738dec6e46b6431a73a7e`  
		Last Modified: Wed, 02 Dec 2026 08:17:50 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6d976f5a7ec290882d727cc9c50822ad71fe6fe5b60dfd2fcceef22ad4aa3d5`  
		Last Modified: Wed, 02 Dec 2026 08:17:49 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b57319d97432031884ebdf0df89cde7dc837cd18b5aa3356cd9b964fe9ea3c58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f18f651bafd944e46d09f59b70346913b2bf1a9300debd3f7be5e5a694dd5bc2`

```dockerfile
```

-	Layers:
	-	`sha256:a28a4ef7c7af8e8ae3f76984311db6c35752bd9dc1d29154209d52bdb1931bc3`  
		Last Modified: Wed, 02 Dec 2026 08:17:50 GMT  
		Size: 5.3 MB (5265238 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0395bd23dd2a428148790ca67dc06e11d2c74eac300d3001eabc293b027f2d28`  
		Last Modified: Wed, 02 Dec 2026 08:17:49 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
