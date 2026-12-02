## `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:68315957f214aa908c17a6f70bbadc5655cfa2d75ca6eb52adf397822dd06685
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:36c18e6548caf11ad8c8d13c6f6895c00bc67241094a06679226e1dd88ac57f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.2 MB (220181659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14fe8a8d74f5d0e4b6382cd27aaa82bd3557878adfb3d20addd95a8af561fb0d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:19 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:19 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:35 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8bd7ff27078f576bddff6417bd60a7252acd62246ec860f50910f1cbd5ab338`  
		Last Modified: Wed, 02 Dec 2026 06:36:58 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1085542a49072af779527f33d2a343319c5773e322cdb43c2f1ede757a4c0a91`  
		Last Modified: Wed, 02 Dec 2026 06:36:57 GMT  
		Size: 78.0 MB (78004094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83e227546cd9b74d370420017df9a9bbaa0fa3e4e4291f10ab2646d6eb3bbb51`  
		Last Modified: Wed, 02 Dec 2026 06:36:55 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b5e46112672a4da78644d4c5ea7711c90a400f6d0759ef883aca8a44065139f`  
		Last Modified: Wed, 02 Dec 2026 06:36:54 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f44e905b53f3bbcdf76533d11656528615ae864b4e0c377be19c2b1f7cd77f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7359600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84311d166df7fa3cc764d1dbb2c467eadcd4a5544777c2aae42adda745f9f830`

```dockerfile
```

-	Layers:
	-	`sha256:c31bd12007f43858ca22e0b838fd3d9b0c063193219534fdfe92dd6311a4e87e`  
		Last Modified: Wed, 02 Dec 2026 06:36:55 GMT  
		Size: 7.3 MB (7342991 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03a4215b0fe664a37c4a75aa33fa0f3a4a11cc92f691de33d03b8752c5ef8079`  
		Last Modified: Wed, 02 Dec 2026 06:36:55 GMT  
		Size: 16.6 KB (16609 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b29de60faa5f3f0077fd782ceca7644329f472139ad04a86977fa926ff7636fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219062827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42970ebe8dea526cff842da3ca845a3545c2e3b32c33e9631988605fc0985cc`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:35 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:58 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:58 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:58 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:540d99eeae638e63241b76a776dee26db35a35eff4b76f3df4e2dc3b237ea5b7`  
		Last Modified: Wed, 02 Dec 2026 06:37:21 GMT  
		Size: 92.7 MB (92662993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:569884a91908ec3f451ce17cc39903028105ae745ee72c91ae0a3d7e90e85a24`  
		Last Modified: Wed, 02 Dec 2026 06:37:21 GMT  
		Size: 78.0 MB (77986036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7711984ad75bafc17af85a8e2c669174ec5ceb3560d77703605db2c369177059`  
		Last Modified: Wed, 02 Dec 2026 06:37:18 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:104df4b03d18d60921fba854fd87d53cb8533a45ed9cfc5943466a8960752b56`  
		Last Modified: Wed, 02 Dec 2026 06:37:18 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:4ec78c8e3073f9a06652211ef233657bde3e4ef19cbca2414c6e3f827687e332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7365524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be994c45ad330f9cece5cce55f1f69a0a3b4219302aed5b07fefc5f9d308ba32`

```dockerfile
```

-	Layers:
	-	`sha256:a14d9b8d11c65de6457f0cd78cfbd2e08a1c571dae011752b6ced2bbc1068945`  
		Last Modified: Wed, 02 Dec 2026 06:37:18 GMT  
		Size: 7.3 MB (7348775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8293653429c6a2d48bb7d194db36a9ea961d4d228a82f0f5abbef92123590ae9`  
		Last Modified: Wed, 02 Dec 2026 06:37:18 GMT  
		Size: 16.7 KB (16749 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:0d551de1767359d5090954f310d92876853a6f36342e9359799c501d98b319ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.1 MB (228135183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eab25049632bf1a4f9199a0812b842a31316df722dd7cbee111c4c29b754bd8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:21:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:21:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:21:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:21:28 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:21:28 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:39:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:39:13 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:39:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:39:14 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:39:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c4c53f4227f64b683d481e800a3233283b5b820980db9cd50a40e6cd7167c0`  
		Last Modified: Mon, 30 Nov 2026 23:24:18 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69a6517a4e1e7ea0316023143faa855baaac27f6bdd71e8d05e0bfa26c282a7a`  
		Last Modified: Mon, 30 Nov 2026 23:39:53 GMT  
		Size: 83.8 MB (83831837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3712a9e6191dd58889849cd4cf538e07acff8e58bba71575ba83d9666ff2a102`  
		Last Modified: Mon, 30 Nov 2026 23:39:51 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca17446861383cd3c698ff1cba597fdb7d3a9a256165e99ba89cba44625f841b`  
		Last Modified: Mon, 30 Nov 2026 23:39:51 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:fd8ea1e3d865563bb965c42bb52b193669a46d7248ce1326df5083dbc47af276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7346959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66af1f5b58848f835803b99afee2c6bf5163027339316ed19af3329f771e289a`

```dockerfile
```

-	Layers:
	-	`sha256:91b7762936a5f9a982b2318ecc6eb614e48d921b68ba945fad904f4e078615b4`  
		Last Modified: Mon, 30 Nov 2026 23:39:51 GMT  
		Size: 7.3 MB (7330290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe3a555d0b1fb3e362f01b910367e0efb0312f45532313b5289af10992527afe`  
		Last Modified: Mon, 30 Nov 2026 23:39:50 GMT  
		Size: 16.7 KB (16669 bytes)  
		MIME: application/vnd.in-toto+json
