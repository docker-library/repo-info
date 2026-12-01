## `clojure:temurin-21-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:f9ca33c887b84e3b2d8df1ae9eedf00c694219016b0f013f749e934027bb587a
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
$ docker pull clojure@sha256:4cbec523e4b1de8f4992a9df5b579a89fef472e4e21fe5e5033aeaf48d3f6813
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.3 MB (209290691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ab635bcd62b1a6c1702f9269f5a90600bb424e3a0fac533840b6ecefc5df96c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:13:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:13:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:13:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:13:45 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:13:45 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:13:45 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:14:55 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:14:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:14:55 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:14:57 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:14:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:14:57 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:14:57 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:472a9e221a88aff292ebd628962cb147f169d91042f2593547494b83a3f356be`  
		Last Modified: Mon, 30 Nov 2026 20:15:16 GMT  
		Size: 158.4 MB (158440948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc0f1dc270c549bb6e861f0e7b97fd000d59645e8c8b06d7c445e9c581ff1f62`  
		Last Modified: Mon, 30 Nov 2026 20:15:13 GMT  
		Size: 18.1 MB (18085636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f9c3e78949fe7dca0384fe6c0bfdae3e954b55f4e39f8a149b4d7caf483969`  
		Last Modified: Mon, 30 Nov 2026 20:15:13 GMT  
		Size: 4.5 MB (4515218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97bff59f126b9d282ef3eb7fc721afca30f87d680e39e70f84afa611d28aab62`  
		Last Modified: Mon, 30 Nov 2026 20:15:12 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bcc759f6126d6634c1e8d670ceda616832a645975ec2da84e3924fbf1d2df431
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2756544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd66ba4be751ffbff16f150c22b38d24dedf71bfd20f71b4f49a5a79f257ca6`

```dockerfile
```

-	Layers:
	-	`sha256:afb3509d160e801ebd34229e80e5a317e5171992500577eb4a5cccb1afb9a3af`  
		Last Modified: Mon, 30 Nov 2026 20:15:12 GMT  
		Size: 2.7 MB (2738175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e4d60d810e5985594bae98d56265ae4734e9aa761f38c57c276abbc5c96418a`  
		Last Modified: Mon, 30 Nov 2026 20:15:12 GMT  
		Size: 18.4 KB (18369 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:dcb7255da610a7128600d120142850143d612cb30f23b1dc557bd631b7974a54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.3 MB (207296816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bdfb1947057b1e07a796dd23c8d5b990ad619180e9b7a72c80ab0f4964b33d3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:07:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:07:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:07:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:07:48 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:07:48 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:07:48 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:09:05 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:09:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:09:05 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:09:06 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:09:06 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:09:06 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:09:06 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6402d559b9ef66f32b3012024f117674b18d564152e3cacb7a3b92b1b9cfece`  
		Last Modified: Mon, 30 Nov 2026 20:09:28 GMT  
		Size: 156.7 MB (156720641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d45588669e8ee85c6d58a769075d2aa9488d0b415cdadcd3d72fdf59ff85cca4`  
		Last Modified: Mon, 30 Nov 2026 20:09:25 GMT  
		Size: 17.9 MB (17915754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8752560a58113564482e0fa8d755954a76b17fa56e28b29cef06ee0d479d8ac8`  
		Last Modified: Mon, 30 Nov 2026 20:09:24 GMT  
		Size: 4.5 MB (4515186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ba6f8ef1791cb94591e088f3554699ba302e1c1ec3c3ffc769dd79164c28f2`  
		Last Modified: Mon, 30 Nov 2026 20:09:24 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3053166d40fb8746413b29c3ee2641d2f4a62c75e755c4fc40300f382236d40a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2756280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf2bbb8e39240a424eab0d72afcc7e00399ebf15a23522e3b5e174d48b81cf85`

```dockerfile
```

-	Layers:
	-	`sha256:2aa6050d5ac182d0188f9f14a3207ea9055df86f9a587f3ae434075b3869fed4`  
		Last Modified: Mon, 30 Nov 2026 20:09:24 GMT  
		Size: 2.7 MB (2737790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f61c74f6126e5847d6deb47325e04fe601d2a7001a84659ca6cf60daa215dc91`  
		Last Modified: Mon, 30 Nov 2026 20:09:24 GMT  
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
