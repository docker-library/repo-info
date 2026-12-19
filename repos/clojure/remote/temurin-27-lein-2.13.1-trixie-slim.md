## `clojure:temurin-27-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:14dfabe67ec5cc2659d5835659c8016b28a09714f936c329bae11088f1e085dc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:cb57d1b90a51b4128fbf1664585737acf98911a24dbbc76f2b0b3b8c9d5ba8a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144840016 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2652164181d70b33b442e6eecb277cc39850610a225216daf2058ef9a8547474`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:04 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:19:04 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:19:04 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:20:14 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:20:14 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:20:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:20:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:20:16 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:20:16 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b72eb1f9f4934739ffa24501e5af2322b35cc26c877da98d20db77a0c4455826`  
		Last Modified: Sat, 19 Dec 2026 03:21:09 GMT  
		Size: 93.6 MB (93649634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1021e111bdc8c1073f33e6f522bace2ffde1b1489043453da3a4387ec85e17d`  
		Last Modified: Sat, 19 Dec 2026 03:21:08 GMT  
		Size: 16.7 MB (16744475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8aa478affc91cfd2f64ce7ad269a5ffe144bac8670c234a718659858518b8b3d`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 4.5 MB (4515164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4739e9ad64961db398e7cb37a68d19647101fdd21f4a60e9763d64077ee31791`  
		Last Modified: Sat, 19 Dec 2026 03:21:07 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b0bfc160ab1ffcf21be7b79fc5006dc1039b4321b3ddaa6c520d30126974bfb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2386290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c85dacea7465992a84cced8cb37948679f359a67d83cfd742ea9f789bd0430b`

```dockerfile
```

-	Layers:
	-	`sha256:375ea3510ba8461ec17712b5457400b14870a26f877a25a5718f742e4fe84f26`  
		Last Modified: Sat, 19 Dec 2026 03:21:07 GMT  
		Size: 2.4 MB (2367948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14ac00f60ea2ce068dd8fc8b6cb1dc1ca385b4bf52e58340f9f19ec171b0cd5d`  
		Last Modified: Sat, 19 Dec 2026 03:21:07 GMT  
		Size: 18.3 KB (18342 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2f9aad373f71ccd9d1eacd02059a2a68a20549733f0c0384188c1a8d13f87a98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.2 MB (144175556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e4e51334337f9b183ff02671c3ad7a7c0eaa8329ba90cc86f597e9d2a1eb51`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:28:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:25 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:28:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:28:25 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:44 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:29:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:29:44 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:29:46 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:29:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:46 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:46 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b59ee4c7ad89901556e5eed08d2274bf0d816b6ce76fb868cfbe153b24b085`  
		Last Modified: Sat, 19 Dec 2026 03:30:36 GMT  
		Size: 92.7 MB (92662950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05ac7dea46e779709f25985b9327bc916f5cf5ebd02d2b4b7f6d50256dccb722`  
		Last Modified: Sat, 19 Dec 2026 03:30:34 GMT  
		Size: 16.7 MB (16712207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ef6612b0fd175f15348039c55251b553001734a2af35477fb8322498ad9863e`  
		Last Modified: Sat, 19 Dec 2026 03:30:33 GMT  
		Size: 4.5 MB (4515178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d354fe7944e2df2dc86177c51f2cc12c19a65b2c159eb3ed9bdd9eeb8f2d5cfd`  
		Last Modified: Sat, 19 Dec 2026 03:30:33 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e26696537ad6f9b4c11ec9a52500a62925c87d144f78f4b362bfd8b9d47e4f73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2386046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7a3ed276a1e25c42df0b559b5ebe866ae5db49b5501f8a8b247800b5863a6f`

```dockerfile
```

-	Layers:
	-	`sha256:312152029c09c6cbe8e02d1e038d2f5a1a2d28a899b7f99615e556ebc7fc125e`  
		Last Modified: Sat, 19 Dec 2026 03:30:33 GMT  
		Size: 2.4 MB (2367583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71a0f0b10b4827a623b135b2847066e46b3788a11eb047fc82b51e308e48f1f1`  
		Last Modified: Sat, 19 Dec 2026 03:30:33 GMT  
		Size: 18.5 KB (18463 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:a10bb0c8af611e6a3269909e1ab3ed2736eccc2796e47c77e2153cab7bfe47b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.0 MB (146970077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a99b2a8f6ba818691d70a19b58dfd46bcc33b2b4500dcd90ce92a51b92a732`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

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
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 11:03:10 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 11:03:10 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:06:14 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 11:06:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 11:06:14 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 11:06:18 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 11:06:18 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:06:18 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:06:18 GMT
CMD ["repl"]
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
	-	`sha256:9a685d45001d9f35a639bfd5be15b7f1aec5b1b123d3792a41622852944ca105`  
		Last Modified: Sat, 19 Dec 2026 11:07:56 GMT  
		Size: 16.8 MB (16782266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6184bf31bb84ed3ee9e5e7e862d3123e41649be8de90237f24d71bb59fab10ea`  
		Last Modified: Sat, 19 Dec 2026 11:07:55 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:628ca5d916311518811a6a11be6a6cae9830a157d357264855e8904dcc61dada`  
		Last Modified: Sat, 19 Dec 2026 11:07:55 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2b1f80b874df3f854a9a39f29fdee2ff1d5633d0abaf6131dce64036a5b3395f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2369555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f881ea39e016e858ec03dec4f624e7c2d0f3377554f99c438337ccf32f25cb3`

```dockerfile
```

-	Layers:
	-	`sha256:92020ed7e687ca14acbf7a011039f510794d7225b14838a0e28d933667133321`  
		Last Modified: Sat, 19 Dec 2026 11:07:55 GMT  
		Size: 2.4 MB (2351169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50645f2de656e30003f5136fa6ef76aef09d6bf6993d81434cad1889a3182a00`  
		Last Modified: Sat, 19 Dec 2026 11:07:55 GMT  
		Size: 18.4 KB (18386 bytes)  
		MIME: application/vnd.in-toto+json
