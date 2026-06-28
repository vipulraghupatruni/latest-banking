# Stage 1: Build
FROM eclipse-temurin:17-jdk-focal AS builder
WORKDIR /app
COPY src ./src
RUN mkdir bin && \
    javac -d bin src/Application.java src/Bank/*.java src/GUI/*.java src/Data/*.java src/Exceptions/*.java

# Stage 2: Runtime
FROM debian:bullseye-slim

# Install Java, Xvfb, and NoVNC components
RUN apt-get update && apt-get install -y \
    openjdk-17-jre \
    xvfb \
    x11vnc \
    novnc \
    websockify \
    net-tools \
    procps \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=builder /app/bin ./bin
COPY src/img ./bin/img
# Ensure data persistence location
RUN touch data

# Expose NoVNC port
EXPOSE 6080

# Entrypoint script to start Xvfb, Java app, and NoVNC
RUN echo '#!/bin/bash\n\
rm -f /tmp/.X99-lock\n\
export DISPLAY=:99\n\
Xvfb :99 -screen 0 1024x768x16 &\n\
sleep 2\n\
# Start Java App in background\n\
java -cp bin Application &\n\
# Start VNC server\n\
x11vnc -display :99 -nopw -forever -quiet &\n\
# Start NoVNC\n\
/usr/share/novnc/utils/launch.sh --vnc localhost:5900 --listen 6080\n\
' > /app/entrypoint.sh && chmod +x /app/entrypoint.sh

CMD ["/app/entrypoint.sh"]
