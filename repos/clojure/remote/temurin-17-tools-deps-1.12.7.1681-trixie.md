## `clojure:temurin-17-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:ca4730b64d28f05667ec70624b1eb0de159acbfdfa770d7b2fd68c5e59f62a20
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:cdbb159fe8610ac40a8259cc3843ccd68238612f367a63e6f277308bdf5353d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.1 MB (278107623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8299f9cb6f3524c2420c3febf174b7b37e7c1e58b52948e1f58035e5b154fa37`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:52 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:52 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:07 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:07 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:07 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1c06e1f75acd950dfd7631ebc04289fdfde4c57b45b6a69d62330efeab432ba`  
		Last Modified: Wed, 02 Dec 2026 06:33:28 GMT  
		Size: 146.1 MB (146114279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff9001c2edfde6f60c41a60acdb386233367679ad8e26923bf1cc5e333947f1`  
		Last Modified: Wed, 02 Dec 2026 06:33:27 GMT  
		Size: 82.6 MB (82582515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0646940f78571c00effcb26559d5b826296a323053186149b8fed4563cc50cb0`  
		Last Modified: Wed, 02 Dec 2026 06:33:24 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b20cf18581638c5a49625b160253512212246f280580d22e7d8639a9c87022d2`  
		Last Modified: Wed, 02 Dec 2026 06:33:24 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:d29e6379f9a96929325b951184aa35a84ffc392991845f0b903d3d7989064ed2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7491923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:737913ce1ef3994ee9a7bad409c9cd8dfb178a21cd057b9c243cc56066764633`

```dockerfile
```

-	Layers:
	-	`sha256:87b9f573a46f0fbfd39a3a1ddfebf323f52ee9f380211189973d4daeae35a416`  
		Last Modified: Wed, 02 Dec 2026 06:33:25 GMT  
		Size: 7.5 MB (7476015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:865bd63e14b6e70557904ffb2f20a72a13fe503a87813d91cb821c15b286e613`  
		Last Modified: Wed, 02 Dec 2026 06:33:24 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e26eefbae1aafcf84e4ac4b6ed69777ac0ddde319575f759add6bf9172668fd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.2 MB (277177744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1289ff14146e41d209625edd6767848f2f7baae1d44ed910cbe3a6a6e9cb2b4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:02 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:33:20 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:33:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:20 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:20 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3db80853bae0598aa0549760abcdc80a7453bbb5daa47a1f20e545fe0573de81`  
		Last Modified: Wed, 02 Dec 2026 06:33:43 GMT  
		Size: 145.0 MB (144994535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c3e4732847c0970acc964ca99eb6b1b362771b1c5c998ef897619581ebe3a2d`  
		Last Modified: Wed, 02 Dec 2026 06:33:42 GMT  
		Size: 82.4 MB (82411584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b116f393304dea0c1fb6154e0559ef5c1d6ef5c61bea2c3a55295be665b87f19`  
		Last Modified: Wed, 02 Dec 2026 06:33:39 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf3ad73823bce3e65ce4ef2275deb9ba8c5bc8e5efbb8442dff97a66b9876263`  
		Last Modified: Wed, 02 Dec 2026 06:33:39 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:831475f3e9ef616d226744f33b4989a4d66b9850776a0f37804155c91b2fbe86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7498434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8fbae2914720d48a22b428ae4e42cf4fd83f480e782e51e19d011519180fe4`

```dockerfile
```

-	Layers:
	-	`sha256:d713c1567e5e3be36ea0666d4ef6aaddf645051cee9c50e407ef10d32e26e337`  
		Last Modified: Wed, 02 Dec 2026 06:33:40 GMT  
		Size: 7.5 MB (7482408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3f4e61bd39885b6feb0283297626ec95f37dc001544f66d848db91760617d64`  
		Last Modified: Wed, 02 Dec 2026 06:33:39 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:2632c494a780544e94e9bcb1891c514ba828e0ecb9af70ea143e01508fd2bed6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **286.1 MB (286128138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89828b560478b480011c070ef15978126b1df0544b77945e5a1bfe7e7285f4b0`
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
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 08:09:13 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:16:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:16:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:16:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:16:35 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:16:35 GMT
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
	-	`sha256:9d2d1c6424a022a113a7af16b1996848ad32c95310a3e02347e14efa7551b4b5`  
		Last Modified: Wed, 02 Dec 2026 08:17:21 GMT  
		Size: 88.0 MB (88003702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c74c1601cdefbbb10dd38124c46e845365b8d007cbc8c60108d79404d8a80f3c`  
		Last Modified: Wed, 02 Dec 2026 08:17:18 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f6efdf8b276acfa6071450e1f40754da1157a59f461ed3c3a4632920fa31e6`  
		Last Modified: Wed, 02 Dec 2026 08:17:18 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:de1df68fc69428d3f8281831e37b5dd6a2119664f63cfe712efc980fdd7b0e0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7495139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47816f490438460fd1d78ca928ffe5bb36fbd826cc18ddf57d8fbe6ddb7fb5ef`

```dockerfile
```

-	Layers:
	-	`sha256:89ad1e33d3794e2c00cc64cc16aebdbd3c29c126652809495fd6547b2d6e6914`  
		Last Modified: Wed, 02 Dec 2026 08:17:19 GMT  
		Size: 7.5 MB (7479184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7ba533006516a4c3f52a048e554143e41a0c399b8b2e68d097e13f518160507`  
		Last Modified: Wed, 02 Dec 2026 08:17:18 GMT  
		Size: 16.0 KB (15955 bytes)  
		MIME: application/vnd.in-toto+json
