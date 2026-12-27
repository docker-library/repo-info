## `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:686f233831bffdaa163b9d2dc5c5e7d7cca84e98c1f018c29935195463ab6fc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:9bf4172cbfae71807ca8418f5972c9c9c82750c3a27ff7b6d77ac6c5761f69ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.1 MB (193147204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:149820fd46dd4dd2c5cb587f05de9c29f509724c073c650f79cba246083e5b7c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:15:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:15:29 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:15:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:29 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:29 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:15:48 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:15:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a168b9a006714a8bcb2d1b6f47a286a40188cd8c8242e6ba0c4cb2f2f34bdeb8`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 93.6 MB (93649718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d42318e86017750323c1b4691d0ad67ba31ead9c9a504a4abcbbdeb49bc51fa6`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 69.6 MB (69566130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:505d2d4fffe7c5f1b4687dd3c1079b30a96d440bcca1c6cd4f9a906fc2d4d257`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d6ffffdb7aa28fd0f803705d0164ff8d88fa36d07fcdb7bcf4b35e6ed9a79ac`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1e1c2b295207042c45112ee93b00a3b74df3219b24a6e31f61774445aeff05c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33c81a6261876b2afdb5d9bd06e7070c5dbaa322813012c80e21fd51791b4485`

```dockerfile
```

-	Layers:
	-	`sha256:8ad4fbe4029ad8b33a69bdfc89aa088b9db792a2871bb01eb66cd28ce7abe1eb`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 5.3 MB (5267277 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a619391f2db9a1fbfc176fca13e4c5a1ccc3dace96fb1ae28ba2f9c886184ba`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:953ed13e38d5ce0e381b8b94cb689c88fea7eeb510a8bf40823a0da0fbaac1b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.3 MB (192341867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5cb30848aa0b52e0198b31c178d451d1fc08a48d2bf8eddeca37960ba1d7449`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:22:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:22:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:22:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:22:16 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:22:16 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:22:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:22:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:22:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:22:35 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:22:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:922f675e03488e092994a2cc048d45bcc0ea05c422d485a6b75ca47a2b49464b`  
		Last Modified: Sat, 26 Dec 2026 23:23:25 GMT  
		Size: 92.7 MB (92662943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:982996a5b436d4dbeac7266e7fa79c2bef1b56b858689b7cd21aba752a96d3be`  
		Last Modified: Sat, 26 Dec 2026 23:23:25 GMT  
		Size: 69.4 MB (69393090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66ab1ec413ac86e5319920e8a31f3199aa69ad34dc412661a2c18434136c8839`  
		Last Modified: Sat, 26 Dec 2026 23:23:22 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6f6bc448ffdc0c9336aae00443ae982d8798d606b712106d7a9631df86a6841`  
		Last Modified: Sat, 26 Dec 2026 23:23:22 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:698e738a40ca835433e5253fbd64100b90c2b9f8131396ceca7b960ed64fb8c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5289140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9b617c871b8bb9dbcff1885a12e4e70023022a289f65e42e43400dbd0a67ff1`

```dockerfile
```

-	Layers:
	-	`sha256:8b2a3a6b4a1abb43ab732ce97a47c7994d53521f5b2e97aebcd1a18cc224acfc`  
		Last Modified: Sat, 26 Dec 2026 23:23:22 GMT  
		Size: 5.3 MB (5273063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae34d60ad5cdd6f8b3e2f0278c8dc6003b212bc633d0540006941fa69f130c97`  
		Last Modified: Sat, 26 Dec 2026 23:23:22 GMT  
		Size: 16.1 KB (16077 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e20348895e5e8e3c8c53bdf1d787fbbd3d0229cc981a1777c08984b5fea634bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.7 MB (200657271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36e3daaccc5566f001bad9becce2c43e23200337d0412b4de7cc3a29a8ba69e9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 11:03:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 11:03:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 11:03:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 11:03:10 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 11:03:10 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:24:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:24:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:24:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:24:14 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:24:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06859eabc362753792954fe8a9343b7357c790a01da55e81ea28cf81f367729`  
		Last Modified: Sat, 19 Dec 2026 11:07:58 GMT  
		Size: 91.9 MB (91933324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cebd65652f3b1c048946bbed70828a06009c580a2d5437fdf62739ae05d81fe5`  
		Last Modified: Sun, 27 Dec 2026 00:25:34 GMT  
		Size: 75.0 MB (74984067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2666c4b1bb589de32a7a23a26c3acc3a496702d1e079565b1505266a8f55c4be`  
		Last Modified: Sun, 27 Dec 2026 00:25:32 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe40adf80b7aef413be6455217c217f08bce38511b7fb4317f8cae230d0c544`  
		Last Modified: Sun, 27 Dec 2026 00:25:32 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:89429ee65b8c3a1edb5277759fdddba477a554bd3be2ac4ab1350164e1063104
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5270017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:389518a3098c4e45d01f4df72914e501b9a5bb8faf0e76e985409753a90b5c06`

```dockerfile
```

-	Layers:
	-	`sha256:8fc28af0864caf62b36a4ff496a1b53b1e55a5b68a4ebc2f421d296103b04d02`  
		Last Modified: Sun, 27 Dec 2026 00:25:32 GMT  
		Size: 5.3 MB (5254011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8baa74b0fb6d642d1062bf59a8b72c5e39dd19b07e26f87f156085d3d1a2e3c`  
		Last Modified: Sun, 27 Dec 2026 00:25:32 GMT  
		Size: 16.0 KB (16006 bytes)  
		MIME: application/vnd.in-toto+json
