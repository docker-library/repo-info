## `clojure:temurin-25-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:e5a795ca932c72154e0ec96fcfc5aab70899d76cd3ab25d49f683700b38ddcd9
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
$ docker pull clojure@sha256:ff3b4bc696cd55d76a2f0265a24bf7c109046792cde1c5d69b91ddeeed17c44c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.4 MB (165444514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a3c9d6c90dab625a3e68b581de32bb5d401709e9654e9fe4b3f870e8c1b414b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:34:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:39 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:39 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:39 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:49 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:50 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13d615503381d26c32aa1805229fecf28e3c135760e5b2a338250e9414cc821b`  
		Last Modified: Wed, 02 Dec 2026 06:36:08 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:616365d8de334e9d47650db199ef7fdd14816647d19636a950827d24a4c7bca9`  
		Last Modified: Wed, 02 Dec 2026 06:36:07 GMT  
		Size: 18.9 MB (18905184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dab16400544f42e46edb09aa64c28230ed4c736709f375a0bacae06f3601711a`  
		Last Modified: Wed, 02 Dec 2026 06:36:06 GMT  
		Size: 4.5 MB (4515171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:956408e06d3bd2da30a0dab64e1ef121dca43239cd00fd1b0e80d4d095c5ceea`  
		Last Modified: Wed, 02 Dec 2026 06:36:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:1a76ea0304776a2b3be3e153b028c2b08bf699ed09e04493b1ba3f5bc39ed39f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3812669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a84620cc1b60e53d08ffda6ad259184d1ebdefdeda240bb0a87b7b3271307289`

```dockerfile
```

-	Layers:
	-	`sha256:4df944d4ffe102498d26a43bd0f80a57eb766e04d937c5d792ab25669bdc2f0f`  
		Last Modified: Wed, 02 Dec 2026 06:36:06 GMT  
		Size: 3.8 MB (3793728 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a57ad8df12f35323811f9ce8f5e6db16e2e699ed89cd2d10fc53acfd1d540a95`  
		Last Modified: Wed, 02 Dec 2026 06:36:06 GMT  
		Size: 18.9 KB (18941 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:54bebcbb43b031c3eb546c8ca4888146ce26d3fc42904a38cc5738ba2e75efc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.7 MB (164706683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86b9edd6ff03e1e3d900542c8463b79bedf4972691c42a8a9d88c821e92ed41`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:35:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:26 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:35:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:35:26 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:46 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:36:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:36:46 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:36:48 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:36:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:48 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:48 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2863df677f1af6774009e97f04c1d3a83e9f794c557625ddc22e8064d0147a18`  
		Last Modified: Wed, 02 Dec 2026 06:37:09 GMT  
		Size: 91.6 MB (91553977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca6c08c779223fc73c16c58014d003fca909a2ec973ab26feb23d05c2de1db97`  
		Last Modified: Wed, 02 Dec 2026 06:37:07 GMT  
		Size: 18.9 MB (18866479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7403919cb1fb2617239691de89d9341afc4cfd9d7416cec888076e33334e77`  
		Last Modified: Wed, 02 Dec 2026 06:37:06 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db610b84ff893b8aecb3db810ddb7f3edb9e3abf6c2172815f28736313f19ad7`  
		Last Modified: Wed, 02 Dec 2026 06:37:06 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:abae11ef5e20b795860fc71cec199449458755a9f83eb42c3640181c6365d45f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3813075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c0b80d5635312fc9314f1d2166cac60fdf2f19c715893329344b2b03c650c6e`

```dockerfile
```

-	Layers:
	-	`sha256:c53bd399190a849f042cb8fc2618ef245195184f458093d136a7ab88322b048f`  
		Last Modified: Wed, 02 Dec 2026 06:37:06 GMT  
		Size: 3.8 MB (3793989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c7a407258844e1d0a9e2942325d8d166421cbc1f05df5b5e0f4e439d766b8ac`  
		Last Modified: Wed, 02 Dec 2026 06:37:06 GMT  
		Size: 19.1 KB (19086 bytes)  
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
