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
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oracle`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oracle`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oraclelinux9`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oracle`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oraclelinux9`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oracle`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oraclelinux9`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oracle`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oracle`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oracle`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oracle`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:latest`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:latest` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:latest` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oracle`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oracle`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oracle` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
