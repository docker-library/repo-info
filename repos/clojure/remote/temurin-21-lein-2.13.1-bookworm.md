## `clojure:temurin-21-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:c436417d25d46c91aa795bb0307f41f4a4d6c0af489da4f2690513d38a2d7d6d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:af0ddc3844bb15f96f2523ca7cf7255329ac25f7660b0f7558901f429b3cc8ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.6 MB (231626469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c982e50b5cab6917797c814ec9e65283a3d3a2ccbc53a912fdf5356b7b26b3e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:13:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:13:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:13:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:13:33 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:13:33 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:13:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:14:50 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:14:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:14:50 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:14:52 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:14:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:14:52 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:14:52 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d535cebdd01995554b4ab3bfa95de634b9fb556668d1469cfc55740f451014aa`  
		Last Modified: Mon, 30 Nov 2026 20:15:13 GMT  
		Size: 158.4 MB (158440914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b3c3d8d2cd7f9e50db6798de9392b7dbd281ec1cff97c82e3b2d0d826bbc3db`  
		Last Modified: Mon, 30 Nov 2026 20:15:10 GMT  
		Size: 20.1 MB (20143050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62e22af19d8ed5524764f6fcace74f9f6086f05669f4f5a7c5b1b5c8eea408a0`  
		Last Modified: Mon, 30 Nov 2026 20:15:10 GMT  
		Size: 4.5 MB (4515200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:725e0801996167e67776a187322351205f0257141908de7a35a707b488cb91ac`  
		Last Modified: Mon, 30 Nov 2026 20:15:10 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a2db4aa71faeab6b4ce21895196e13c4814cd3b86bc26d1b99c8790236c6436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4309490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9551c246accfa1b3e339eee103c64c6da80a4a84845804dd222ffd9222944bd`

```dockerfile
```

-	Layers:
	-	`sha256:002be2f231e1e11c59fdcda27eba43bde11b84ea683d7c16a40a7a002f4002f3`  
		Last Modified: Mon, 30 Nov 2026 20:15:10 GMT  
		Size: 4.3 MB (4290506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec85fecb35161318342a3e5b44e4633421e25a11100c9f86355b7b1aafdce64f`  
		Last Modified: Mon, 30 Nov 2026 20:15:10 GMT  
		Size: 19.0 KB (18984 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:cef8df0d12e89a7e7eb6e7436d851ddbb71394084a9ebdca79c441947038d83a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 MB (229625190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9cb7deb1e39cc354347ddee6d81f851c6ab4ed4354e6d9c01b672243bdec029`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:07:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:07:38 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:07:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:07:38 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:07:38 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:07:38 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:08:55 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:08:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:08:55 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:08:57 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:08:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:08:57 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:08:57 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49138494cb9f522abfa73de144f4a80ba81318802a2a5e7ac05a80b8a4b8a4ea`  
		Last Modified: Mon, 30 Nov 2026 20:09:20 GMT  
		Size: 156.7 MB (156720641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e454ecdcf443ed6c4f2d8d414d88ca99943dcff57c65cf41b4e7c05410e6acb4`  
		Last Modified: Mon, 30 Nov 2026 20:09:17 GMT  
		Size: 20.0 MB (19976138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce8dc3d280fdf453da1c74dcb75931f7372fd30b76e68a607e162135a3b23dde`  
		Last Modified: Mon, 30 Nov 2026 20:09:16 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1a0b01e249d2b274d39c406ab4fec1f08f07ca9f5e147a69945efe473254c3a`  
		Last Modified: Mon, 30 Nov 2026 20:09:16 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:ad8ef561110e02d9caa71f9574babedb869d2124e8dd88f36b1c88706ad36d55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4309274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:880491dd23326a1b95a44a622a7c92818c8d186712d20f87fcc83a0a1d6c8a64`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b92195b609dfe90750f183384762820f854d13f27d425d838731aefc4eeda`  
		Last Modified: Mon, 30 Nov 2026 20:09:16 GMT  
		Size: 4.3 MB (4290145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b68c6e4615f9f4dac59267f7d3b6b308c10b9e90d54134fe8fa1fed0885942c8`  
		Last Modified: Mon, 30 Nov 2026 20:09:16 GMT  
		Size: 19.1 KB (19129 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:7394c356a6b7730bf2506f3af75ac2dcfe024a74a62738f51a198a5feaea03c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.8 MB (234837321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af24439a550db73bc231d82dea6a78c122ca7358d91d13e739b6e7c0905605a1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:43:22 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 22:46:00 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 22:46:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 22:46:00 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 22:46:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 22:46:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 22:46:04 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 22:46:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d807a1194174df858fca488fc6ec8c0d8018996e6dddb7ba12779f215fa1660`  
		Last Modified: Mon, 30 Nov 2026 22:46:44 GMT  
		Size: 20.4 MB (20356174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57b78a793a627ce4a5cecc55c283a7801ac2a9c5c0f30401979d6fe15a73b7e3`  
		Last Modified: Mon, 30 Nov 2026 22:46:43 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f29ba3a5edecde5084321d6214578de46de8fa485273970469e3e69f59765a`  
		Last Modified: Mon, 30 Nov 2026 22:46:43 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f0e863abf64a108364eabdb0b5b20fc92bdbd2e58b7d5cdb5cc1af6ee42b4e15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4310173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6703f57e30abea2ffa6dcd020b80d6b891df48a65b48ec8f82806a34ecc05d9d`

```dockerfile
```

-	Layers:
	-	`sha256:f3eb32bd78eceb9bee60c1f4e167593430d21315f28d5c50dacd94ddcf53b7a3`  
		Last Modified: Mon, 30 Nov 2026 22:46:43 GMT  
		Size: 4.3 MB (4291133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff2cae5f5bc7edcf17bb32400cced2b66c8aea652c2b9ab603bf1afc9311abb0`  
		Last Modified: Mon, 30 Nov 2026 22:46:42 GMT  
		Size: 19.0 KB (19040 bytes)  
		MIME: application/vnd.in-toto+json
