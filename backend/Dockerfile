FROM public.ecr.aws/docker/library/maven:3.10.2-eclipse-temurin-27-alpine@sha256:6fdeb96964873346e2e93372cd271dd7519251575add06a39b3a8d4268b2de44 AS build
WORKDIR /workspace
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline
COPY src src
RUN mvn -B -ntp -DskipTests package
FROM public.ecr.aws/docker/library/eclipse-temurin:21-jre-alpine@sha256:ac05c3c42b7c2f1a52c9bd52f01041fa1958231b15ebeae7420429cbc5baf474
RUN apk add --no-cache zlib=1.4-r0 \
    && addgroup -g 10001 app && adduser -D -u 10001 -G app app
WORKDIR /app
COPY --from=build --chown=app:app /workspace/target/open-srm-0.8.0-SNAPSHOT.jar app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70", "-jar", "app.jar"]
