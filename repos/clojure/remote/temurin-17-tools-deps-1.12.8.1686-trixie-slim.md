## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:f08ccedaac03204c85a2ae534c94668e17faf27916de290cc387f9019b85df0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:3b85434449f9631d7eaed19c80cf89c1032b41987968855326e228224f142865
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.0 MB (245036186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6aa725ca3471b44e79f264f974d85e877020cc13abfbb148997664678fd9db26`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:14:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:55 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:14:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:15:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:15:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:15:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:15:11 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:15:11 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b2417cdecba7789345b5aaaa33be719975c839c31f97ca37b80c0742ad5dc6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:03 GMT  
		Size: 146.1 MB (146114285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c649f5ff633dc15595737ab3ebbf3e944c368d976e980417f326e70fd933488a`  
		Last Modified: Sat, 19 Dec 2026 03:16:02 GMT  
		Size: 69.0 MB (68990546 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d532a2160435dc889058f44d60acf39db3d6c9d928882f39fc98230cbf2215d7`  
		Last Modified: Sat, 19 Dec 2026 03:15:59 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0bd6a2bfdd5bb26c95b347e6a81ba68d326ae13c79dcca7d460d3c723b3bd3d`  
		Last Modified: Sat, 19 Dec 2026 03:15:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:248a07300d22eb266974b877569ee2ca4fac950ce84b32433e19a66f76b72203
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5321444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fac34c1119a9a452e3e32c2cd5269d773b6c4c1e0ea777dfb61b3e3b2c262879`

```dockerfile
```

-	Layers:
	-	`sha256:7e81a9bcf8416113617befcd2e6ab56c3da5dca8d597ed668941974d2f111d6b`  
		Last Modified: Sat, 19 Dec 2026 03:15:59 GMT  
		Size: 5.3 MB (5305478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f0c5b2b2969c660e3125edf33cb5c7cfbbf661eaea821e7f7f9f253dbb34bf2`  
		Last Modified: Sat, 19 Dec 2026 03:15:59 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e515948a212533ce3c421baf06cca1122893f3ec1668840b20c46e0c2324060f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.1 MB (244090735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6529ba643e30011593cd20d04c479460f155379ee39721e467530d02fb7b024`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:23:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:57 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:23:57 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:24:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:24:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:24:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:24:15 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:24:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd57e0e2d207a86c243a334491bf7b94286d71ca044b94f83449d0c51ab0831f`  
		Last Modified: Sat, 19 Dec 2026 03:25:10 GMT  
		Size: 145.0 MB (144994631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5838546c083164b233dda0b4f8bac11043801557185d22c7503f045f5b472864`  
		Last Modified: Sat, 19 Dec 2026 03:25:08 GMT  
		Size: 68.8 MB (68810271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d36704a96f9f9128af4e3f1f3264e4385272df8dfeb8cdb2c6319adf93d60068`  
		Last Modified: Sat, 19 Dec 2026 03:25:06 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4127ad086701868f380e99457075122b28ff6f45f35374632e3841a85908be1`  
		Last Modified: Sat, 19 Dec 2026 03:25:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4a319a6a6756cd1828112d66b6396438bd965c2dc90e97b3cb7e55fc0cd397d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5327351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:262d0029a4858135875422abc8ff828ed1a50231789bbbd304772bccbc1caac2`

```dockerfile
```

-	Layers:
	-	`sha256:d04f41cbe142776cd7aa63292e544df9300a603d5101e1d9db8f1509e563a8f7`  
		Last Modified: Sat, 19 Dec 2026 03:25:06 GMT  
		Size: 5.3 MB (5311267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:042dae0573bc67d5582950e167e84ff8ea51c0b9203471f5a2810307cf9230b2`  
		Last Modified: Sat, 19 Dec 2026 03:25:06 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:02822799afa8c19dc0cac64766a6d24fa9eae4d2fd7d4afd4f5f4579c2590093
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.2 MB (256173645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23a1ba9919d09e409c438210d0148c87cca5b1172f067461fd0229a18c248f55`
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
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:11:24 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:41:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:41:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:41:10 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:41:10 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:41:10 GMT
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
	-	`sha256:c555f96b2ea47e175a0566866423ba2eabab07581ed53294b71ac29e27ff7298`  
		Last Modified: Mon, 07 Dec 2026 21:41:50 GMT  
		Size: 77.6 MB (77626396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2259b17ca9cd1884362b5ed77af6fbe9738927e55d2ada9678de5f98a9a68781`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac733b22fa9fcf11894dd7738447aeeb6e2cd2070d77fbc172acf80d52b20009`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8551a45ba130ca1a0e11b44f194b60091d168c6e01522bb6f20d679baadc5105
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42670aa6dda1e71940786702ba9d68cac5bc14dc25d12d7ef80792f375767a41`

```dockerfile
```

-	Layers:
	-	`sha256:5d4788429ab203a47c091141cf3324f1c2730a27dddb0d4d1dde0cc80adb444f`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 5.3 MB (5265244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd77cd04b9583e02c46bbbd4bfb74d1d17838a098526b7a5902f193ca6d682bc`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
