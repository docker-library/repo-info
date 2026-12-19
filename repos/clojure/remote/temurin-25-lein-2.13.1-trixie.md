## `clojure:temurin-25-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:a4a2172f48f6ad20107ad2a9a96bc27fe7ea21be489dd2922bf1ee493bb69eb3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:b6c64f88aeb1906efea471d2592545fb4113376f397a03e26adb4061eb139930
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.5 MB (165537224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0a0a26a4a8ec9486d4142c0149edbbe8f5372dfd7940fbdb9af87a133364c1f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:51 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:17:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:17:51 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:19:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:19:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:19:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:19:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9011e09ce1a19dadb967a23e45b5a8a7750a9312373726d575fe966368d060b5`  
		Last Modified: Sat, 19 Dec 2026 03:19:52 GMT  
		Size: 92.6 MB (92613939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b79caf3a32e20d04d56345a2fa844a0538e754602931f9faa217fed64ab84e`  
		Last Modified: Sat, 19 Dec 2026 03:19:50 GMT  
		Size: 18.9 MB (18903156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06254eed8894d21b8944a77305fc52686411eddd34553e3f994f8c174ee35dda`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39bb8c5d71a24035de54bc2a15623f1bd7b8eea3b8eeeb49f080f8c7a66ad894`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:6b013ff3f04e19c4913121b8e17ddb971188025fba28e87d4570e04166786ecc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e14e199bb584fe7b9ff4fa163fee9bab8ba06586d5875c7094fd476c90b9400c`

```dockerfile
```

-	Layers:
	-	`sha256:c0ea315b4bd921ed308fe5c150b48962d5b0e5d64612cd63ada4a0b0e11e64b7`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 3.8 MB (3825988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a9caafeee6b5e67ae7e2096a86be3c71aee702bdf731ca8096c42086aa60886`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 18.9 KB (18941 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:64c69a87625b56376bb53ab2ec6e22508765c5b1dc6339ea4678f23e54e05433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.8 MB (164800782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ca315eaab723fe6e31c922cf8b1fc38e138197afa5091887d91ded8337f5e7e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:26:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:32 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:26:32 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:26:32 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:48 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:27:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:27:48 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:27:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:27:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:50 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ed0fc24d4ca81beab8cbd218484608b868b5c6ad1cbc884fa8ab25c0d662cda`  
		Last Modified: Sat, 19 Dec 2026 03:28:45 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fcd35e2220d43dda7e965e12629300e1013e482835d29628f0666a2bf397b28`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 18.9 MB (18862682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:793e90152a28a93e006f5fb423b7ae5e48ef11fb8b49bc20b0c3918a8401c081`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88c0f8a893466e0853c67a6a835c3922198c351496304943350a4db5a750b59f`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2ec8056d2e91dc78990e08b007d9ee14f1f8d8adda32f4644a4522c49386c655
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0721ecb144d41d66d1f6e70b13c4b26440e3934daf9e851dd21772edeab399a8`

```dockerfile
```

-	Layers:
	-	`sha256:46fae9d5c5a0c99bb43f68cadba5e371c72f3afa9def597b4ada389d43791c98`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 3.8 MB (3826277 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db71fb79050b9a1c5de829da9e27db2538d22bee904a2d988e111b45966fe1ce`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 19.1 KB (19084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:3642013ad65bcaa1f5d888a08c44d3028edceda99058e105335f62d8e2e33df8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.8 MB (166816406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ae9a3f3635bab072ffadc0b7d2a5fa5b1ebdddf659ea8caf1858cd3458df575`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:42 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:25:42 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:25:42 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:28:50 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:28:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:28:50 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:28:55 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:28:55 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:28:55 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:28:55 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039c5215aa7e341edd1ff6be450510d966477b32bbbd234e43e658cf751b5405`  
		Last Modified: Wed, 02 Dec 2026 08:29:44 GMT  
		Size: 90.1 MB (90119604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ad6823e85b312bed379a563ed3adee9ea80508674106502158c0fca34221d7`  
		Last Modified: Wed, 02 Dec 2026 08:29:42 GMT  
		Size: 19.0 MB (18950823 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2532988ec60d8a5b21e35ad5f90664a884678029425c3d45c40e7fe67dc40791`  
		Last Modified: Wed, 02 Dec 2026 08:29:41 GMT  
		Size: 4.5 MB (4515204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:febcbd359955edb217f4a96a8ef71b1bfc77a761c9da22d1a758a5721bf616e7`  
		Last Modified: Wed, 02 Dec 2026 08:29:41 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:7afeb5de102e19cf086797278b1bb1d9957ce3c126115e0c478f6a61b8a47d5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3795184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4081497f907e31269d208dbc809fa14bcdc62c88b19d567d7298463c5a34819`

```dockerfile
```

-	Layers:
	-	`sha256:2121d29b209f14bdf173b333099e4f9f86d2231cb7b6666e12438f1df907d591`  
		Last Modified: Wed, 02 Dec 2026 08:29:41 GMT  
		Size: 3.8 MB (3776187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b98555a109f728e8217220b43eb252fa240562a007e428b134837507af67719`  
		Last Modified: Wed, 02 Dec 2026 08:29:41 GMT  
		Size: 19.0 KB (18997 bytes)  
		MIME: application/vnd.in-toto+json
