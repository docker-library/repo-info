## `clojure:temurin-11-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:78be8f0b66ef19b7b3a6c4749f073a28c2403d22fe88ec545d2b4ebbd632ea2b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:7d7110e1bb281d4815d73318fc850fdc50090a5bd0e15cbfce852137acbf6b86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.8 MB (218775974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68ebebc8a67701f9b257209623b5d4611b28264ec0ce0f5e888ae0edbdf3faad`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:30:47 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:47 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:47 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:47 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:30:47 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:47 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:32:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:32:03 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:32:05 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:32:05 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d370bba3c51db7dad0f12bd8f793b885c327bd730e0341f206a97549657f027`  
		Last Modified: Wed, 02 Dec 2026 06:32:25 GMT  
		Size: 145.9 MB (145945796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61236384f5ff4515d35d2e13915beb5388f79a41fd8795c92e04d42a125900fd`  
		Last Modified: Wed, 02 Dec 2026 06:32:23 GMT  
		Size: 18.9 MB (18905625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3eed94f802cefec08b2c1f66e966043b23ead465b8291893bf7e12f8bf1cf0`  
		Last Modified: Wed, 02 Dec 2026 06:32:22 GMT  
		Size: 4.5 MB (4515233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:de7620114887223751ce71127ed6b88940b32a94e6916eeb84af79d797944798
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3861543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d6dd658eb9b3ca4de976889184da0762edda46a329b5180be1b5aeda72d38c7`

```dockerfile
```

-	Layers:
	-	`sha256:77f397ff92dd1bdda76ab8d60322568b17e7fcee3d401458462fc62e06114ef5`  
		Last Modified: Wed, 02 Dec 2026 06:32:22 GMT  
		Size: 3.8 MB (3845214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8353fb51a348b4ed2de7b739b3b8fa46f9006424ef49270decf039a8140daa2e`  
		Last Modified: Wed, 02 Dec 2026 06:32:22 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c2eb5e7f6b91b03e438c929c4dc4ebceca4ba22490c6e554327c15bfcf91d523
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.8 MB (215815473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50e1033e6e1fd6cf77e2d4fc4d2a6cc2478aa4a7ecc96c023b71cbf1e9e88968`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:31:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:07 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:07 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:31:07 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:31:07 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:25 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:32:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:32:25 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:32:27 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:32:27 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3816121e8b445089d20c9310a4cde0c6f0ce5e1776576cc7aa42cd6e918c1235`  
		Last Modified: Wed, 02 Dec 2026 06:32:48 GMT  
		Size: 142.7 MB (142664256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaa961bca1fd1285de01d121843f3bc643ba8214cadbc3bb275605acb4cfcb09`  
		Last Modified: Wed, 02 Dec 2026 06:32:45 GMT  
		Size: 18.9 MB (18865919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a8f37c41b4b5740bad30480a67bca9549ddf11402c28ff3d7e3a9bd41b48958`  
		Last Modified: Wed, 02 Dec 2026 06:32:45 GMT  
		Size: 4.5 MB (4515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:25af1aa28b90f6617dee846fa0bcbdd45b479705f29ff7d1707817d5ababfcc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3862523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5927f988b8e52071bf3f45c4090babc04de82b89ad12b1ec3b381cb5947c0498`

```dockerfile
```

-	Layers:
	-	`sha256:18426295037be40a1af86b8a1e071dfd2d76046eca1c0907f47d84e374300f30`  
		Last Modified: Wed, 02 Dec 2026 06:32:45 GMT  
		Size: 3.8 MB (3846072 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14633a74908c5cdbb27bdecec6e418e4fa3781b26440c7617233e5fc06b49e74`  
		Last Modified: Wed, 02 Dec 2026 06:32:45 GMT  
		Size: 16.5 KB (16451 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:bfa4b682205d3c3c97cb1f3e486725b883f861a7f858c15d26a7a94926b2fde8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.0 MB (209012104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3230a65ea87ceba533798ebab269de1ee3791f53cb30cf3758cc525fa2094e03`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:57:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:57:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:57:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:57:18 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:57:18 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:57:18 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:59:58 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:59:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:59:58 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:00:02 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:00:02 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82844c8b61c7b59de1c2c65cff7e9b55eb3a4784b0719d75c60fed14ba55260`  
		Last Modified: Wed, 02 Dec 2026 08:00:40 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873672ffa5bc85e6b0bc87044b833523f97f9ef688d78f5324087da259c065b2`  
		Last Modified: Wed, 02 Dec 2026 08:00:38 GMT  
		Size: 19.0 MB (18950276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6877f2b5d8e1e7001dc5c8cfa19e59ad92062a243a402d3121c0c30e1689bf8b`  
		Last Modified: Wed, 02 Dec 2026 08:00:37 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:95ad05d4dfa5907776ae1b0f0ebd6a5e74342141b18654b901eb205d82a77116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3860722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b912c463e8ed1d9966b9e7d6546be3a7e5e597609e8abbc8cc12e6b5c86a71`

```dockerfile
```

-	Layers:
	-	`sha256:7f8207f13ba4bca49ca0500ed615e8cf3b29260f926014ee62307cea5c21e4bd`  
		Last Modified: Wed, 02 Dec 2026 08:00:37 GMT  
		Size: 3.8 MB (3844349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:656ea1024e6c106b24c8f8769a5aacee79debfc067ef38c42f1cae3baebee724`  
		Last Modified: Wed, 02 Dec 2026 08:00:36 GMT  
		Size: 16.4 KB (16373 bytes)  
		MIME: application/vnd.in-toto+json
