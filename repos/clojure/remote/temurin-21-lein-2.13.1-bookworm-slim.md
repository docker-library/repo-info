## `clojure:temurin-21-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:d0bd5bbb138c86c9a693e59620f00479acd435411eadba3f61afa1eb686a8b59
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:68089804f1a5e1a2b4b22326fb67e82f15a39a74bf65dc609e31fecd07f482d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.3 MB (209290522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eeba7ce7b1e1edc7b145d0b349eeb403704fd1b2688afcee7616ffd04bfc3d4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:33:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:03 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:03 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:04 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:12 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:34:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:34:12 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:34:14 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:34:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:14 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:14 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43d92981ba01189c720a16fc3a00e13ea434e1b17fbe85d7ac9049e4ec02f04f`  
		Last Modified: Wed, 02 Dec 2026 06:34:34 GMT  
		Size: 158.4 MB (158440933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5471a1a4c7fb8d0fbe5b0429db303307e4b2a2ca4a53cdc6ec1ee9613ad499`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 18.1 MB (18085510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b14ac4b095906726a1055427b78a7a5bb48af4fe82999b82b05f756ff653597`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 4.5 MB (4515192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d15415d96811bbb37d4810dddd3e056ad7a8c8676bf70e7ac0d78c2c192f2d`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:991e8e31c5d0447eb26f8f1055c9b659840154a14a75643342a7230484585b52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2756544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0aab68229d228f858531a5bb3c2ce726e9440e8ec4ad436e390ed82aa55eaee9`

```dockerfile
```

-	Layers:
	-	`sha256:3d1241af6e72fd4d04c975258028e2b9eef9da22d94eda9e7c3a277b6558e75e`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 2.7 MB (2738175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51a21cd896f95295ad143725648e83517c6371698f572e5928b35a7d32c39b29`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 18.4 KB (18369 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:77fb60990e3ed34e25f2a98920e5b77230dbf38a9c8d7a2fd5e4dff714420af0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.3 MB (207296729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68025af0393fec9a08b3108cd4f06ce4ee3b6fcb8c7b35c4635b5dbb945cc335`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:33:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:41 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:41 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:41 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:41 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:52 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:34:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:34:52 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:34:54 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:34:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:54 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:54 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7fe9df45c153a62100a4d7b52fc5ae56c55e9fe1feb1a5829df119a2e775cd`  
		Last Modified: Wed, 02 Dec 2026 06:35:17 GMT  
		Size: 156.7 MB (156720657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78cb9a430da2a2c848f7c1de754b3309a04331eba83c79afeeecf7b7710cbe4a`  
		Last Modified: Wed, 02 Dec 2026 06:35:14 GMT  
		Size: 17.9 MB (17915611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1359dabee8b7b44151f2d4420fa966a0405a5b9283c2552ad5a1b8fab803e95`  
		Last Modified: Wed, 02 Dec 2026 06:35:13 GMT  
		Size: 4.5 MB (4515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d76eca7b91b74835830d770438c3d7a83a29c2127fb7969d8786748097dabe5`  
		Last Modified: Wed, 02 Dec 2026 06:35:13 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5cdc10f7b42967c22b84238533c1ff37fc240399bc4833f5561c9dbedec92dc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2756280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28240c56e791ffd02b266ffbe33265bf316f94e6ea6b44d38bd5f95ae3826e08`

```dockerfile
```

-	Layers:
	-	`sha256:0b7d1647a7aefa9255f6f9d780ed4769479551625533c9faf14bc04cd1124146`  
		Last Modified: Wed, 02 Dec 2026 06:35:13 GMT  
		Size: 2.7 MB (2737790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83b7a266f370cc6adde7bc20ad018cdc18474c36ff49773073a21d6f098331d0`  
		Last Modified: Wed, 02 Dec 2026 06:35:13 GMT  
		Size: 18.5 KB (18490 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:161a5232996b63a277609a86b03f284c2afb3a6f73a3e237489feca4fe721187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.5 MB (212485059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aae327d5641ec35af7a7a20a730ed1c439f62a3decebc3e1515fa507a33ea021`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:47:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:47:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:47:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:47:01 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:47:01 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:47:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 22:49:23 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 22:49:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 22:49:23 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 22:49:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 22:49:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 22:49:27 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 22:49:27 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0eceb121731e51f92a26c4612289c4659679c177fcfb6f9abf5d28637835ee`  
		Last Modified: Mon, 30 Nov 2026 22:50:10 GMT  
		Size: 157.6 MB (157596500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905ae613632857956373bd8422e39629f1be86de8941e9fbf3d7e253a7218173`  
		Last Modified: Mon, 30 Nov 2026 22:50:07 GMT  
		Size: 18.3 MB (18278907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d41bd5c48ef9edb5dde0f3eafe0ac126b19b456755c7c010d498739d7f7782d`  
		Last Modified: Mon, 30 Nov 2026 22:50:07 GMT  
		Size: 4.5 MB (4515219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a576efe6cf797f1852e77fe7a9d8b9ba0e43ea67a35caff5a6580cf7ca9b5d3`  
		Last Modified: Mon, 30 Nov 2026 22:50:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:47e2e4332054b131252f74405bd83cc56e03321a55e96c6b15128a20bb28add9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2757175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0930fe872bd6876d25ee1d7a4615f830743fa05d4793b18d2f9770edd3eae876`

```dockerfile
```

-	Layers:
	-	`sha256:2e50ff55387fe998a8e2911f4e02722ecf783b6dc1b3d2aa38b3a98bdb271a12`  
		Last Modified: Mon, 30 Nov 2026 22:50:06 GMT  
		Size: 2.7 MB (2738762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e4542e37cca43ce5267fc4b442997995fa4de3021c025ba24c81f904c380054`  
		Last Modified: Mon, 30 Nov 2026 22:50:06 GMT  
		Size: 18.4 KB (18413 bytes)  
		MIME: application/vnd.in-toto+json
