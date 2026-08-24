FROM grafana/grafana:6.7.3

USER root

RUN apk add --upgrade --no-cache apk-tools --repository=http://dl-cdn.alpinelinux.org/alpine/v3.14/main

USER grafana



FROM grafana/grafana:9.4.13

USER root

RUN apk upgrade --no-cache apk-tools

USER grafana



FROM grafana/grafana:latest

USER root

RUN apk upgrade --no-cache

USER grafana

