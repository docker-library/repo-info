## `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:9198451d7705aa37f43e6f722cbf2c2b0634d43b632292ae21d8fa946e7a819e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:983a6cc63a35a1f0e7ce7413e9cfb499e9482f945ca23709c79947b6f193c295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.7 MB (181741574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4423206bf5ffc64eeae2eb2b79d421f4977e57321b9b232648732f69334694a4`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:08 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:08 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:22 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c3b0284c5b2d39ad476b109b1358ffbc49d268fb0d864425254aea8c8de698b`  
		Last Modified: Wed, 02 Dec 2026 06:30:41 GMT  
		Size: 55.2 MB (55210220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77f4efa03b6b794d17f896a48ef9a60eaaba6fc597a0e8f3bd9f7454b655ff03`  
		Last Modified: Wed, 02 Dec 2026 06:30:42 GMT  
		Size: 78.0 MB (78004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e877bd436d311bfc787dc10ffbea67d8892bf849af08672a42c653bf6d31973c`  
		Last Modified: Wed, 02 Dec 2026 06:30:39 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2224eeea2052eb76234caee168722ed555aefd13ecd5d153ebe3773ead9de60d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7513362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:369ce331ed306291cf7612f0d2d3c5c689b75ae4a0d3beae4e95099f61e2fcaf`

```dockerfile
```

-	Layers:
	-	`sha256:f9a621747c9c575917c7b30aa21502a649d6e4643e11c15b1186a07297f0d5a7`  
		Last Modified: Wed, 02 Dec 2026 06:30:39 GMT  
		Size: 7.5 MB (7499015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c864352132aab646464ca99564ccc285bd40e680c4460c455b5881fa2e67e347`  
		Last Modified: Wed, 02 Dec 2026 06:30:38 GMT  
		Size: 14.3 KB (14347 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:631f71643a4d92164ea3e612af666f4c6fa06c3d82efb4e7cdb14fb80a449448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.7 MB (180705322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82fac4271da6a990b27d93324bb3339a007d25ca1616c25436302a00a4b179f7`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:28 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:43 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:465086b04ba3bfc55dae50c9079b5e9cd0ea079bb55b41d7fa8305298fe74c92`  
		Last Modified: Wed, 02 Dec 2026 06:31:02 GMT  
		Size: 54.3 MB (54306559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd73b5ee18efb7afb7800a2ff031e1473d5ac4e9a1b8162c35b88f344f52bac6`  
		Last Modified: Wed, 02 Dec 2026 06:31:02 GMT  
		Size: 78.0 MB (77985859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38bb147988b52b2ef7f4e78c54e2d43076e784884c55bb4010883cd616973bb8`  
		Last Modified: Wed, 02 Dec 2026 06:30:59 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1dac6b6c678dbc2acbdcf530cbcc856e159ff0c1f3ac82636684883cb28a6667
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0fe220cdeb2047e692a87f93eaaba02e89baf321308b6e4809b2c786e5321f9`

```dockerfile
```

-	Layers:
	-	`sha256:33074fe203015f10eb7b685ddd3b6591616b5a2c3946440931620b2b845a6fa7`  
		Last Modified: Wed, 02 Dec 2026 06:31:00 GMT  
		Size: 7.5 MB (7505478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28404bd282da570b9d22cf9e707e4a7a3423d4ace890f214a1cf232eff73323c`  
		Last Modified: Wed, 02 Dec 2026 06:30:59 GMT  
		Size: 14.5 KB (14466 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:3e23bb6f418603c9ae660cad0e2ea68cf8ad459af469f1d67dc73dff23f597cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.9 MB (188907408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef5671eb058daee6130db1c3b478577e916add891968162f2a8745ae47b0caf0`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:39:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:39:09 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:39:10 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:40:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efc23da53d2d8560fcea32f74eabca6ee5b5cfbe849062a865c854161ff6bb2a`  
		Last Modified: Mon, 30 Nov 2026 20:41:00 GMT  
		Size: 83.8 MB (83831787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d47ad4adda04ac205e05bf58d31b5c77cb846d91113042c97023cb304af099`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:796d0e44992ae32017c9dd7c52352963d67446512fa523725ee4563115624221
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6c97162dc69ae9fe600e97bb6e0f634922f60e6eda64db2f61d74451f643692`

```dockerfile
```

-	Layers:
	-	`sha256:2f7c521ad46e0cc4a38c481fa5ea2b4660674f760d92ff080d21a6b3615194b1`  
		Last Modified: Wed, 02 Dec 2026 07:50:19 GMT  
		Size: 7.5 MB (7504822 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7616825af3f967690160f0694d4c22aa88a6590a21cc96168aaa1c0d7e17b77d`  
		Last Modified: Wed, 02 Dec 2026 07:50:18 GMT  
		Size: 14.4 KB (14395 bytes)  
		MIME: application/vnd.in-toto+json
