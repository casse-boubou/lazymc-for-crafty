# ARG necessaire pour la version des app FROM
ARG ALPINE_BASE_IMAGE_VERSION="3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc"

####################
# BUILD LAZYMC
####################
FROM alpine:${ALPINE_BASE_IMAGE_VERSION} AS builder
# Update index, install app
ARG LAZYMC_VERSION="v0.2.11"
RUN echo "Installing base packages" \
    && apk --update --no-cache add \
    cargo=1.100.1-r0 \
    git=2.56.1-r0
RUN wget -q --no-verbose https://github.com/timvisee/lazymc/archive/refs/tags/${LAZYMC_VERSION}.zip && \
    unzip ${LAZYMC_VERSION}.zip -q -d lazymc-${LAZYMC_VERSION} && \
    mv lazymc-${LAZYMC_VERSION}/lazymc-* lazymc
WORKDIR /lazymc
RUN cargo build --release


##################################
## LAZYMC x CRAFTY4
##################################
FROM alpine:${ALPINE_BASE_IMAGE_VERSION} AS runner
ARG CONTAINER_BUILD_VERSION
ENV CONTAINER_BUILD_VERSION=${CONTAINER_BUILD_VERSION}
# Copy exec and dependencies
COPY --from=builder /usr/lib/libgcc_s.so.1 /usr/lib/libgcc_s.so.1
COPY --from=builder /lazymc/target/release/lazymc /usr/local/bin/lazymc
RUN mkdir -p /lazymc
COPY ./buildFiles/lazymc-template.toml ./buildFiles/start.sh /lazymc/

# Set workdir
WORKDIR /lazymc

# Copy entrypoint
COPY docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh


##################################
## PRODUCTION MODE
##################################
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD ["pgrep", "-f", "'lazymc --config'", ">", "/dev/null", "||", "exit 1"]

ENTRYPOINT ["sh", "/docker-entrypoint.sh"]
