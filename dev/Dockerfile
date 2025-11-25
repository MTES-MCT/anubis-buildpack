FROM scalingo/scalingo-24
ADD . buildpack

ADD .env /env/.env
RUN buildpack/bin/detect
RUN buildpack/bin/env.sh /env/.env /env
RUN buildpack/bin/compile /build /cache /env
RUN rm -rf /app/anubis
RUN cp -rf /build/anubis /app/anubis
EXPOSE 8080
EXPOSE 9090

ENTRYPOINT [ "/app/anubis/bin/anubis" ]
