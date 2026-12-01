## `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:d081e2699a35498c4b8c6a669126c8df6c276fa7d9ff19682682cea00558c815
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:b2722d83b61be74bf9a09123dfb9bc417eef3cba099aaefe7d453028c7197008
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.2 MB (220181808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8264cef858c484c2537baba72e9fa2752901eb68fb6d664606db5b7a7fe21e2e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:15:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:52 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:15:52 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:16:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:16:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d72f8371aab2e9d68e931d6ea38f5b7bfa2a75412a5bfb3c7f18e25fbcc599dc`  
		Last Modified: Mon, 30 Nov 2026 20:16:28 GMT  
		Size: 93.6 MB (93649624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d19728dc06225c47338074d1e75180c65c1a9ee9ec581bbb76414d22309a590f`  
		Last Modified: Mon, 30 Nov 2026 20:16:27 GMT  
		Size: 78.0 MB (78004265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:276b4bb7f376c47be718929ef7e65cc481e929e463b8db3394c11c0245eea746`  
		Last Modified: Mon, 30 Nov 2026 20:16:24 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:827c4a820e668efe6fcd0898e9b582b4dda2aaa2c94a332fa623f3cbdcb15173`  
		Last Modified: Mon, 30 Nov 2026 20:16:24 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:24e65f124ab663bca92173b00e9d0cf34351fe18abe71241d9d95369747f0003
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7359599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9681a1e297ae3067acc54930aa030ab673f431423f4b56192f0d27bf1097ac59`

```dockerfile
```

-	Layers:
	-	`sha256:90489559eccf99504d90a4aa1ad3270f2b91380c01f209f89d5094f577f48352`  
		Last Modified: Mon, 30 Nov 2026 20:16:24 GMT  
		Size: 7.3 MB (7342991 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9c53bf7f4d3b8c10053d78ea53040575b3e8625db8fea115fee2e424b3effbc`  
		Last Modified: Mon, 30 Nov 2026 20:16:24 GMT  
		Size: 16.6 KB (16608 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:faa0ba9f58555b5c86a35669ab22fd19ae9ac5d4eb107f433ab6c69ef650ae66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219062729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c48ffd6d453b1e489dae01e1b73ea85e5e149ec8a8fe9fc19fa4ed74ee483721`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:21:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:41 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:41 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:21:41 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:21:55 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:21:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:21:56 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:21:56 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:21:56 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b914c0f6e4373f3c5a500e88b49fa7f91506ef5184c1931c64ca75d09bd0ab2`  
		Last Modified: Mon, 30 Nov 2026 20:22:19 GMT  
		Size: 92.7 MB (92662933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a21974a34ce1ab0346d77882f998a57ccba535cedf73f719a8353cad390929`  
		Last Modified: Mon, 30 Nov 2026 20:22:18 GMT  
		Size: 78.0 MB (77985996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:382cfe956d6d21e925b702ac968e1a0640f6fadec7d159db704216858a14dbc0`  
		Last Modified: Mon, 30 Nov 2026 20:22:14 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:596cb1e4058846636ca42a45a67971ea65ec995270a0b2f8538c624603b71bfd`  
		Last Modified: Mon, 30 Nov 2026 20:22:15 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:07cf7e96b3811bed09bee83b07cd681fc8e25f1fdea6e5b748887ad33dc7d7f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7365526 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a79a9e5228fab75af6118135fcea362123b92b407271952c9c2785f67ab7ef89`

```dockerfile
```

-	Layers:
	-	`sha256:76a3b8bacb9f4145d24b385dbf79de8d422b8837337018e7b257f57da569d797`  
		Last Modified: Mon, 30 Nov 2026 20:22:15 GMT  
		Size: 7.3 MB (7348775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3b20cc929de514a58ccc42ae561593fce156e863c3c45c89f0d74b9e348a39b`  
		Last Modified: Mon, 30 Nov 2026 20:22:14 GMT  
		Size: 16.8 KB (16751 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:aea65bfe483c4f32784b6f9c3734e78f298e10d48bbe2e5776c5654f633c19cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.1 MB (228127946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3bd75d351cdca1d7c582db912bc5d5c54914d75491918dcb330151139430009`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 13:08:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 13:08:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 13:08:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 13:08:35 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Tue, 24 Nov 2026 13:08:35 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 13:18:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 13:18:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 13:18:58 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:18:58 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:18:58 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:732ff8f4ca1196b65fef769c8e14593bd1aec841247c097cf9f07f3eb8f9ab45`  
		Last Modified: Tue, 24 Nov 2026 13:12:40 GMT  
		Size: 91.9 MB (91933328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b3e25c369af3e556839897eea62c1b134e860165b9478b7c374c25dc22eb2a3`  
		Last Modified: Tue, 24 Nov 2026 13:19:51 GMT  
		Size: 83.8 MB (83824577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88083676fd3f160a16994790959ff4772c0edd961ad95055843ab481f798e85c`  
		Last Modified: Tue, 24 Nov 2026 13:19:49 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff20280113228ce3b55c76880f7f655e2217a95850c7bb3d05333ad4d58df801`  
		Last Modified: Tue, 24 Nov 2026 13:19:49 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:86b2f1058f164ac1751d877a1d5e1bc130ea1a57e0b623646063a1b3f9b6e410
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7346941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d1a3319e28af9204de27c030070d600f714f90e59d2b92f09881641d071938b`

```dockerfile
```

-	Layers:
	-	`sha256:c1ab277fd9a6f0626708345706f8be853c18c12ab71e03d766c796672b000d38`  
		Last Modified: Tue, 24 Nov 2026 13:19:49 GMT  
		Size: 7.3 MB (7330272 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a85900900df4fff10bbd6c247b84299d4309e069e3b2268d98bfcef2e493597`  
		Last Modified: Tue, 24 Nov 2026 13:19:48 GMT  
		Size: 16.7 KB (16669 bytes)  
		MIME: application/vnd.in-toto+json
