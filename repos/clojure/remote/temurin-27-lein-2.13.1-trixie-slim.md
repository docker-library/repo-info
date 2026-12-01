## `clojure:temurin-27-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:03d357b37ea5f985e9215ec81b4979c338d226b5dca5ba013c30f46eb6961314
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
$ docker pull clojure@sha256:9cf105bc13aa5489a802dcd1aac604cfee24b83d11a5b662f05670853d209809
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144760589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c71cbf83b473806079c4d7f8f29e9fa77138323dde1b396c741538fe454c363`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:15:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:40 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:40 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:15:40 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:15:40 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:17:01 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:17:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:17:01 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:17:02 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:17:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:17:02 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:17:02 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab156309c3e92f06121df84e036e49b4a83ebf43dcc230940d12587f362dc14f`  
		Last Modified: Mon, 30 Nov 2026 20:17:21 GMT  
		Size: 93.6 MB (93649634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81d6b78db53c0cfc3dce6e7f2719fd15e3b523e3e36d639b870521c66745486c`  
		Last Modified: Mon, 30 Nov 2026 20:17:19 GMT  
		Size: 16.8 MB (16752639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b4610e9d804ad0a89f026b332495514308565abc28652da97af525aac92b46`  
		Last Modified: Mon, 30 Nov 2026 20:17:18 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d23bf744087a9594a77fe2ad07eb073626bfe8bbf5adcf93e1343cdcf0b378`  
		Last Modified: Mon, 30 Nov 2026 20:17:18 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6f8a820946ec28de71acf5e80fe1ace75efdb25042010053c9290682f114a814
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2353770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40e9266b6da54362be3de8b0a03ec4d15bee861b9776ce87ec026417b9104a3b`

```dockerfile
```

-	Layers:
	-	`sha256:f4feb362f3c2a618a69c46ceab3378359768e566ce94fab5fa304bbd235dd433`  
		Last Modified: Mon, 30 Nov 2026 20:17:18 GMT  
		Size: 2.3 MB (2335428 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e1b615e176f960d5cd7a580ca6d7fb687679be9802e99cd15e1f3fb4e9a2d4`  
		Last Modified: Mon, 30 Nov 2026 20:17:18 GMT  
		Size: 18.3 KB (18342 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:8ce19eb05b2aa10eb51e1feeae9c7e9082e08af6259d1d6294596af2b5900a3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144095208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a62715ce8aca2405a2a0410a35b5037267b37e93ec0e20bafe14700031feae8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:21:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:39 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:21:39 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:21:39 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:23:02 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:23:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:23:02 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:23:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:23:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:23:04 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:23:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e707b7271db4610973a90ce578f39df07cd5245c385d9054e7d5ad9dce4cc7b`  
		Last Modified: Mon, 30 Nov 2026 20:23:24 GMT  
		Size: 92.7 MB (92662935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2053415270b521cdf7f3697dde677a855b1350fc1fb359306dafb2707aa1f14b`  
		Last Modified: Mon, 30 Nov 2026 20:23:22 GMT  
		Size: 16.7 MB (16718130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c0611265efe9a49eafaeeaa5f98d6dd009b80b8022aa60a212769ba65e76e30`  
		Last Modified: Mon, 30 Nov 2026 20:23:21 GMT  
		Size: 4.5 MB (4515181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f5610090b4e54b8cbef9840cf57423d9d26a9e0192c2d8a3126b137e24db0d`  
		Last Modified: Mon, 30 Nov 2026 20:23:21 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bdf77b3f810389c14ed4fa39402deb729fc633b43196d4d2b4c4711d0b9cf08c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2353498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73bf4c47be556edfd8523248c703eed04ad623ba44b8292547a82fd72afb602e`

```dockerfile
```

-	Layers:
	-	`sha256:7b865ab0b454e73641476c8950e8321da170bba54d2c5f7fb9f3ef236ffb9955`  
		Last Modified: Mon, 30 Nov 2026 20:23:21 GMT  
		Size: 2.3 MB (2335035 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da7db47fcaf49eb1db482aa763421d163fb5e07e590e5c59cec00ed660e01686`  
		Last Modified: Mon, 30 Nov 2026 20:23:21 GMT  
		Size: 18.5 KB (18463 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:1bdbefe436bfa94c74f8ec550e21fd574032d939b118e64774866c48ac8ebe6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146880862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bef6ccaa8b9279034a1d7b45dca5c4fdd9423c3690e3f79ea8a87bd9dd66d0e1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:35:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:35:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:35:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:35:06 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:35:06 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:35:06 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:37:45 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:37:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:37:45 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:37:49 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:37:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:37:50 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:37:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4eeb4d5ba4fcd11281129df60326fc55fc21b6942a21ce86a014ccf122bf19`  
		Last Modified: Mon, 30 Nov 2026 23:38:26 GMT  
		Size: 91.9 MB (91933300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64de60c1ca88bd69339388c4f8d48653d564a63c42468120aefd1cb2fc0f86bc`  
		Last Modified: Mon, 30 Nov 2026 23:38:24 GMT  
		Size: 16.8 MB (16778758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1afe6bad9e7020de4686ff0bf96bd7c9520a299d7a3d800a40e8ec65c8c90a4f`  
		Last Modified: Mon, 30 Nov 2026 23:38:24 GMT  
		Size: 4.5 MB (4515236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2fe8a7f88fe2ac67e76b29b6ae34d5bf20b2832ce3ff4e611da430b26160819`  
		Last Modified: Mon, 30 Nov 2026 23:38:23 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:481f0bef5007d3908410ccf1b203f6f0feb9d8a509654f4ade8d070ec3fc625a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2336869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e38af6afb97ac6467378b1879f8ce1584252a6894779c51612f04df6942d8aea`

```dockerfile
```

-	Layers:
	-	`sha256:77438972fa9bc9b06e630e7e9dbf2675b0dd82c49f1e143cfa1ea1e4ba67dc1d`  
		Last Modified: Mon, 30 Nov 2026 23:38:23 GMT  
		Size: 2.3 MB (2318483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43989411a5ffcee2cd74c4b233278b2d68f70461f2c89525ab08a868f41c3ae4`  
		Last Modified: Mon, 30 Nov 2026 23:38:23 GMT  
		Size: 18.4 KB (18386 bytes)  
		MIME: application/vnd.in-toto+json
