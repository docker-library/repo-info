## `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:17ccda837d56aaf669420284df69c8f724c64db0b67a38ce43a942cd2d42d3da
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:c9aaff06eaf8acf2e04bceb5f8515211946dd8e694011622fdf55101cbebf03a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.4 MB (188415520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72fda340576a8b1a75de54ee879b52f0d1ad2755a8d184652006dc42d17f3bd6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:19:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:18 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:19:18 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:33 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:19:33 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:19:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:33 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:33 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e876f66a2b63fbef8a33bc066419463742af29ffe18e9728668a77dea225ba3d`  
		Last Modified: Sat, 19 Dec 2026 03:20:24 GMT  
		Size: 93.6 MB (93649635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89417cd20b10abf695e46fde4f1c7e7807098b05240ac59c674930c1c4551252`  
		Last Modified: Sat, 19 Dec 2026 03:20:23 GMT  
		Size: 66.5 MB (66510559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fb0632d0559968f3007cb32481be2d0f151a8fbd0d3cc05000f66df36ef060b`  
		Last Modified: Sat, 19 Dec 2026 03:20:20 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d218cc32d3722e805a530b25aae5b2927da60484617aed35cd585efc13f1ff6b`  
		Last Modified: Sat, 19 Dec 2026 03:20:20 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:22ab886a17df5e9dafb57509207342cb6ba801f97e0e7de2eb3d263c6daa207b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5140723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:110687064daec8b189d8925f4218e6787ae2016bba5409a485024309efd4c46a`

```dockerfile
```

-	Layers:
	-	`sha256:5d7a3cc615583cdd2474087cc72920192c7f5ce5658604281a32d82312e8808d`  
		Last Modified: Sat, 19 Dec 2026 03:20:20 GMT  
		Size: 5.1 MB (5124740 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25c73abd64ed1547e1545b92f5d82f77d640aed3b5975a583d266aedd6a584c8`  
		Last Modified: Sat, 19 Dec 2026 03:20:20 GMT  
		Size: 16.0 KB (15983 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:7f0643182b3aac032bdd72587ddb39fcff0e1c2ae9bbf4658afbdef918a5f951
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187314656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21d994a9c0f400995ceb16fc9ba8cbef71c25958080bb0660d3b7251c2817771`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:28:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:32 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:28:32 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:28:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:28:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:28:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:28:46 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:28:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52050df59bf4465b4ed4ccf418ba036e30a437a698e06a4748c5881b2cc8cae0`  
		Last Modified: Sat, 19 Dec 2026 03:29:39 GMT  
		Size: 92.7 MB (92662950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad6a08300c8e3f22f578783ef9b63962610f6d4c5fd2ef1f4c354bbaeb537b66`  
		Last Modified: Sat, 19 Dec 2026 03:29:40 GMT  
		Size: 66.5 MB (66496050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530b25ae19bb28001265ca7574e843d261b51c9ad8c009edb9fe22a27c59627e`  
		Last Modified: Sat, 19 Dec 2026 03:29:36 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62884767023d5da3ad6ba888fbd3105f41a19e3100aea4dc58ebedb698f3ad1b`  
		Last Modified: Sat, 19 Dec 2026 03:29:37 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4eef04582f757b9457dd42fc18ffd23bfbd94c0c3bb4321b3fb028ac48a143ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5146599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e31d76022c46f4fca7bbe7beb2f081e401cabae516338e98f595278308c9a2e`

```dockerfile
```

-	Layers:
	-	`sha256:8754800622905f13f7300ef4466b11e50e8e37649b1489a72c9063cf638a559b`  
		Last Modified: Sat, 19 Dec 2026 03:29:37 GMT  
		Size: 5.1 MB (5130498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b0da920b34caad2a67c5ffc8cb3ba03617677eadc8fe2c39edcf774ef2f36e9`  
		Last Modified: Sat, 19 Dec 2026 03:29:36 GMT  
		Size: 16.1 KB (16101 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:a7aff992e3f5c6a7a9f9531340c36ee0c902df85401b0c0eff7a343bf4d625bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196357034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2dabd7aa878aa45e6bc875292bb3ee0f43c193f103a592132955ab175a633eb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:57:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:57:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:57:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:57:58 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:57:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:09:17 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 11:09:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 11:09:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:09:21 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:09:21 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c27667116e54eb59260206c15082f1a86b8a551f6c4e54597a4eefb4400c1fb`  
		Last Modified: Sat, 19 Dec 2026 11:02:28 GMT  
		Size: 91.9 MB (91933340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208d92798841f4ea7391990fad4e81e6c2942647b1ddafd67eddfd4a5406152f`  
		Last Modified: Sat, 19 Dec 2026 11:10:47 GMT  
		Size: 72.3 MB (72334765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b05ef8083a4270d94827a49e72e7517e5bad42a7ce73be421ec6c30e3c2e11f8`  
		Last Modified: Sat, 19 Dec 2026 11:10:45 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7787a051ba390c025ca0408b630f34318d70fbd64fd8d82d98952824db9dd1d`  
		Last Modified: Sat, 19 Dec 2026 11:10:45 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:038ab0cbce07a75d5fbef617c011a37728488c5469a46a02e092a81e011f44ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5127343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a12cb1cae2f976976fb719085ec8b340a495efe8b204edbdc1b5bba84ae0c861`

```dockerfile
```

-	Layers:
	-	`sha256:9710fce09288b3d2b3c3e8e873205db2e48a5832087fa31d2a320f5572a54d11`  
		Last Modified: Sat, 19 Dec 2026 11:10:45 GMT  
		Size: 5.1 MB (5112265 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9e5aeb8d52fe77ed9049ad3e0d3843925af0309c7763e94dcb3301f94dbb889`  
		Last Modified: Sat, 19 Dec 2026 11:10:45 GMT  
		Size: 15.1 KB (15078 bytes)  
		MIME: application/vnd.in-toto+json
