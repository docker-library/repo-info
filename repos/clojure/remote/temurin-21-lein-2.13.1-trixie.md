## `clojure:temurin-21-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:7371365a2f19a8ac21327cdf0329e23af7f869441e2a461135ff9a3313c784eb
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
$ docker pull clojure@sha256:fe8cd35381ad08cdfd3f138a9a39826f7dba071d64922f06a601968ce2ae1caa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.3 MB (231271931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a497253b29d18c86fca199c39eb970edc25284ca6bcff3479c35075312db125`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:29 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:29 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:29 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:29 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:43 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:34:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:34:43 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:34:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:34:45 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:45 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:45 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de57070349eef07cc7a725a7f5f32c31c4ef3624cacbfb00fb1d3dbd3d9dfff7`  
		Last Modified: Wed, 02 Dec 2026 06:35:06 GMT  
		Size: 158.4 MB (158440948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da4299f4ac586c26ebcb25b60aeb6972982172b513988a28b16d3d460c3d54ab`  
		Last Modified: Wed, 02 Dec 2026 06:35:03 GMT  
		Size: 18.9 MB (18905580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d44347cd01f8ebbf683d911e6911f3ab0510bb0e1bdeac62828b4a1359fca93e`  
		Last Modified: Wed, 02 Dec 2026 06:35:03 GMT  
		Size: 4.5 MB (4515185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5637b9d92bf1a97a50b677dfb025b6496052d16ca72fee2ecc8469419ecf41`  
		Last Modified: Wed, 02 Dec 2026 06:35:02 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:a2e6cef82b8f320ab4069e1d7609db7a0bc0510847f3d0fcf34c250c721af194
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f4e375e6a6e3e1a7da46ac21472be7bb71b9211803e07810461ba1aa04e4695`

```dockerfile
```

-	Layers:
	-	`sha256:36bf0d70f5be38d078967592e7a3afeb7ab130f0b77ad95f4a1a80d0e02abfb1`  
		Last Modified: Wed, 02 Dec 2026 06:35:02 GMT  
		Size: 3.8 MB (3827550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:608c9e0533f57f9678a4fab9bf641995015f86fa13ac9de0d803668ad2b0268a`  
		Last Modified: Wed, 02 Dec 2026 06:35:02 GMT  
		Size: 18.3 KB (18314 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:dddd8007419f60c01d7e8a6f7d83f03603ad1f0066020c7715e43ae852d565c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.9 MB (229872978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be3f3d8141942761dc7256cf5854a45da197907a2f4c8d9886deb666e14eae84`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:57 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:57 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:57 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:14 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:14 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:16 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:16 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:16 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4df41664faf251d9d471344c18e040fbbbeeaada84cc8fc7a73ee360f3d6e0b6`  
		Last Modified: Wed, 02 Dec 2026 06:35:33 GMT  
		Size: 156.7 MB (156720668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f27020b34af0b7bbdb21a9f977c4e3862a3177cae9e61d03bced1b23fac35080`  
		Last Modified: Wed, 02 Dec 2026 06:35:36 GMT  
		Size: 18.9 MB (18866097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0609f70d859214ff68ff33042d0f6ce8ecc7f1b0aa3db49646a1cc2415dafce2`  
		Last Modified: Wed, 02 Dec 2026 06:35:35 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47c31e8a7b2b1194ccc31d0b2e3d1d55c18ad595f2fc4132f6240a6590e784e7`  
		Last Modified: Wed, 02 Dec 2026 06:35:35 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:0db0b0761964d8e4153db1cf05798d3a20d8cf14e9ca3963f773b2261e966380
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3846225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eff2578ab15f0f7879ddd5cd8bd58ee1e6773e80dfc3d19bcbb6e016e6fbf6cb`

```dockerfile
```

-	Layers:
	-	`sha256:c4e1161165d1fd0f6036c7087bbfc706ce671ba3302d4f454194afa6e9b000b6`  
		Last Modified: Wed, 02 Dec 2026 06:35:35 GMT  
		Size: 3.8 MB (3827790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:833cae5d9184d2c7b0497ce6cec1f7e0131f2883dd90dfaabcacc3217f0201a0`  
		Last Modified: Wed, 02 Dec 2026 06:35:35 GMT  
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
