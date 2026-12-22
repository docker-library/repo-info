## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:5f6879400661ce93f2d9080c9855cb8b3e2a65b1a509986abb21e78f44268b00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231001828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f40c58db35a399d5d076e17bbd2adf116136b24a9842dec69fd2b04d9d2e748`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:43 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:45 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:45 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:26 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:27 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:27 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:10 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300dc7b9064e8b0a81b6b9b106bf8906ec8b44bbf31d4f7ca78738e7a2eaec39`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4233bdeaaf75cea08dc9dad015e544fc517b9bd8ffde184812b1571bca8b3098`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78ebdd46f9b9b504721571d3d44ba75b610b5b8f8cbc6eb65d624c8b0c21b5d5`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 6.2 MB (6184966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014f527ef29802a43211e3cb7c11d529c4738bc46f312a3709e8b5b838bcedeb`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a39ea62a2c663972b5a5f395ca75ab70a68eaa14ae5a5fc7ad6c7b761a68dd`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15fdaecc91d8b1208d629110c9591288f3caa61428b3ed563567a1dfc28e1fb8`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 51.7 MB (51664783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797d4034f70883a12804d5aa1cded9fc58a6361acf15aa776a39ed5bf9e099e2`  
		Last Modified: Tue, 22 Dec 2026 02:13:33 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926823a4d034eb51d5b0a6c13c9db3983c5681de2f8aacd651f49bb1a356c4d2`  
		Last Modified: Tue, 22 Dec 2026 02:13:36 GMT  
		Size: 132.4 MB (132400736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7a7fdc7dcfea4ad208e5bce5978c97a23e943d9d7272cc5fbd0425a8770a9`  
		Last Modified: Tue, 22 Dec 2026 02:13:34 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:8f76d00e0fdd8160b7fae1c7b410ee0bd15cd5e73f60672d28495e379c2d4d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15774441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a0a2afe962358708f5c5c3f9eedd130f533701d74bab044ca7f16e93860e177`

```dockerfile
```

-	Layers:
	-	`sha256:19acf65857a477d081efea9f04ff12d5ab10c1376129df793b34487154b4e79b`  
		Last Modified: Tue, 22 Dec 2026 02:13:32 GMT  
		Size: 15.7 MB (15740180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a9080091260eb80bc8a73f00072b84df6cb0af047a0773022aa8f030040e4a7`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:9383fe8488eed253a405b250b4bd621c7e9ad868b62002d71a310ee94feac17f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225679017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f60d2eda3b7b7f4ecd9b64b4b5a77d9165254e9e517147029415eb7cf962ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:46 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:31 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_MAJOR=8.4
# Tue, 22 Dec 2026 02:11:32 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Tue, 22 Dec 2026 02:11:32 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:12:21 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Tue, 22 Dec 2026 02:13:19 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:13:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:13:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:13:19 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:13:19 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081b97de671dbd5a021089042a291584168880fa927fbc7b271e3b99e7bfd6bc`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e312e1ebfbf8aab62dc49d05587a77094fa360a0a3afba931ac51663657b4f`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b26ad4903533144d9fd636edfee462c0b98033ae236f8a5b543e75605a335a46`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 5.8 MB (5804237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8a009f8abc400c259f782525da3128a80ccf4163501574d56ed5765f25e644`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1492b2cd83bba78451c3e254e0a15459148d449347896423c04ab58eb4cb89f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210dc7a9eba5b3fd66d868591959ba6726f4fee38b2688f80579ea1a2079c15d`  
		Last Modified: Tue, 22 Dec 2026 02:13:54 GMT  
		Size: 49.9 MB (49853259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6911a5da9d0d3d6e17f4ce40345acccbd8a1768fb1ca2a66cf07696a082bcd8b`  
		Last Modified: Tue, 22 Dec 2026 02:13:52 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c87629d3cce13afc416a7da9498ae5b76cc2c935431cb93ba3d6a0b8adc3`  
		Last Modified: Tue, 22 Dec 2026 02:13:56 GMT  
		Size: 130.8 MB (130773840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211a3ec3a3f9006f39d462279c09249d02c2c83d2874b0d73224032cd3c931c5`  
		Last Modified: Tue, 22 Dec 2026 02:13:53 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1bcee04a175e8b84fdcdcc084a2532a776d5e5d96ecf409c00926ebef4c87fc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15773182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c425147fdf7f8149d4168cfc888ba06590fdca49632c21ad71be34435c38263`

```dockerfile
```

-	Layers:
	-	`sha256:7efa48b28fea1ac3c91dfdc219e03fbcaf39214018cb8263f5451253fe9b5378`  
		Last Modified: Tue, 22 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15738616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5c9fc7ac6834e5993f85ca6aea4758458fd7033957d429529b1f8217131a4b`  
		Last Modified: Tue, 22 Dec 2026 02:13:50 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json
