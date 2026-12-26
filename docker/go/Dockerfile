FROM golang:1.27.5-bookworm

ARG ID_USER=1000
ARG ID_GROUP=1000
RUN \
    echo "creating group and user\n" &&\
    groupadd -g ${ID_GROUP} app &&\
    useradd -u ${ID_USER} -m app -g app &&\
    \
    echo "create required folders with right owner\n" &&\
    mkdir -p /go/pkg/mod /home/app/.cache/go-build &&\
    chown -R ${ID_USER}:${ID_GROUP} /go/pkg /home/app/.cache
