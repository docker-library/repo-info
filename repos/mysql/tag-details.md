<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `mysql`

-	[`mysql:26`](#mysql26)
-	[`mysql:26-oracle`](#mysql26-oracle)
-	[`mysql:26-oraclelinux9`](#mysql26-oraclelinux9)
-	[`mysql:26.10`](#mysql2610)
-	[`mysql:26.10-oracle`](#mysql2610-oracle)
-	[`mysql:26.10-oraclelinux9`](#mysql2610-oraclelinux9)
-	[`mysql:26.10.0`](#mysql26100)
-	[`mysql:26.10.0-oracle`](#mysql26100-oracle)
-	[`mysql:26.10.0-oraclelinux9`](#mysql26100-oraclelinux9)
-	[`mysql:26.10.0.1`](#mysql261001)
-	[`mysql:26.10.0.1-oracle`](#mysql261001-oracle)
-	[`mysql:26.10.0.1-oraclelinux9`](#mysql261001-oraclelinux9)
-	[`mysql:8`](#mysql8)
-	[`mysql:8-oracle`](#mysql8-oracle)
-	[`mysql:8-oraclelinux9`](#mysql8-oraclelinux9)
-	[`mysql:8.4`](#mysql84)
-	[`mysql:8.4-oracle`](#mysql84-oracle)
-	[`mysql:8.4-oraclelinux9`](#mysql84-oraclelinux9)
-	[`mysql:8.4.13`](#mysql8413)
-	[`mysql:8.4.13-oracle`](#mysql8413-oracle)
-	[`mysql:8.4.13-oraclelinux9`](#mysql8413-oraclelinux9)
-	[`mysql:8.4.13.1`](#mysql84131)
-	[`mysql:8.4.13.1-oracle`](#mysql84131-oracle)
-	[`mysql:8.4.13.1-oraclelinux9`](#mysql84131-oraclelinux9)
-	[`mysql:9`](#mysql9)
-	[`mysql:9-oracle`](#mysql9-oracle)
-	[`mysql:9-oraclelinux9`](#mysql9-oraclelinux9)
-	[`mysql:9.7`](#mysql97)
-	[`mysql:9.7-oracle`](#mysql97-oracle)
-	[`mysql:9.7-oraclelinux9`](#mysql97-oraclelinux9)
-	[`mysql:9.7.4`](#mysql974)
-	[`mysql:9.7.4-oracle`](#mysql974-oracle)
-	[`mysql:9.7.4-oraclelinux9`](#mysql974-oraclelinux9)
-	[`mysql:9.7.4.1`](#mysql9741)
-	[`mysql:9.7.4.1-oracle`](#mysql9741-oracle)
-	[`mysql:9.7.4.1-oraclelinux9`](#mysql9741-oraclelinux9)
-	[`mysql:innovation`](#mysqlinnovation)
-	[`mysql:innovation-oracle`](#mysqlinnovation-oracle)
-	[`mysql:innovation-oraclelinux9`](#mysqlinnovation-oraclelinux9)
-	[`mysql:latest`](#mysqllatest)
-	[`mysql:lts`](#mysqllts)
-	[`mysql:lts-oracle`](#mysqllts-oracle)
-	[`mysql:lts-oraclelinux9`](#mysqllts-oraclelinux9)
-	[`mysql:oracle`](#mysqloracle)
-	[`mysql:oraclelinux9`](#mysqloraclelinux9)

## `mysql:26`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oracle`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oracle`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oraclelinux9`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oracle`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oraclelinux9`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oracle`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oraclelinux9`

```console
$ docker pull mysql@sha256:dda33f32f0a2dce4cdbf3ffc3ea4db2a99d8f3fa4f22ad41986995f5b9fa46e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:8ab06871f85315a16804c7d32308089e969b40760267cac32ba7f7c5e62de090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230999442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f341bb4280a492e81e481adfb539cfaf0f47e3874bdf8f28f3fcb8fc13fd9a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:33 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:33 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:22 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:11:23 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:11:23 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:14 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:13:06 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:06 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:06 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f4cd334839168035b94b5c242419787f7d7393930a85f42d9a6dca76f96cb`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e57b60ea820e8febf5bdd1ab7c12caf45a4d52389b55e7ec4f96cbcaac1574f`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e050b1ee41fcd24c48aa86d6e1ff99d58e3f2184d803194172f027d7311226d`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 6.2 MB (6182710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d41bddfbdc130a7e5b38ccc58eb5941b2015e93123436c0c126c8fa66c939358`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64179b79964540b226737cb392f5dd1782008df8b6e492d25e6f3f1118c3d5a8`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692f38af7bd8986b1a032be83ccb618fcc828014ddb0631a1be16ec2a39405a9`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 51.7 MB (51665441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0577a37eb131a67a5bd1e4c42580d2f6450277121fde5e936b7d1b5ec71e5b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe59ac5e8217d80e2a6948c75f5e6e7c8938c8dfa6f89f432af9402fedc0b4f`  
		Last Modified: Wed, 02 Dec 2026 20:13:40 GMT  
		Size: 132.4 MB (132404947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a598460c4ec01eeff2464b9cac25990a5e3474c8b27af8f0913b405bf475b3`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d5d6bcca0a6c4954ecf5377fb247c961cbfe9874f0f47a41c46299c50ddc8149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c46368ed6c7725b3c0a2ac9d715be3fa29d61539f96e85c89a9cb8f26847c4`

```dockerfile
```

-	Layers:
	-	`sha256:672814e5dbc5ddbe7c5cbecb53c3271901474601fd1b92b72d0333c27969f5e0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 15.7 MB (15694349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c12f3f1b94e9c15e46571d54adf5066dfb74666ff03a30cd64bc856e926dcf`  
		Last Modified: Wed, 02 Dec 2026 20:13:35 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:cba6b7d9c5435f4239230d8ae216ccffd03a2ed79b5f6e5057af47be863fd4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225662784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e5e8528c51230936f70d9470c51949a96c4d921614fe4231dea8a3527ca75b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:01 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:03 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:03 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Wed, 02 Dec 2026 20:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Wed, 02 Dec 2026 20:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:43 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Wed, 02 Dec 2026 20:11:42 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:43 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:43 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1950992dec6b135be277119b5999e1b56aec3306679e514b719903b913a633`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ea1820af02490ca847c775c4f7973f081610d6c776987bcf0902f2af24af39d`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 737.5 KB (737524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8351005aea633a2a777375b5a3a9930d2506497c0db5ba0d8dc32562b4b156f6`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 5.8 MB (5801013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d79a9756a1cf9ec35b535dce009532d30970db7d82515b203659dd6c86a0a54`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954231ca7843212326bafd29bae75e66903a37af1e0a110758c57ee668fc660b`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa13d84bb63c4fcf1c8e7c9edeaa68a14383c80cd93309da0bb7c57c068895e`  
		Last Modified: Wed, 02 Dec 2026 20:12:17 GMT  
		Size: 49.9 MB (49853204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180b115f1a4b67fa8d43d6c0b978b050bc888c5cd5502ac3283fa81e33a89205`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9953bb3a92f3dd5b1eb301e660fb9a9b1ff61b7d5fdae54bf36379540a136bb`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 130.8 MB (130769072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaf3a941dbdd0f1976d1eefd534182e1b445b4741543fac155faca2ab7f8c96`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:9fc41b31a42cb21d590b8a15d2decd5dab5b2cde05b645da7df021683649026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4bfdfb88d6583daeae28bee13b1fbe9b0a6bfc98545329502433f96a9aef76b`

```dockerfile
```

-	Layers:
	-	`sha256:ea614ebbaa2a6d45ec1623d0f17ad1a2e33df5dcd6edf6824b5dfa951a565be1`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 15.7 MB (15692785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:031c3a4185615ea718ca70b1d48ed5ba20ecdb26074cf11183de7000a5b28198`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 34.6 KB (34565 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oracle`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oracle`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oracle`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oracle`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:latest`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:latest` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:latest` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oracle`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oracle`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oracle` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oraclelinux9`

```console
$ docker pull mysql@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:1c05b4c4d4aed5540e7c26101361325bf8c949f98ddc5cb9253d95bb2f407147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291951788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7edba2a22d5745dc995276af521b90b4ed32562b7cb465447819764f8ab41143`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:24 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:26 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:26 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:09 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:11:10 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:10 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:11:59 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:12:55 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:12:55 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:12:56 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:12:56 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35963b1e0bfa772a368eb61ee3cea4633206db271597c3d270a9df32ecafba9c`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b666cf1637d5b1aaa5ce047b0f6f039da4c9f6accbd5ebf9217b069de5b541`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 783.6 KB (783556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25e4a51cce7ef0b3ebe3c27cb0ca8d7f0d264d49b36a379c666aeeb292445ead`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 6.2 MB (6182743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7d304925fd4e1d7e5b59f1784171784dc95e8e6aee929c828dfb562896236b`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 2.6 KB (2606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847593f4cc610dd9cfb5cea2417f0c1a919e9bdae1684cc3f5b843bd5644da68`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90eb735911233e12735f46111cae0ce3ebd2809267c299c5c51cd8618224fa2f`  
		Last Modified: Wed, 02 Dec 2026 20:13:24 GMT  
		Size: 63.8 MB (63777119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c891ae28345ef36296886daddfab0ed015e8c7efcdc0734422b6280bf964bb`  
		Last Modified: Wed, 02 Dec 2026 20:13:22 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7288dc93aff41ff93b5d5996649846afdc5d3902e0510fd45d2f3503c43e75`  
		Last Modified: Wed, 02 Dec 2026 20:13:27 GMT  
		Size: 181.2 MB (181245579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24df9c2811e56076ae5889c738f27cec33da2d62fe3614addd81b312457617f1`  
		Last Modified: Wed, 02 Dec 2026 20:13:23 GMT  
		Size: 5.2 KB (5218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:4353b54f7dc6495d400072a12c8be9baaf6cd8a19ec11c318f7b575a9247ba09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927b520c7ace64be24874684e0d843caa7f37d9ee867c19d92c9b629539784a3`

```dockerfile
```

-	Layers:
	-	`sha256:24e31b0a754191138319521b64309bef26d42622b09b0ddce1b16b0301462504`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 5.3 MB (5320723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e481a304cda02a0772deb82edf61c346415acc5c927d791f635860eb97b341`  
		Last Modified: Wed, 02 Dec 2026 20:13:21 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:fba93f41d33d468cd13d10a7a79f830f2eeec393ae6e473d71b2f6c14f8f46a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288354009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09b31af9f23111056c2a82da20a33000d31d6ad6bcb8305798eec2ed1a3af1d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=innovation
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Wed, 02 Dec 2026 20:11:35 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05184604ff41ba28b884fd71ebda5822e30b42877cdcf611abf8a9c4981559`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.8 MB (5801002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400221e9ddad097c9085aae4786395a4c4f48d591205d4262f5a4325528f6c63`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e109b929c5d8adce861041a6221c3ef1994d0ececfe49fe9b844b6119e702d26`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 63.8 MB (63805081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee072d6f18279d5a751dc3dd6443bd506b3f20664379962cbfa47391854b365b`  
		Last Modified: Wed, 02 Dec 2026 20:12:02 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11362d0889e0ed759e00ff0bdd844bae6e13f3f09aa8e8c861b68d7b59cbad4e`  
		Last Modified: Wed, 02 Dec 2026 20:12:06 GMT  
		Size: 179.5 MB (179508422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4181b0285ccff7ce6d133c4c4eae47407d00dc76205301f1107ba52a1bbae555`  
		Last Modified: Wed, 02 Dec 2026 20:12:03 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:6b6a319be5c7c3265509dfe29a49fdb84484a7789576dc7c8e266799d7b0bd05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b588fbf45720678c16e210c8575333fd7d9409137754bc2b05bd60415f921eb5`

```dockerfile
```

-	Layers:
	-	`sha256:208a525e568e8b81272c1fb0f207f0d1629f5b068abdb4b91f2f5f0d289da4e2`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 5.3 MB (5319232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5907651da18da673f239a36ffde279f403bc87af7c42d8319d02677553f7e289`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
