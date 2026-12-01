## `clojure:temurin-21-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:976d2606ce6795d3058a120445134098c83843d7adf7a81c769fe91258b63ff8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:7b74d6301d940f1abfc0e19e215a6c7f1f4a540b142ad9add481e418f5d15670
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.3 MB (231271491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2912f865b5f17ca51496cd5d215567b62e667b9f6d32c6dd778a852ee0afad8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:14:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:14:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:14:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:14:03 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:14:03 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:14:03 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:15:26 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:15:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:15:26 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:15:28 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:15:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:15:28 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:15:28 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e020e8be047350558d24c965885460d52e330cd5eb55b84af63d660adedf6b8`  
		Last Modified: Mon, 30 Nov 2026 20:15:40 GMT  
		Size: 158.4 MB (158440885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:023dfc07e7c28509d1927faf5fd97a76ef7f998ba4e4e0d221a3d28ac4441e04`  
		Last Modified: Mon, 30 Nov 2026 20:15:47 GMT  
		Size: 18.9 MB (18905176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa3a69c0e5bec86477f5c6a14f97145b5ddc65a46e1dfbd3fb343e7adc2d71fb`  
		Last Modified: Mon, 30 Nov 2026 20:15:47 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93e200a080b109a130ca9d63960b36269693600927d2a80047755156fa453bf2`  
		Last Modified: Mon, 30 Nov 2026 20:15:47 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:3d1616998554ae5db4758ca0f80222fcd1bd6a0f36c294cf08ce0b26fe143f4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e53f520b75023e9f1bfa6015d54b39418002acd1525eef1fc107154e76747a68`

```dockerfile
```

-	Layers:
	-	`sha256:a53b087c07e94f84e0a98383d1463066cc8dd4b5da181e54c917e29a90b35e28`  
		Last Modified: Mon, 30 Nov 2026 20:15:47 GMT  
		Size: 3.8 MB (3827550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a6dc8f9807a6d78382ecc7ec2306534dd7e3131a6f24fa01a924d5aa58dc98a8`  
		Last Modified: Mon, 30 Nov 2026 20:15:47 GMT  
		Size: 18.3 KB (18313 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:f512c0a35b31f3cbc86f1a08f7eef4fdcb351dc47578f8bec138fc9d39683570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.9 MB (229872756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b6c75fe89b1c01f20977e08259db2ac970a4996c399ca8593ea1320e087e2f4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:07:56 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:07:56 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:07:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:07:56 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:07:56 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:07:56 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:09:21 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:09:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:09:21 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:09:23 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:09:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:09:23 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:09:23 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0c2ee1d29bdd5f08da5dbc9cdf58785907c368450646653a27ca3c894e8074e`  
		Last Modified: Mon, 30 Nov 2026 20:09:46 GMT  
		Size: 156.7 MB (156720666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f720af8d1e174377fd8d24dccea95f8911fdbb0ea289e8bbaa0751493aa609e0`  
		Last Modified: Mon, 30 Nov 2026 20:09:42 GMT  
		Size: 18.9 MB (18865871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1e45077b52b9cc6bf0ca9c31b4265d7fa1adc6c773601e47faef8f1980d1e3`  
		Last Modified: Mon, 30 Nov 2026 20:09:42 GMT  
		Size: 4.5 MB (4515205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ef90705671a27d63a8366c47c7ac5fb4bc2ad59b2732846c9ab28691eb3634e`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:0a763dcfcbe2e3df3520778d48e2111f1fb254e27ff9b2088152648fe094e8df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3846225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc28a70fcd71c672540e8e9a75d2ccc2875388e294ba7ff1a0ebc4c1bb8df3cf`

```dockerfile
```

-	Layers:
	-	`sha256:2bc1b7921f4970920b79f7286d8e8e3803edcf14a912fe8bdc1054174723086f`  
		Last Modified: Mon, 30 Nov 2026 20:09:42 GMT  
		Size: 3.8 MB (3827790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25bbe8e9f76c0613108aa59678f23a2245a1509825b177c4a8cb739503305f31`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 18.4 KB (18435 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:9d71e93f23e5c86445ebdfe22195519a33b5591a3fc6dab8c930a4d8c3676161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.3 MB (234293661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6887aaca468364efc28d82e64c1f45c17a08263102ea4d4301833f90346008b2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:56:24 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:00:19 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:00:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:00:19 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:00:25 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:00:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:00:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:00:26 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70e6c82141df2f9b7d704116c6f65ee57b270f83b5203e0bbc15557beb7130fd`  
		Last Modified: Mon, 30 Nov 2026 23:01:22 GMT  
		Size: 19.0 MB (18951200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df6bba2835400cae1d7caea678b9a65b6cee5c70b580e40a93b6d27cc1dcab4`  
		Last Modified: Mon, 30 Nov 2026 23:01:22 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99b66052ce6ae8e7e80924cf5846f55686e224255a3bcebd0599664d35af940`  
		Last Modified: Mon, 30 Nov 2026 23:01:21 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ae14114b2d5cfa60fccadfabcd0ef8e1ee7e8bbc36023956da13d01a246e024a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b963061bcaea40b27044a96c29f2bc55c899e1062782e0855372410c218dffb6`

```dockerfile
```

-	Layers:
	-	`sha256:1b563b34d820e06a4efbfcd151e46a5d8a5d4eb8dd743427eb9fd8643ed27494`  
		Last Modified: Mon, 30 Nov 2026 23:01:22 GMT  
		Size: 3.8 MB (3827300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ca0c2e2c4735b933e38bbcc7740eb05ff777054eb4c97f71715c1dcd5da741c`  
		Last Modified: Mon, 30 Nov 2026 23:01:21 GMT  
		Size: 18.4 KB (18358 bytes)  
		MIME: application/vnd.in-toto+json
