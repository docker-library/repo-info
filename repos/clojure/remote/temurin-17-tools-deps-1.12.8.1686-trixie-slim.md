## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:96643139b76678709844e2b5be99c88d622bc492e9538320d2785df036cc177b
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
$ docker pull clojure@sha256:a2a1b3e91f0dd6d829e94e9e97ebd4ff778c32440c84dd5ffb6b018ea9169f5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.1 MB (253055408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13a6ca22d5a555858ed6c82a9d1605026a0a361ace6474f0669ab4e8f3b54a29`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:23:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:23:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:23:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:23:26 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:23:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:30:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:30:31 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:30:32 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:30:32 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:30:32 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7c6d91b3bb31e9f9856af580f3ff6b923dbb8d45e174849f944d54863e88f86`  
		Last Modified: Sat, 19 Dec 2026 10:27:31 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba0b0345ea5dfd84c075875142f9bf152010c7f4b1668ace3d0d8bb46b22f1a`  
		Last Modified: Sat, 19 Dec 2026 10:32:15 GMT  
		Size: 74.4 MB (74422500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb4ee7ab65f0d7dc150a41bb509418c0d468bedfac700d4e94b916aaa9a92ee0`  
		Last Modified: Sat, 19 Dec 2026 10:32:13 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faffcb8aea19aca672a5b35200db07ee888a7830813d07440174457138d7743e`  
		Last Modified: Sat, 19 Dec 2026 10:32:13 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8fd98c6cb9375b2ed360c9f775a5fecb9d475a84ed4664c1ebac114aa48c77d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5324905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97476d9a542cd76489d758ddf3c9f9b321678e20b076402c70f377801de56700`

```dockerfile
```

-	Layers:
	-	`sha256:e986d205f075f9bfcbfcf8a1d2672b4b83e326f79a3cec83f5e75c15f88cf9ce`  
		Last Modified: Sat, 19 Dec 2026 10:32:14 GMT  
		Size: 5.3 MB (5308891 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e910ee862c9accb57add14dd80b676186ac57aacebcb5853be59b7e1f6baf1c8`  
		Last Modified: Sat, 19 Dec 2026 10:32:13 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
