## `clojure:temurin-25-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:a6cd8907e562b9e205d7b06b78138be940ff2edcc0d4659a068db02367b9b4dd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:7ee6b7a74c30f442f12965e5218fff1bd72c1a7fb20b4f7158cc2335c5452b5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.5 MB (143463505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b6729915de25f9797b11f57eae2306a22ab6742c190d11bacf241137153550d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:26 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:26 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:36 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:36 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:38 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:38 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:38 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:537b18ab36d31213272e1097bc639ce807f4a7d6443082a4ffaf5cae219546cb`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 92.6 MB (92613957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a32aface58d1ffa7abd4482a4a6a8345520b1efc59790f1c23e62004c3a93d0`  
		Last Modified: Wed, 02 Dec 2026 06:35:56 GMT  
		Size: 18.1 MB (18085478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518a52ee1372215592601ecac96306d8392855cc740139a7cd893fad6e4b19f9`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 4.5 MB (4515181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8deae49ee7cdbf1714550907c9da4bc70ba2a7a9d4d441796687ee5c5a3414a`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:23d6b7625b78b26fc593e4c415539f120071447b5828a0fecccc9c7d48cdb016
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2723405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64b36f2380f9f511d578e164910c890ecde247d7e109a2cdec52ed9165e5d03d`

```dockerfile
```

-	Layers:
	-	`sha256:6567a0bfe1e72065582cd0944d2c57f71c82e58d98773eae5dd60c97b13fc3b1`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 2.7 MB (2704381 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ac20c01b2a8b2fd19621b808fc7a251cfaa647649488b5ba3c9d7de2f06d596`  
		Last Modified: Wed, 02 Dec 2026 06:35:55 GMT  
		Size: 19.0 KB (19024 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d42d74e90b946b8ab12cf8bc92f819d0ad70173bb2ec40c77236d66e5650382f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142130881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40b6142b7e1197a7220c1235d9cb911da603e32678a351356ddc0198739ec8f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:48 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:48 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:48 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:57 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:57 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:59 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:59 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:59 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8328d579ee9fca510370e7683af6cde30ff85bccc782fab6529be4fefff7c4d3`  
		Last Modified: Wed, 02 Dec 2026 06:36:18 GMT  
		Size: 91.6 MB (91553994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd222618af52bb770c92c86f538642bdd8d0de29ca79866c268985b03675570`  
		Last Modified: Wed, 02 Dec 2026 06:36:16 GMT  
		Size: 17.9 MB (17916427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47c51b0433bc3435542359a9944095d6fdc9db0a85003896dc9bb1ea5cc12b6b`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 4.5 MB (4515226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41c7fa45fdbb02594fc5b63d07f96996a3f3d67e1024196e15b6036d63b7289`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:a0816cea0a63258149c22fce5fee582aef5cc3e70c3713a964c246aa7d10707e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2723186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d5ae2cfe79052f2de522349174c1a330b30df6e2b8d825895d7e565ead48ab1`

```dockerfile
```

-	Layers:
	-	`sha256:9de8edb0de81d57bf737c06d85a45bfbcd49ba0bbdd2899fa9c69e61bba71bbf`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 2.7 MB (2704017 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c42ce0944c5070e0dfbd5aec810807c0bf5e0396c2f48cf76679f5384665121`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 19.2 KB (19169 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e6f13e6d471e6b41ef5575ef2fd4898dac3e75ea675815be09dd82a97876f9ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (145008763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b9595fcfcfad77d1042e16de0549b8283cc4a88d395577bda1b7c3726ae7f33`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:22:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:22:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:22:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:22:21 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:22:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:22:22 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:24:55 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:24:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:24:55 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:25:00 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:25:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:25:01 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:25:01 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780246dd615b71be4a07075ee9dc64ffb6beb7f62e77135a2254adc63eac4740`  
		Last Modified: Wed, 02 Dec 2026 08:25:37 GMT  
		Size: 90.1 MB (90119605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04fccc76c6bfd67e4890b0c8195603ad769a8f6633c0bcb3ea27295999e167ef`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 18.3 MB (18279502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2c2a539e25b941d7a437a85a0e82f885064de40d940e3dc3d333323a25a478`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 4.5 MB (4515224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c263a2cef4c93a40f56d87056c5c9c7720e3c33b96e1622794bc63f8d36580a1`  
		Last Modified: Wed, 02 Dec 2026 08:25:34 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1dab36e99a0398fcfd19c1250751e948d397ec5194f98eee1bab53c71c2a2b44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2706754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15c5e7c1306c07c94e220d22c271a2896d786653d085f2799958deaff53a97db`

```dockerfile
```

-	Layers:
	-	`sha256:fde383a9e90e3d4939b6a85a03f72d69d7806a42f96d9e6503cf41c26f2d4dc0`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 2.7 MB (2687677 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0fccf1d6965f1e2b029c36f5ce320ef6bc4c3899c61d605c637857e96842747`  
		Last Modified: Wed, 02 Dec 2026 08:25:34 GMT  
		Size: 19.1 KB (19077 bytes)  
		MIME: application/vnd.in-toto+json
