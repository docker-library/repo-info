## `clojure:temurin-11-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:47cae44114c7078641888992d89ed095a261eec141172c181f5ace2619bd1b17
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
$ docker pull clojure@sha256:5132281677c45cc7023debe345e91fcd257075240a3d309b0cc77ab4369dfa3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.9 MB (218868267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdd60c2a5a39ee441d4555d45a93619903ffd393f0935b218333f3b0fb1b89f6`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:12:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:24 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:12:24 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:12:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:41 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:13:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:13:41 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:13:42 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:13:42 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84d1cfcf805cf5b6236ffb41bf9e0fa6b479619aa6a4dfcc1396d5ad3cb95b08`  
		Last Modified: Sat, 19 Dec 2026 03:14:23 GMT  
		Size: 145.9 MB (145945788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86db1cd162fa76e27f5f19d29ce46228c6773fb70a3abe38bcb3a1195733f466`  
		Last Modified: Sat, 19 Dec 2026 03:14:21 GMT  
		Size: 18.9 MB (18903245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b78c088f4e090b3810f17495a6189f1c43585da7a0d5c0086a9c4d90783f23`  
		Last Modified: Sat, 19 Dec 2026 03:14:20 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:caa1e29f18c4a0870fb8cfb6085b876d72d7e14a3ae442e8ea4c637531a4ddb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3893801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f4a1230eb8017aee88ac09d67ffcee542c0eba25666c0cfd45531cc62962347`

```dockerfile
```

-	Layers:
	-	`sha256:62383380f5482ce97e626319cf44a234588c2518c4fb4808d2e65f9b405a8186`  
		Last Modified: Sat, 19 Dec 2026 03:14:20 GMT  
		Size: 3.9 MB (3877474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a47bf8da9c51846ee4626a09e712d1b04c1acbaf80d034857809e83fab4e6691`  
		Last Modified: Sat, 19 Dec 2026 03:14:20 GMT  
		Size: 16.3 KB (16327 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:8666c36b4c4e476c7d55ff5ec89885f704e3dff2c664a0701b8ab3a093e6b3ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.9 MB (215909884 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f57889780cea28dd7d4c5d78833bae255ad96675efd484566800ec4de090fb4e`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:20:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:20:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:20:54 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:20:54 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:20:54 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:10 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:22:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:22:10 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:22:11 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:22:11 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6cb64e9a94ad8e32470fcb9b815ffd5c952dd15e737a80583c0d2e192fa7a01`  
		Last Modified: Sat, 19 Dec 2026 03:23:00 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77a80fbd579d8a8f6e828d9e4b1d2e1d92748fede53010cb0b782b7b4115f97e`  
		Last Modified: Sat, 19 Dec 2026 03:22:57 GMT  
		Size: 18.9 MB (18862413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0915ed04f5339e21f98692813f52c3075474211474dc276a6333edb3d37ae496`  
		Last Modified: Sat, 19 Dec 2026 03:22:57 GMT  
		Size: 4.5 MB (4515169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:549ef73d9baab3629a706d42caa2af8019ae1630a68655aa01115e22eb87873c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3894811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:711b1ee7f85f42f050f003c5822d5ca378f928b56d5cdc8e6935d9bcf3354a24`

```dockerfile
```

-	Layers:
	-	`sha256:612554e5699bbbe8a7eba87c3dbf53f1c2bc610206a05bc791c0e7b829f01978`  
		Last Modified: Sat, 19 Dec 2026 03:22:57 GMT  
		Size: 3.9 MB (3878360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9468a2ee6c63cdc8c4015673f9448ca01bc28caf215903a9ae46a95659a0af28`  
		Last Modified: Sat, 19 Dec 2026 03:22:56 GMT  
		Size: 16.5 KB (16451 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:5d507f63ca4fdae6012305fcdcdf4ef0f2d9aaa3c6f84d4121ee4c708e323537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.1 MB (209102946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b5cd25809285439a6aeef01fad582dfb690e2a5f2175edec7e5c61c35b36fe2`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:08:23 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:08:23 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:11:15 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:11:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:11:15 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:11:19 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:11:19 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:756e4a0eafede0a057cbd56ef7c733c449717e9196d8447e14efe557ef48912b`  
		Last Modified: Sat, 19 Dec 2026 10:12:53 GMT  
		Size: 19.0 MB (18957950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:250fe12fb670e2c5e0664d3a0de90749bac6891c28bfa2fab1b34e1c2ebb9d32`  
		Last Modified: Sat, 19 Dec 2026 10:12:53 GMT  
		Size: 4.5 MB (4515212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:566b26daff1c51daa7e787807513a53f7d7b56f608e1894f9c9257cbdcddccae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3893151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e7ed8fe0342fef556d69591b396a9ff21222936a39e423814cf14be964658d8`

```dockerfile
```

-	Layers:
	-	`sha256:0dd8227f7087cd09684da06e5632b85204d4bab8fae576108a31b58ef4cb9ea5`  
		Last Modified: Sat, 19 Dec 2026 10:12:53 GMT  
		Size: 3.9 MB (3876777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d4b47c86564a419a1032f1e22a21de031085b614ceb8eeaf8add6b550250286`  
		Last Modified: Sat, 19 Dec 2026 10:12:52 GMT  
		Size: 16.4 KB (16374 bytes)  
		MIME: application/vnd.in-toto+json
