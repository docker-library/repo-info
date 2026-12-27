## `clojure:temurin-17-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:210d6ec5132d9e2eb618580e46e2711c0b1df3c0989508109428c9e3c347d2fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:036709ae0fc1ffccefdbed7191a66721a8dfbda3f1b69cd4ba2f086fc7508360
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.8 MB (278786438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad84c0b423fb7f8ff9277a8f14ffb4d79285373ddb859fa81877ad74b3496875`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:12:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:12:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:12:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:12:12 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:12:12 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:12:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:12:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:12:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:12:30 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:12:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1bab62457ca5834705646608af387677183c04885caf90c05d4b40566e3becf`  
		Last Modified: Sat, 26 Dec 2026 23:13:21 GMT  
		Size: 146.1 MB (146114255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c87968a5d0e32562dafa7c1221038a1e58603b851bb197fb7a44de945b6f027`  
		Last Modified: Sat, 26 Dec 2026 23:13:19 GMT  
		Size: 83.2 MB (83166648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb4e7780e3a63ca23178df0b7b708ab9b06e95a8db0ee0788d281f4ef8fa4c7a`  
		Last Modified: Sat, 26 Dec 2026 23:13:16 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dc0a4d36c4ecc537e8e142e6ae04eff63d655cd397d05b0b7180ad938b9e958`  
		Last Modified: Sat, 26 Dec 2026 23:13:16 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:d20227d84609270e1e8f56a5670f0a46b6b83e3603d44485763551ddadd65efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7533441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82cb27e25e525bc1c5c45c893235d7d70d05f7d913cad0119032afa89ca0e1c5`

```dockerfile
```

-	Layers:
	-	`sha256:7382b0b7c794ccde98364de332bc60e5a049f03384f0e2b2970d97a27cf1fa89`  
		Last Modified: Sat, 26 Dec 2026 23:13:17 GMT  
		Size: 7.5 MB (7517533 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ae67fcc46e219d009c6b50f69296059ee19a3662c84734b479c1e9cb69b7c1b`  
		Last Modified: Sat, 26 Dec 2026 23:13:16 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3066b27a6d40fd1733616b9e7eaab7af6bd94f693108afdad377ae3141a0f68d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.9 MB (277863581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c59d62d161238c5f7c5d963a6957e72981e2c33df5795e73b9d02304c3f659b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:19:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:19:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:19:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:19:09 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:19:09 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:19:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:19:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:19:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:19:27 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:19:27 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d0ac0924743d09c7b512ed7330994645aba2f570aba47452353fcd0a3ddd9de`  
		Last Modified: Sat, 26 Dec 2026 23:20:18 GMT  
		Size: 145.0 MB (144994561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd569179cfc4840becd0b80094ab4c0e92d1882683b27f757d2de9ae0a362597`  
		Last Modified: Sat, 26 Dec 2026 23:20:17 GMT  
		Size: 83.0 MB (82999411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5660a2b7b15ff9fff9a2fde4caf842df5fb591d9216a1271a2a1a772d19b74da`  
		Last Modified: Sat, 26 Dec 2026 23:20:13 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54813c83350606504e8f615de7bd41885bea096624178a66c3e019b92441261a`  
		Last Modified: Sat, 26 Dec 2026 23:20:13 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8f319949afb6f0581e493c5496e6ac785ed5b4b6dd475737cd9342d9449e4654
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7539980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bc8fe4a8b15aaf2e4b9fd7918bc711d727d867d91cd70c039661fc885a97d71`

```dockerfile
```

-	Layers:
	-	`sha256:fe16ce7a47cef8ee9e217a1438c1b5d0eea4c4f4228984c4393a3c4a1d685570`  
		Last Modified: Sat, 26 Dec 2026 23:20:14 GMT  
		Size: 7.5 MB (7523954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18daaf8b77f52f6ae10c4918c9bf81d7e929a0a5b7f16ccd70b4000d76b18f86`  
		Last Modified: Sat, 26 Dec 2026 23:20:13 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:d59bde67b22e54d0689c6f8e620224afe30d496081c5343c311104d935dd022f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **286.8 MB (286787063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf53760869b9e222f66088abb6f01fba8c316bb07c1f3be3ce12a22a6afa47a7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:22:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:22:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:22:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:22:05 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:22:06 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:59:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:59:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:59:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:59:26 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:59:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3088b4d739964053a820eb3703c25b621edb06782c5084d70c8c0aa02edbafb4`  
		Last Modified: Sat, 19 Dec 2026 10:26:06 GMT  
		Size: 144.9 MB (144893052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd5e9f1b0dc855e1264ac64a7d829a3845a288b67e03f84cff5204ee5c807080`  
		Last Modified: Sun, 27 Dec 2026 00:01:04 GMT  
		Size: 88.6 MB (88579468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aef3a75e6271586f1b3d820708db5019d552eafbc6251c7c33541f052597338c`  
		Last Modified: Sun, 27 Dec 2026 00:01:02 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60c8687352799d491d843754f3db88bc87688612fec584a82c0d620e8aa571c2`  
		Last Modified: Sun, 27 Dec 2026 00:01:02 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:e7614d00697022777ce8b67b518a4afbbc6c6d5f6a447321a57d7302c4fd6801
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7535991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52ae70564092c11bc1d3a681cab44ab519cfd6e9cff4a1c3afc7fddd0f6b93ec`

```dockerfile
```

-	Layers:
	-	`sha256:c45f77febe8eec2ad52ece0f9417d2f929da65355d8f3b61ad440c161cc9d72d`  
		Last Modified: Sun, 27 Dec 2026 00:01:02 GMT  
		Size: 7.5 MB (7520990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e26c3443c68df7efb8e60c90fc1ff400099a185c7c4310d18ef9f9490eea9b97`  
		Last Modified: Sun, 27 Dec 2026 00:01:02 GMT  
		Size: 15.0 KB (15001 bytes)  
		MIME: application/vnd.in-toto+json
