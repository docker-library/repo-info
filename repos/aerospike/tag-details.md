<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `aerospike`

-	[`aerospike:ce-8.2.0.2`](#aerospikece-8202)
-	[`aerospike:ce-8.2.0.2_1`](#aerospikece-8202_1)
-	[`aerospike:ee-8.2.0.2`](#aerospikeee-8202)
-	[`aerospike:ee-8.2.0.2_1`](#aerospikeee-8202_1)

## `aerospike:ce-8.2.0.2`

```console
$ docker pull aerospike@sha256:b49af45cbb3e0e1324f49f82674f43385dd9186d613bd101d37b7a82bb218425
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `aerospike:ce-8.2.0.2` - linux; amd64

```console
$ docker pull aerospike@sha256:1b2452c1b43bde216c5aa8b124902576c57ee6c707589597c1eeba293ac4a2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.1 MB (100082941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0d41c30ec3492d91c4904cfe9f9d3ee3e0fcd9bff6a201e340268a25040f759`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:36 GMT
LABEL org.opencontainers.image.title=Aerospike Community Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:36 GMT
ARG AEROSPIKE_EDITION=community
# Wed, 02 Dec 2026 05:04:36 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:36 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:36 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='d195b9ef29444d2b779a79701fcdf50b2605c70c75ec45bdebc0a1e45ffaa583';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='4b6fe2cef7831ff495f099556982a953abd68daab4a8b0e168b453bc4dffad65';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:49 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:49 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58563996b6546aec6acc0b98d3050f639b9d320eceddf775b4ea6154db1528ab`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 3.4 MB (3400659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:345fb4436758dc623deeef2e51873ab1035d82ad25f94a01769d6b6f62f13ea2`  
		Last Modified: Wed, 02 Dec 2026 05:05:03 GMT  
		Size: 66.9 MB (66886036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e885b39aba13706188c032fc05e9dcec9dacfc1b509b8b7a97bc6df283e166`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 1.2 KB (1194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:406619c494b946a941ca3790e9b78cbcbed4830c248932ec554b7c2036fb2132`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ce-8.2.0.2` - unknown; unknown

```console
$ docker pull aerospike@sha256:1abd4d92b006112ecf7ab0a303574eb1a07ba8299fffcd49cbbe2ebe4ac34f14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2175763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b26312a58aa1f9b7a5e2e6f52229cf581be80e7b4504ad715c96ffd4009e082`

```dockerfile
```

-	Layers:
	-	`sha256:77d2b3eb52e54459190541ab04bee5d6d4e4872148ab03898065bddb0c512e35`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 2.2 MB (2151386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5ff91e5bab23e3ce6dd33144415819d11ed47989a05f1c75a5d304017cdd9eb`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 24.4 KB (24377 bytes)  
		MIME: application/vnd.in-toto+json

### `aerospike:ce-8.2.0.2` - linux; arm64 variant v8

```console
$ docker pull aerospike@sha256:29e2146cf63d9de2381279041409fe9ba06102ceed8284d795ad36fdd5b77caa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.1 MB (98095296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a4750b4eda261ef1ae87c33e7caed649fee3b95d4b42f73cc9da670da6137c8`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:29 GMT
LABEL org.opencontainers.image.title=Aerospike Community Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:29 GMT
ARG AEROSPIKE_EDITION=community
# Wed, 02 Dec 2026 05:04:29 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:29 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:29 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='d195b9ef29444d2b779a79701fcdf50b2605c70c75ec45bdebc0a1e45ffaa583';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='4b6fe2cef7831ff495f099556982a953abd68daab4a8b0e168b453bc4dffad65';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:44 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:44 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2007714f9613e00c1412f5ce6bfde36c6ad1802dd595cc7298c72e398f2fa1e`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 3.2 MB (3242209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59a4ab3d3eec4b2f757641204830082e14498822632434c28b52739033c7c44`  
		Last Modified: Wed, 02 Dec 2026 05:04:58 GMT  
		Size: 65.9 MB (65886286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8494930dd1244adc57461b8f2349d2762552f35917c47ad8d13a3e68bdfa089b`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 1.2 KB (1191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b38757917f74933133a84d4147152cf10460fc3f1219c030c9243bbb3db028d8`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ce-8.2.0.2` - unknown; unknown

```console
$ docker pull aerospike@sha256:dee6cd0ebd27638dec3354e31e921076c37fe9deee031ba024b0be6011dbc477
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2176947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b4bca61920b088bb002c234b563d25a63b928eda7fcb76294ab917e6ff0a084`

```dockerfile
```

-	Layers:
	-	`sha256:8344f659068f8607eede376b2dee8c5bb904e949032ff165554890e72889f7f1`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 2.2 MB (2152476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68e16a617fb24263c2a2c8e57b0c6e635e19d69ed85f7a28a3329dab542fd415`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 24.5 KB (24471 bytes)  
		MIME: application/vnd.in-toto+json

## `aerospike:ce-8.2.0.2_1`

```console
$ docker pull aerospike@sha256:b49af45cbb3e0e1324f49f82674f43385dd9186d613bd101d37b7a82bb218425
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `aerospike:ce-8.2.0.2_1` - linux; amd64

```console
$ docker pull aerospike@sha256:1b2452c1b43bde216c5aa8b124902576c57ee6c707589597c1eeba293ac4a2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.1 MB (100082941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0d41c30ec3492d91c4904cfe9f9d3ee3e0fcd9bff6a201e340268a25040f759`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:36 GMT
LABEL org.opencontainers.image.title=Aerospike Community Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:36 GMT
ARG AEROSPIKE_EDITION=community
# Wed, 02 Dec 2026 05:04:36 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:36 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:36 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='d195b9ef29444d2b779a79701fcdf50b2605c70c75ec45bdebc0a1e45ffaa583';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='4b6fe2cef7831ff495f099556982a953abd68daab4a8b0e168b453bc4dffad65';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:49 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:49 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:49 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58563996b6546aec6acc0b98d3050f639b9d320eceddf775b4ea6154db1528ab`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 3.4 MB (3400659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:345fb4436758dc623deeef2e51873ab1035d82ad25f94a01769d6b6f62f13ea2`  
		Last Modified: Wed, 02 Dec 2026 05:05:03 GMT  
		Size: 66.9 MB (66886036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77e885b39aba13706188c032fc05e9dcec9dacfc1b509b8b7a97bc6df283e166`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 1.2 KB (1194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:406619c494b946a941ca3790e9b78cbcbed4830c248932ec554b7c2036fb2132`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ce-8.2.0.2_1` - unknown; unknown

```console
$ docker pull aerospike@sha256:1abd4d92b006112ecf7ab0a303574eb1a07ba8299fffcd49cbbe2ebe4ac34f14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2175763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b26312a58aa1f9b7a5e2e6f52229cf581be80e7b4504ad715c96ffd4009e082`

```dockerfile
```

-	Layers:
	-	`sha256:77d2b3eb52e54459190541ab04bee5d6d4e4872148ab03898065bddb0c512e35`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 2.2 MB (2151386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5ff91e5bab23e3ce6dd33144415819d11ed47989a05f1c75a5d304017cdd9eb`  
		Last Modified: Wed, 02 Dec 2026 05:05:01 GMT  
		Size: 24.4 KB (24377 bytes)  
		MIME: application/vnd.in-toto+json

### `aerospike:ce-8.2.0.2_1` - linux; arm64 variant v8

```console
$ docker pull aerospike@sha256:29e2146cf63d9de2381279041409fe9ba06102ceed8284d795ad36fdd5b77caa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.1 MB (98095296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a4750b4eda261ef1ae87c33e7caed649fee3b95d4b42f73cc9da670da6137c8`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:29 GMT
LABEL org.opencontainers.image.title=Aerospike Community Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:29 GMT
ARG AEROSPIKE_EDITION=community
# Wed, 02 Dec 2026 05:04:29 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:29 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:29 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
# ARGS: AEROSPIKE_EDITION=community
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='d195b9ef29444d2b779a79701fcdf50b2605c70c75ec45bdebc0a1e45ffaa583';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-community/aerospike-server-community_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='4b6fe2cef7831ff495f099556982a953abd68daab4a8b0e168b453bc4dffad65';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:44 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:44 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:44 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2007714f9613e00c1412f5ce6bfde36c6ad1802dd595cc7298c72e398f2fa1e`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 3.2 MB (3242209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59a4ab3d3eec4b2f757641204830082e14498822632434c28b52739033c7c44`  
		Last Modified: Wed, 02 Dec 2026 05:04:58 GMT  
		Size: 65.9 MB (65886286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8494930dd1244adc57461b8f2349d2762552f35917c47ad8d13a3e68bdfa089b`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 1.2 KB (1191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b38757917f74933133a84d4147152cf10460fc3f1219c030c9243bbb3db028d8`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ce-8.2.0.2_1` - unknown; unknown

```console
$ docker pull aerospike@sha256:dee6cd0ebd27638dec3354e31e921076c37fe9deee031ba024b0be6011dbc477
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2176947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b4bca61920b088bb002c234b563d25a63b928eda7fcb76294ab917e6ff0a084`

```dockerfile
```

-	Layers:
	-	`sha256:8344f659068f8607eede376b2dee8c5bb904e949032ff165554890e72889f7f1`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 2.2 MB (2152476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68e16a617fb24263c2a2c8e57b0c6e635e19d69ed85f7a28a3329dab542fd415`  
		Last Modified: Wed, 02 Dec 2026 05:04:57 GMT  
		Size: 24.5 KB (24471 bytes)  
		MIME: application/vnd.in-toto+json

## `aerospike:ee-8.2.0.2`

```console
$ docker pull aerospike@sha256:f1625c4d45bf630f6b433ea46298e85e873cc3f9e00d37b681cd49ef80a3060c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `aerospike:ee-8.2.0.2` - linux; amd64

```console
$ docker pull aerospike@sha256:de67289ed5c78d68fac5777785f49dfa77799602c2b983aaa4434da655638797
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.6 MB (104640887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8803c6d128369fb017935fd99ae193916a4119e98cef46785a5fa6decb2d8949`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:27 GMT
LABEL org.opencontainers.image.title=Aerospike Enterprise Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:27 GMT
ARG AEROSPIKE_EDITION=enterprise
# Wed, 02 Dec 2026 05:04:27 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:27 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:27 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='a2c2843c9f4b027572293eb695c5a5b834e7bef2c6e585c2d2c5daa260477e85';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='99c7856a0cc4641d88b6598f7ccedb03697fc83b328754aba2b5683a5cde0256';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:40 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:40 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:40 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945e40f9846a64485fdefd84ec5360d9c74f0f6298757fda80ecd1c54a9fc0a`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 3.4 MB (3400679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707cbed87b2990f1b8310b21eea3d57c9e085ed626ab12561871a2723e7f22ff`  
		Last Modified: Wed, 02 Dec 2026 05:04:54 GMT  
		Size: 71.4 MB (71443960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8368ac0d6b2370959d080bbce2871fcbccbad6c8295560a31ebfcbc3d7bdc345`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 1.2 KB (1196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1704ed347fc1b10e7da6140961fea6820b3f70c6506139d1fc441cd124be710`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ee-8.2.0.2` - unknown; unknown

```console
$ docker pull aerospike@sha256:04e233e94f7b1a3d31fd9b4d66015d01ddca48e893035e0569d41b48d8cfc0b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9f528fe85de881a9e73ace6d7bdd3bbe935db8796be66583c6b805638f63234`

```dockerfile
```

-	Layers:
	-	`sha256:8d0df093a77a0b2912ded3337b3b9cb8bbb0570aef8f76b102ff6ceaa8a84648`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 2.3 MB (2252476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f61aa63fdccae5e8dd66800d71541d1ed9d24ad44fab7a5aa318eb28edfc6d7`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 24.4 KB (24394 bytes)  
		MIME: application/vnd.in-toto+json

### `aerospike:ee-8.2.0.2` - linux; arm64 variant v8

```console
$ docker pull aerospike@sha256:3288b5f127e0035f7c592ee752012884437cc5eec84168f698df2776e76d3681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **102.7 MB (102707398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:256f33d3df7edc3d7dd4f53e2914fee80d92f23725cac1236362b42ce4213d11`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:08 GMT
LABEL org.opencontainers.image.title=Aerospike Enterprise Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:08 GMT
ARG AEROSPIKE_EDITION=enterprise
# Wed, 02 Dec 2026 05:04:08 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:08 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:08 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='a2c2843c9f4b027572293eb695c5a5b834e7bef2c6e585c2d2c5daa260477e85';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='99c7856a0cc4641d88b6598f7ccedb03697fc83b328754aba2b5683a5cde0256';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:24 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:24 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e1d0bb266edf41ae7992a23f02a6d0bb8e3500bf333fc48745d1702c45fe6b3`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 3.2 MB (3242224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522ec8364dfe89155539bb390acf0b6923076498ba8ecaa5cbbf9b0cbf7061d8`  
		Last Modified: Wed, 02 Dec 2026 05:04:39 GMT  
		Size: 70.5 MB (70498367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e115378f354a0ce367b61aacc983464d30c21ad74bd23524db8015b192ae5`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 1.2 KB (1196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcad882609b80010c833d5ac5a5944ab2fe128b16786cb50e31586b84029000b`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 1.2 KB (1232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ee-8.2.0.2` - unknown; unknown

```console
$ docker pull aerospike@sha256:012021ee9033de3f6f67713deb964f92ee1282cebc34e39a676a7d9b37e9b341
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2278072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b676cc16baa8ab833dd3acf93f9dc13179cf404d477a9568b190f054f59f4bf5`

```dockerfile
```

-	Layers:
	-	`sha256:9c49f788395ff4f481c4b82fc38ed40224a9210a347c14a64e7c3836013e9992`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 2.3 MB (2253584 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49936a2d7065354415fec5c93da56fed9d0f70f63127aa6c9911ce33fd533fa6`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 24.5 KB (24488 bytes)  
		MIME: application/vnd.in-toto+json

## `aerospike:ee-8.2.0.2_1`

```console
$ docker pull aerospike@sha256:f1625c4d45bf630f6b433ea46298e85e873cc3f9e00d37b681cd49ef80a3060c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `aerospike:ee-8.2.0.2_1` - linux; amd64

```console
$ docker pull aerospike@sha256:de67289ed5c78d68fac5777785f49dfa77799602c2b983aaa4434da655638797
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.6 MB (104640887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8803c6d128369fb017935fd99ae193916a4119e98cef46785a5fa6decb2d8949`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:27 GMT
LABEL org.opencontainers.image.title=Aerospike Enterprise Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:27 GMT
ARG AEROSPIKE_EDITION=enterprise
# Wed, 02 Dec 2026 05:04:27 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:27 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:27 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='a2c2843c9f4b027572293eb695c5a5b834e7bef2c6e585c2d2c5daa260477e85';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='99c7856a0cc4641d88b6598f7ccedb03697fc83b328754aba2b5683a5cde0256';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:39 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:40 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:40 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:40 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945e40f9846a64485fdefd84ec5360d9c74f0f6298757fda80ecd1c54a9fc0a`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 3.4 MB (3400679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707cbed87b2990f1b8310b21eea3d57c9e085ed626ab12561871a2723e7f22ff`  
		Last Modified: Wed, 02 Dec 2026 05:04:54 GMT  
		Size: 71.4 MB (71443960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8368ac0d6b2370959d080bbce2871fcbccbad6c8295560a31ebfcbc3d7bdc345`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 1.2 KB (1196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1704ed347fc1b10e7da6140961fea6820b3f70c6506139d1fc441cd124be710`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 1.2 KB (1231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ee-8.2.0.2_1` - unknown; unknown

```console
$ docker pull aerospike@sha256:04e233e94f7b1a3d31fd9b4d66015d01ddca48e893035e0569d41b48d8cfc0b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9f528fe85de881a9e73ace6d7bdd3bbe935db8796be66583c6b805638f63234`

```dockerfile
```

-	Layers:
	-	`sha256:8d0df093a77a0b2912ded3337b3b9cb8bbb0570aef8f76b102ff6ceaa8a84648`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 2.3 MB (2252476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f61aa63fdccae5e8dd66800d71541d1ed9d24ad44fab7a5aa318eb28edfc6d7`  
		Last Modified: Wed, 02 Dec 2026 05:04:52 GMT  
		Size: 24.4 KB (24394 bytes)  
		MIME: application/vnd.in-toto+json

### `aerospike:ee-8.2.0.2_1` - linux; arm64 variant v8

```console
$ docker pull aerospike@sha256:3288b5f127e0035f7c592ee752012884437cc5eec84168f698df2776e76d3681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **102.7 MB (102707398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:256f33d3df7edc3d7dd4f53e2914fee80d92f23725cac1236362b42ce4213d11`
-	Entrypoint: `["\/usr\/bin\/as-tini-static","-r","SIGUSR1","-t","SIGTERM","--","\/entrypoint.sh"]`
-	Default Command: `["asd"]`
-	`SHELL`: `["\/bin\/bash","-Eeuo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:08 GMT
LABEL org.opencontainers.image.title=Aerospike Enterprise Server org.opencontainers.image.description=Aerospike is a real-time database with predictable performance at petabyte scale with microsecond latency over billions of transactions. org.opencontainers.image.documentation=https://hub.docker.com/_/aerospike org.opencontainers.image.base.name=docker.io/library/ubuntu:24.04 org.opencontainers.image.source=https://github.com/aerospike/aerospike-server.docker org.opencontainers.image.vendor=Aerospike org.opencontainers.image.version=8.2.0.2 org.opencontainers.image.url=https://github.com/aerospike/aerospike-server.docker
# Wed, 02 Dec 2026 05:04:08 GMT
ARG AEROSPIKE_EDITION=enterprise
# Wed, 02 Dec 2026 05:04:08 GMT
ENV AEROSPIKE_LINUX_BASE=ubuntu:24.04
# Wed, 02 Dec 2026 05:04:08 GMT
SHELL [/bin/bash -Eeuo pipefail -c]
# Wed, 02 Dec 2026 05:04:08 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     ca-certificates     procps   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
# ARGS: AEROSPIKE_EDITION=enterprise
RUN set -eux;   {     apt-get update;     apt-get install -y --no-install-recommends curl;     ARCH="$(dpkg --print-architecture)";     if [ "${ARCH}" = "amd64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static';         tiniSha='d1f6826dd70cdd88dde3d5a20d8ed248883a3bc2caba3071c8a3a9b0e0de5940';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_amd64.deb';         serverSha='a2c2843c9f4b027572293eb695c5a5b834e7bef2c6e585c2d2c5daa260477e85';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_amd64.deb';         asadmSha='f44a807bdfbae57cce99a9bbb597813ef8afb0d476ca6ec01c866d39d9d836ef';     elif [ "${ARCH}" = "arm64" ]; then         tiniUrl='https://github.com/aerospike/tini/releases/download/1.0.1/as-tini-static-arm64';         tiniSha='1c398e5283af2f33888b7d8ac5b01ac89f777ea27c85d25866a40d1e64d0341b';         serverUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-server-enterprise/aerospike-server-enterprise_8.2.0.2-21ubuntu24.04_arm64.deb';         serverSha='99c7856a0cc4641d88b6598f7ccedb03697fc83b328754aba2b5683a5cde0256';         asadmUrl='https://aerospike.jfrog.io/artifactory/database-deb-prod-public-local/pool/noble/aerospike-asadm/aerospike-asadm_5.2.0-1ubuntu24.04_arm64.deb';         asadmSha='38681f608748007f78470bd82962da2d50f1d373d680b4f3731cc6b3cbdd2821';     else         echo >&2 "error: unsupported architecture '${ARCH}'";         exit 1;     fi;   };   {     curl -fL -o /usr/bin/as-tini-static "${tiniUrl}";     echo "${tiniSha} */usr/bin/as-tini-static" | sha256sum --strict --check -;     chmod +x /usr/bin/as-tini-static;   };   {     mkdir -p /tmp/aerospike;     if [ -n "${serverUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-server-dl_${ARCH}.deb" "${serverUrl}";         echo "${serverSha} */tmp/aerospike/aerospike-server-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;     if [ -n "${asadmUrl}" ]; then         curl -fL -o "/tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" "${asadmUrl}";         echo "${asadmSha} */tmp/aerospike/aerospike-asadm-dl_${ARCH}.deb" | sha256sum --strict --check -;     fi;   };   {     apt-get install -y --no-install-recommends /tmp/aerospike/aerospike-*_"${ARCH}".deb;   };   {     mkdir -p /etc/aerospike /licenses /var/log/aerospike /var/run/aerospike;     cp /opt/aerospike/doc/LICENSE /licenses/;     if [ "${AEROSPIKE_EDITION}" = "enterprise" ] || [ "${AEROSPIKE_EDITION}" = "federal" ]; then         if [ -f /tmp/aerospike/features.conf ]; then             cp /tmp/aerospike/features.conf /etc/aerospike/features.conf;         fi;     fi;     rm -rf /tmp/aerospike;     apt-mark auto curl;     apt-get autoremove -y --purge;     rm -rf /var/lib/apt/lists/*;   };   echo "done"; # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
COPY aerospike.template.conf /etc/aerospike/aerospike.template.conf # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
EXPOSE map[3000/tcp:{} 3001/tcp:{} 3002/tcp:{}]
# Wed, 02 Dec 2026 05:04:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:24 GMT
STOPSIGNAL SIGTERM
# Wed, 02 Dec 2026 05:04:24 GMT
ENTRYPOINT ["/usr/bin/as-tini-static" "-r" "SIGUSR1" "-t" "SIGTERM" "--" "/entrypoint.sh"]
# Wed, 02 Dec 2026 05:04:24 GMT
CMD ["asd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e1d0bb266edf41ae7992a23f02a6d0bb8e3500bf333fc48745d1702c45fe6b3`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 3.2 MB (3242224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522ec8364dfe89155539bb390acf0b6923076498ba8ecaa5cbbf9b0cbf7061d8`  
		Last Modified: Wed, 02 Dec 2026 05:04:39 GMT  
		Size: 70.5 MB (70498367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e115378f354a0ce367b61aacc983464d30c21ad74bd23524db8015b192ae5`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 1.2 KB (1196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcad882609b80010c833d5ac5a5944ab2fe128b16786cb50e31586b84029000b`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 1.2 KB (1232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `aerospike:ee-8.2.0.2_1` - unknown; unknown

```console
$ docker pull aerospike@sha256:012021ee9033de3f6f67713deb964f92ee1282cebc34e39a676a7d9b37e9b341
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2278072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b676cc16baa8ab833dd3acf93f9dc13179cf404d477a9568b190f054f59f4bf5`

```dockerfile
```

-	Layers:
	-	`sha256:9c49f788395ff4f481c4b82fc38ed40224a9210a347c14a64e7c3836013e9992`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 2.3 MB (2253584 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49936a2d7065354415fec5c93da56fed9d0f70f63127aa6c9911ce33fd533fa6`  
		Last Modified: Wed, 02 Dec 2026 05:04:37 GMT  
		Size: 24.5 KB (24488 bytes)  
		MIME: application/vnd.in-toto+json
