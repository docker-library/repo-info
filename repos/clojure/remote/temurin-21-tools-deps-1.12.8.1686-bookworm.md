## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:3c81afff9a80557918203474ad1f0ff3c5ed9397bef5cdb0cdcba44c6b5b4b69
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:7e37be12fe61ac37763c0f4208956daf290aaae3007bb2e932dffbfefa1a75ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.0 MB (284972850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:337e331ddee09596be93df772a68dc073046fdc95dfd911950a86223f0b6aa0f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:02 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:02 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:17 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:17 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:18 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:18 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:18 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13ff322f6c09300f6d80732b1ecc78622f24ef6aa385f93013abadb06dfc27c3`  
		Last Modified: Mon, 07 Dec 2026 21:30:42 GMT  
		Size: 158.4 MB (158440934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87e4338d16f82bff703e45dac1f8806dac30ef7f6b170f45b500991add75d9a0`  
		Last Modified: Mon, 07 Dec 2026 21:30:40 GMT  
		Size: 78.0 MB (78004001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7815ce4ec5c04625d61821a5c9e3e28d92b60a041bc890c8bb9cf6b06c3e0ba`  
		Last Modified: Mon, 07 Dec 2026 21:30:37 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a49374ab46d2f8466fc0cffd1503812c323b6427d1ab6084e222435d19460e8`  
		Last Modified: Mon, 07 Dec 2026 21:30:37 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:d3a1c7834fa162bb0d00fc5cface4d52a5c5f838ad10e156e0c80a5e4e74e78f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7397813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dac0ad941a81ec948c00d2efef4e45e95558a151ed35270bd0175b4d8c8f44c0`

```dockerfile
```

-	Layers:
	-	`sha256:1dfb805aa2e102f794a24ebfd57073dd588af67c9cfd560161780b73d27b5702`  
		Last Modified: Mon, 07 Dec 2026 21:30:37 GMT  
		Size: 7.4 MB (7381197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9142ac4188700ecbbf84fbb26b7d182a5acf133b5652e1804a8981c2eb00dd1b`  
		Last Modified: Mon, 07 Dec 2026 21:30:36 GMT  
		Size: 16.6 KB (16616 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a9b19b5367ae3f4c682a8223c6561a75ed69f3b716ed9b9bf772fc22939c9551
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.1 MB (283119668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7b759ec2fd0ebfca8a240a2671b6a628fc90305f6f42f534272b5af4c7d4443`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:08 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:08 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:23 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:23 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6662e038d7f4ebcf1fee17b8566cdfeed39ba8f67323ae6e69a74da17b41e853`  
		Last Modified: Mon, 07 Dec 2026 21:30:47 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b272abd3160ab5e8f1dc07ad3e060b0f2b0a9e5df26c3df87bc3f9549c0616`  
		Last Modified: Mon, 07 Dec 2026 21:30:46 GMT  
		Size: 78.0 MB (77985248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4c0ee2747f350cedb6bbdff8c9d2873d8b061eb7870b60ad965c8235b6fa466`  
		Last Modified: Mon, 07 Dec 2026 21:30:43 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39e8f339216b3444da1674b5a3e668b186d41d0c61194d69e95331eddbcb7fc5`  
		Last Modified: Mon, 07 Dec 2026 21:30:43 GMT  
		Size: 893.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:e69a9c4f16889c08d087d478bf8139a4171840446ffe5fb4cea6181e219e07af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7403742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6097a543cbacd5cf6b897051f72819b578509aa967d4b843253dda614cdfb27f`

```dockerfile
```

-	Layers:
	-	`sha256:ad7706770c861a80c78af6201e6df061d39e34a051774ecf9d1c4935517d2df8`  
		Last Modified: Mon, 07 Dec 2026 21:30:43 GMT  
		Size: 7.4 MB (7386984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1adfa55a3960a7e109723dbe1aa94113d1f2b8aef68ce857f2cb8a4d65e3f47`  
		Last Modified: Mon, 07 Dec 2026 21:30:43 GMT  
		Size: 16.8 KB (16758 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:561ff7f2a26ff722f0f96b8d768558aeef927419141be97c39ddbdf9990d0943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.8 MB (293789288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47803be8582e4fc3d2705384a9ccf2a282b24c068dfe8c70e86dc677e73fc158`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:42:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:42:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2c77ee67846c91949e5b295620527d22ba8832bc99fd7cb506d95556ccff343`  
		Last Modified: Mon, 07 Dec 2026 21:42:58 GMT  
		Size: 83.8 MB (83822750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b1f79ea34f21890630043fcaed518bd7819e0b9a4129f17401868dc0227457d`  
		Last Modified: Mon, 07 Dec 2026 21:42:56 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8e8737e38269354247b168dc5ab9c23e8fc413b1be87208cbf81cd682865a0b`  
		Last Modified: Mon, 07 Dec 2026 21:42:55 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f40ffa3abbb6943dfd4d4f02c27e16860719039e2a827a9f429e8e89e7fbffa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7401851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe3b5beafa3664926f2fdd60ac0ef56369316a1ec0e516def7be57e6e0b92f53`

```dockerfile
```

-	Layers:
	-	`sha256:4db2ea0ae4373b854b84f11ecd9ab0712790ff5ee84bc666e4f2b9f77b0c696c`  
		Last Modified: Mon, 07 Dec 2026 21:42:56 GMT  
		Size: 7.4 MB (7385175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b08b98f448a157a122cadeccfd606c76fa54b0a732edf7288199f18af1bb2d1`  
		Last Modified: Mon, 07 Dec 2026 21:42:55 GMT  
		Size: 16.7 KB (16676 bytes)  
		MIME: application/vnd.in-toto+json
