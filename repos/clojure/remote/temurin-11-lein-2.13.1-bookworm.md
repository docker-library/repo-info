## `clojure:temurin-11-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:62f967c59cb7a9f7623929053dd81da53b95dcd3d3c328c658f9304dbbb9240f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:43a4bfba5ebd65f431ad5e599a56997f2e4a1010b3b0a34f7f48817222d00bd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219130852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8250b8f82d2aab933ea53128df670c42446fedfc1e94445053bc6312fe69375`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:28 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:30:28 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:29 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:40 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:31:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:31:40 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:31:42 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:31:42 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdda146eb1c611bcd5ea582150d5fcc335c043ccfda844e47614540ef4d0abe1`  
		Last Modified: Wed, 02 Dec 2026 06:32:04 GMT  
		Size: 145.9 MB (145945766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06e07de1ab4441e03eea0aacfdf007e40734e6befa089c4940b5b384f4d43e09`  
		Last Modified: Wed, 02 Dec 2026 06:32:01 GMT  
		Size: 20.1 MB (20143441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8024b6ef646716d314f6c39a7096c4e01fe63347bb42348530c72b0b56177e1d`  
		Last Modified: Wed, 02 Dec 2026 06:32:01 GMT  
		Size: 4.5 MB (4515234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:63d2039b1c95313650add06641e25302beaa88b41123be5dd1bc630e5105bb2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2be7e93d7d63bb0a3b21abfd3eba16ccb18cdc56e856072271540614e31620d2`

```dockerfile
```

-	Layers:
	-	`sha256:77ffcdf64a0740137e1d0d24948a84260444ab8f74331cfe92a0d87853fd3491`  
		Last Modified: Wed, 02 Dec 2026 06:32:01 GMT  
		Size: 4.3 MB (4307520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f09a457439e64cd7a74d0b395ad1512de2769eae631be252f7f35f0ed9856d6`  
		Last Modified: Wed, 02 Dec 2026 06:32:00 GMT  
		Size: 16.3 KB (16343 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2da6ea415e25027b529b8e8e027f0dc6dc9ed69eed72fd8be178caeb3d41120a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.6 MB (215567837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c956813e692e32325988b8ecca844070b7e8ebf60ccd47fe39e12750229928e`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:46 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:30:46 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:46 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:56 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:31:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:31:56 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:31:58 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:31:58 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:175554ab37a60a971c0d4c33ee8525cbea309b8b8ff55425fc704370afc44b7e`  
		Last Modified: Wed, 02 Dec 2026 06:32:19 GMT  
		Size: 142.7 MB (142664274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd85f764bb0ad3525b24d70a6151da8a76f91ba493dd8a8ea6305c5364c2bb71`  
		Last Modified: Wed, 02 Dec 2026 06:32:16 GMT  
		Size: 20.0 MB (19976044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6a0d02b2767108d98ab418041fda7aa3433a5b1d20b90c4281623142aa8162`  
		Last Modified: Wed, 02 Dec 2026 06:32:16 GMT  
		Size: 4.5 MB (4515226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:9b954479a911b38650efe97836f881f1387b9afe4ba3d715c8b477bd77fc6b01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4324218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e6dac19d57dd78f92a073cf88e6780fba0bd1cef760bd6f92e370de94589aed`

```dockerfile
```

-	Layers:
	-	`sha256:02825e87172806a4ccea29d4fb63a74f7c788f5f74b8bf30b4adb7ea04d745c2`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 4.3 MB (4307753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f9f3fdce7f92a5cea38e658f6bbd295f3055560a73e45c84af5fc06e94d0978`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 16.5 KB (16465 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:2148f05ddb08ae26510630461276e4a3066a9e56871ef097f5ae778b095e0b16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209556499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a050390180ede0ee8ecb6e72dc62e3ff556ac98c73a1ece09fbff70af0bc33c3`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:30 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:53:30 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:53:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:56:02 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:56:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:56:02 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:56:06 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:56:06 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a2f3a8045e4539a19bb1fd29b190ebdc41ff23674a7ac0d6a1b0bc4fa786f53`  
		Last Modified: Wed, 02 Dec 2026 07:56:45 GMT  
		Size: 132.3 MB (132316701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e8622cc535c00325eae48ca55b7f65b4f32fcaea68bfef0e09298a39743fcce`  
		Last Modified: Wed, 02 Dec 2026 07:56:42 GMT  
		Size: 20.4 MB (20356049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d325740b9270c464ef9c62a2d88a1e9c47bc4bab60b353f387385add1045a9`  
		Last Modified: Wed, 02 Dec 2026 07:56:41 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:43e478cdb82212ab6c52a9d1606931e500c8be821991164a7bfb9fc09e4f3211
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e9336573793e65e32f099471891f49210872477867adb08c2eddee51ad0ed9`

```dockerfile
```

-	Layers:
	-	`sha256:b1f07c5a50775a71a22baac76c8d27ef77839198fc15382322cb625225886eb5`  
		Last Modified: Wed, 02 Dec 2026 07:56:41 GMT  
		Size: 4.3 MB (4307520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e627708456b71af7372a7ee16fee4f86afcb96197cf6c811da42190aa5d031`  
		Last Modified: Wed, 02 Dec 2026 07:56:40 GMT  
		Size: 16.4 KB (16388 bytes)  
		MIME: application/vnd.in-toto+json
