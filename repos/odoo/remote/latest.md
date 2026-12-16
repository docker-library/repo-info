## `odoo:latest`

```console
$ docker pull odoo@sha256:51ecf7a2c255217ccb1444afc01f638cd6f74616342ed218f22f74f7d4ff6d74
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `odoo:latest` - linux; amd64

```console
$ docker pull odoo@sha256:fe3c4dbcd6d6c299103ad9b1c10ef8c309e6faf8b537c1ad7a7a7c6754451fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **815.1 MB (815087256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:52 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:47:52 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:47:52 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:47:52 GMT
ARG TARGETARCH=amd64
# Wed, 16 Dec 2026 02:47:52 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:47:58 GMT
# ARGS: TARGETARCH=amd64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
# ARGS: TARGETARCH=amd64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:50:56 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:50:56 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:52:29 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
# ARGS: TARGETARCH=amd64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:52:30 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:52:30 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:52:30 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:52:30 GMT
USER odoo
# Wed, 16 Dec 2026 02:52:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:52:30 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b946330e8e8f7942b4a4c05a07ccdc7ae01d10c6f5dcd0fa5e9eaf3a1ed3f2bc`  
		Last Modified: Wed, 16 Dec 2026 02:54:31 GMT  
		Size: 238.7 MB (238736063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a37e0a8b7662957cc8287a5a794fa836ae21c2c7a04abeb8097c26a59fd9cc4`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 14.2 MB (14228450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:179bcfa35161d76f79bc1c8cfaa0912ff80f5da757c442c61d5899205148f8ad`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 883.0 KB (883011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec21922c11860a7f0f5d2c85698c1aae9e56f20addb4633ecf49586e293204c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:36 GMT  
		Size: 531.4 MB (531441142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9690937ed001fac39699cd975b2ee500542b91471aaf85c60e0506acb0988196`  
		Last Modified: Wed, 16 Dec 2026 02:54:22 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b720ee341fd7d37b4e50fb87a477aa04368d4b537cb1f421d7c4e530033fd2c3`  
		Last Modified: Wed, 16 Dec 2026 02:54:23 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbce11315fbfc75f7888fdc9e495b7bbf448e00ba39306199efa24ab6e8236c0`  
		Last Modified: Wed, 16 Dec 2026 02:54:24 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268b389b6d794a1137561080f94642cda4f46342dc9fb42815499d8d016f7ed2`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:fd28e5dc29542c12e6c12675ed084ce014f8ada8fb75767de48029a588d6e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56630263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf989a1bf7c713813b52b698226c5979f7562a354507e41b6c377e11802975d`

```dockerfile
```

-	Layers:
	-	`sha256:b1eae476a6ea9ecc99b094bcd7c09d962b3d9d0ee75fd61015e902b4e6bd0d11`  
		Last Modified: Wed, 16 Dec 2026 02:54:25 GMT  
		Size: 56.6 MB (56602772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce405c2c9f060427954fa11f5fe50c355caef977a676dea6e43a0fcb7f5cc2db`  
		Last Modified: Wed, 16 Dec 2026 02:54:21 GMT  
		Size: 27.5 KB (27491 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; arm64 variant v8

```console
$ docker pull odoo@sha256:7b224829fe7e9f4097fc4ee50d5fb4e8c4b9b5d8f5c4fcf06b683a8e40ede320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **811.6 MB (811556501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c71cd564a40a88ecb6a22e97463d1d70b93e502f3cb0449958ca13c0e92e9c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:49:15 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Wed, 16 Dec 2026 02:49:15 GMT
SHELL [/bin/bash -xo pipefail -c]
# Wed, 16 Dec 2026 02:49:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:49:15 GMT
ARG TARGETARCH=arm64
# Wed, 16 Dec 2026 02:49:15 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Wed, 16 Dec 2026 02:49:22 GMT
# ARGS: TARGETARCH=arm64
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
# ARGS: TARGETARCH=arm64
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:52:17 GMT
ENV ODOO_VERSION=20.0
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_RELEASE=20261215
# Wed, 16 Dec 2026 02:52:17 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Wed, 16 Dec 2026 02:53:56 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:53:56 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
# ARGS: TARGETARCH=arm64 ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Wed, 16 Dec 2026 02:53:57 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Wed, 16 Dec 2026 02:53:57 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Wed, 16 Dec 2026 02:53:57 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Wed, 16 Dec 2026 02:53:57 GMT
USER odoo
# Wed, 16 Dec 2026 02:53:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:53:57 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed4ec6462c5d6249b3bcf51e501f35e09bc2936828a3e040afb4a80d3606f0f`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 236.2 MB (236200060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543cd4b1ca9baf11452736a1ded9235f85586369d1e42d6cc5608d468392697d`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 14.2 MB (14206279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de558d05f5159fbb41b65ef369a974f61cd523422690f0a0e3a28911e41563d3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 883.0 KB (883042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7911bde1b26f2b7d116b82c0fcf019da0185a21fe81aaae0d4738f4dcf359c3`  
		Last Modified: Wed, 16 Dec 2026 02:56:24 GMT  
		Size: 531.3 MB (531296636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead6a5ffb90e3eaadd3d578d8ba9c02198c4bd268a320f4b6d7e5c8a3bb8851`  
		Last Modified: Wed, 16 Dec 2026 02:56:07 GMT  
		Size: 717.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b505e88b0294d2e0e6ed7f39affe1805645aff95c3a9edd92de7e6ffbb445bc0`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 566.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b2cd9669aca09fb6b1635d787433f6c1d98d988066fb7a0133af530694845b`  
		Last Modified: Wed, 16 Dec 2026 02:56:08 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dfa481ebc26166df7b9c86b09d285c6a8082c2037d8b0b8c676606f23db6ef4`  
		Last Modified: Wed, 16 Dec 2026 02:56:10 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:640bb5bccc2138ee2efaaef8971c9b3b2ebe0de9d85c15b9b7a32471339cd17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56637711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9378cecca2b18fc42b0bd91244483957c3fae4aec98b0857c8beaba2e59783c3`

```dockerfile
```

-	Layers:
	-	`sha256:863dbfc6d95e81b523d5459de216ac55d82caa7543f461bbd960bdc13e5a0b0c`  
		Last Modified: Wed, 16 Dec 2026 02:56:09 GMT  
		Size: 56.6 MB (56610056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aefc951dfa1c4923a43981e66ea7c8223aecd6c1082d36124bbc8cb993d9eeb3`  
		Last Modified: Wed, 16 Dec 2026 02:56:06 GMT  
		Size: 27.7 KB (27655 bytes)  
		MIME: application/vnd.in-toto+json

### `odoo:latest` - linux; ppc64le

```console
$ docker pull odoo@sha256:fd43aa3a612ad0a467de85d03b0f775f9a337ec9164a2e41f3bfe01cbd90cf42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **835.7 MB (835694134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2294927befb535b965af94b7cb2aa0a7e1182f58a6e3debc81d542b44cff1aa7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["odoo"]`
-	`SHELL`: `["\/bin\/bash","-xo","pipefail","-c"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 21:57:58 GMT
LABEL maintainer=Odoo S.A. <info@odoo.com>
# Tue, 15 Dec 2026 21:57:58 GMT
SHELL [/bin/bash -xo pipefail -c]
# Tue, 15 Dec 2026 21:57:58 GMT
ENV LANG=en_US.UTF-8
# Tue, 15 Dec 2026 21:57:58 GMT
ARG TARGETARCH=ppc64le
# Tue, 15 Dec 2026 21:57:58 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends         ca-certificates         curl         dirmngr         fonts-noto-cjk         gnupg         libssl-dev         node-less         python3-magic         python3-num2words         python3-odf         python3-pdfminer         python3-pip         python3-phonenumbers         python3-pyldap         python3-qrcode         python3-renderpm         python3-setuptools         python3-slugify         python3-vobject         python3-watchdog         python3-xlrd         python3-xlwt         xz-utils &&     if [ -z "${TARGETARCH}" ]; then         TARGETARCH="$(dpkg --print-architecture)";     fi;     WKHTMLTOPDF_ARCH=${TARGETARCH} &&     case ${TARGETARCH} in     "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59  ;;     "arm64")  WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc  ;;     "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=5312d7d34a25b321282929df82e3574319aed25c  ;;     esac     && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb     && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c -     && apt-get install -y --no-install-recommends ./wkhtmltox.deb     && rm -rf /var/lib/apt/lists/* wkhtmltox.deb # buildkit
# Tue, 15 Dec 2026 21:58:10 GMT
# ARGS: TARGETARCH=ppc64le
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list     && GNUPGHOME="$(mktemp -d)"     && export GNUPGHOME     && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'     && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}"     && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && apt-get update      && apt-get install --no-install-recommends -y postgresql-client     && rm -f /etc/apt/sources.list.d/pgdg.list     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
# ARGS: TARGETARCH=ppc64le
RUN apt-get update &&     apt-get install -y --no-install-recommends nodejs npm     && npm install -g rtlcss     && apt-get purge --autoremove -y npm     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 22:02:12 GMT
ENV ODOO_VERSION=20.0
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_RELEASE=20261215
# Tue, 15 Dec 2026 22:02:12 GMT
ARG ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
# Tue, 15 Dec 2026 22:05:19 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb     && echo "${ODOO_SHA} odoo.deb" | sha1sum -c -     && apt-get update     && apt-get -y install --no-install-recommends ./odoo.deb     && rm -rf /var/lib/apt/lists/* odoo.deb # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./entrypoint.sh / # buildkit
# Tue, 15 Dec 2026 22:05:21 GMT
COPY ./odoo.conf /etc/odoo/ # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
# ARGS: TARGETARCH=ppc64le ODOO_RELEASE=20261215 ODOO_SHA=d4f92bb3f44061ecb12e9a04d785a9388a27db07
RUN chown odoo /etc/odoo/odoo.conf     && mkdir -p /mnt/extra-addons     && chown -R odoo /mnt/extra-addons # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
VOLUME [/var/lib/odoo /mnt/extra-addons]
# Tue, 15 Dec 2026 22:05:22 GMT
EXPOSE map[8069/tcp:{} 8071/tcp:{} 8072/tcp:{}]
# Tue, 15 Dec 2026 22:05:22 GMT
ENV ODOO_RC=/etc/odoo/odoo.conf
# Tue, 15 Dec 2026 22:05:22 GMT
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py # buildkit
# Tue, 15 Dec 2026 22:05:22 GMT
USER odoo
# Tue, 15 Dec 2026 22:05:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 15 Dec 2026 22:05:22 GMT
CMD ["odoo"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18d664ed0f3bb6061341ae344a558acca16200dc6a4e78726f46d91848dfa014`  
		Last Modified: Tue, 15 Dec 2026 22:10:26 GMT  
		Size: 253.5 MB (253537709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60badf98ea7c2a3bbf1e4c9220bd1a6b92ea2fce217f7f8082db5fe2a4238d4`  
		Last Modified: Tue, 15 Dec 2026 22:10:14 GMT  
		Size: 14.8 MB (14765328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:189f40794e6a807c84576175bbcc9200bf3e87a0ba7ca07997e9766fbf83d89a`  
		Last Modified: Tue, 15 Dec 2026 22:10:13 GMT  
		Size: 884.4 KB (884401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9653d0cc1fed670a04b7e2d202d1a06815b0543d93e81a3e0664f1d0bc30d251`  
		Last Modified: Tue, 15 Dec 2026 22:10:54 GMT  
		Size: 532.1 MB (532094139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2c3ae2a0c89c3f71538dd6797b929970e8587a43ba14ac6fd081e41eb0fb68`  
		Last Modified: Tue, 15 Dec 2026 22:10:15 GMT  
		Size: 716.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ce695f8e7935981099e57dd8156b10f7549c6a6737437ab6d5ec46569d8e37`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 567.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2dcdb508e1abfe45c10ddac6abd068d79061ab38342bf8cf8111d749e946d3`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174423e7c9a4fc146cc35cf17852cd9b53014c1174d8f3b74bb1ab306cb5b51b`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `odoo:latest` - unknown; unknown

```console
$ docker pull odoo@sha256:9e3cbff4957db1a3766834279aa01ea59206920dfe7ba78c7fae909c2c61fb6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.5 MB (56541495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19a96e866523c2ed7eebe2901f1e95cb9ad5733bcd27e5e9b10aef62274d5a23`

```dockerfile
```

-	Layers:
	-	`sha256:1b589f44326269a187e1c863a34a44ff2b3f84078499628c22b8391d8c1bf148`  
		Last Modified: Tue, 15 Dec 2026 22:10:45 GMT  
		Size: 56.5 MB (56513943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66deae7ff860329d0707defd164607c147cbac1935881f5a4d0bff81037dd703`  
		Last Modified: Tue, 15 Dec 2026 22:10:43 GMT  
		Size: 27.6 KB (27552 bytes)  
		MIME: application/vnd.in-toto+json
